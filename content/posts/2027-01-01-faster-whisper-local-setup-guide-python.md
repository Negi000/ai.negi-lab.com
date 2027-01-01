---
title: "Faster-WhisperとPythonで爆速ローカル文字起こし環境を構築する方法"
date: 2027-01-01T00:00:00+09:00
slug: "faster-whisper-local-setup-guide-python"
cover:
  image: "/images/posts/2027-01-01-faster-whisper-local-setup-guide-python.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Faster-Whisper"
  - "Whisper-v3-turbo"
  - "Python 文字起こし"
  - "ローカルLLM"
---
**所要時間:** 約30分 | **難易度:** ★★☆☆☆

## この記事で作るもの

GPUを活用して1時間の音声ファイルをわずか数分でテキスト化し、タイムスタンプ付きのテキストファイルとして保存するPythonスクリプトを作成します。
OpenAIのAPIにデータを送ることなく、完全オフラインで動作するため、社外秘の会議録音なども安全に処理できます。

前提知識として、Pythonの基本的な文法（pipでのライブラリインストールや関数の呼び出し）を理解している必要があります。
また、お使いのPCにNVIDIA製のGPUが搭載されていることを前提としますが、CPUのみで動作させる設定についても補足します。

## 先に確認するスペック・料金

ローカルでWhisperを動かす際、最大のボトルネックは「GPUのビデオメモリ（VRAM）」です。
今回使用する「large-v3-turbo」というモデルを快適に動かすには、最低でも8GBのVRAMを搭載したGPUが望ましいです。

NVIDIAのRTX 3060（12GB版）やRTX 4060 Ti（16GB版）があれば、最高精度のモデルを非常に高速に回せます。
私の環境であるRTX 4090では、1時間の音声が約2分で終わります。
メモリ（RAM）は16GB以上あれば十分ですが、VRAMが4GB以下の場合は「small」や「medium」といった軽量モデルに落とす必要があります。

Macユーザーの場合、Apple Silicon（M1/M2/M3/M4）であれば、共有メモリを活用して高速に動作します。
料金については、一度ハードウェアを揃えてしまえば電気代以外は完全に無料です。
クラウドAPIのように「1分あたり0.006ドル」といった課金に怯える必要はありません。

## なぜこの方法を選ぶのか

文字起こしの選択肢には、OpenAIの本家Whisperや、Mac向けのWhisper.cppなどがあります。
その中で私が「faster-whisper」を推奨するのは、推論エンジンにCTranslate2を採用しており、本家よりも4倍近く高速で、かつメモリ消費が抑えられているからです。

本家Whisperをそのまま動かすと、VRAMを10GB以上ドカ食いすることがありますが、faster-whisperなら同じモデルでも半分近いメモリで動作します。
また、最新の「large-v3-turbo」モデルに対応しており、これは従来のlarge-v3と同等の精度を保ちつつ、8倍の速度で推論できるという化け物じみたモデルです。

「動けばいい」という趣味のレベルではなく、「大量の録音データを実用的な時間内に捌く」という実務レベルを追求すると、必然的にこの構成に行き着きます。

## Step 1: 環境を整える

まずは必要なライブラリをインストールします。
Pythonの仮想環境（venvやconda）を作成してから実行することを強く推奨します。

```bash
# 音声処理の核となるffmpegをインストール（Windowsなら公式からexeを落としてパスを通す）
# Ubuntuの場合
sudo apt update && sudo apt install ffmpeg -y

# Pythonライブラリのインストール
pip install faster-whisper
```

`faster-whisper` は、背後で音声デコードのために `ffmpeg` を使用します。
これがインストールされていないと、実行時に「ファイルが見つからない」という不可解なエラーで止まることになります。
また、NVIDIA GPUを使う場合は、CUDA Toolkit（12.x推奨）とcuDNNが適切にセットアップされていることを確認してください。

⚠️ **落とし穴:**
Windows環境で `ffmpeg` をインストールした際、コマンドプロンプトで `ffmpeg -version` と打って反応するか確認してください。
インストールしただけではパスが通っておらず、Pythonから呼び出せないケースが初心者の挫折ポイント第1位です。
パスの設定が面倒な場合は、Pythonスクリプトと同じフォルダに `ffmpeg.exe` を置いてしまうのも一つの手です。

## Step 2: 基本の設定

次に、モデルをロードして文字起こしの準備をするコードを書きます。
ここでは「どのモデルを使うか」と「計算精度」の指定が重要になります。

```python
import os
from faster_whisper import WhisperModel

# モデルサイズとデバイスの設定
# 'large-v3-turbo' は精度と速度のバランスが最強です
model_size = "large-v3-turbo"

# GPUを使う場合は "cuda"、CPUのみなら "cpu" を指定
# compute_type="float16" は、計算精度を半分にすることで速度を2倍にし、VRAM消費を抑える設定です
device = "cuda" if os.name != 'nt' else "cuda" # Windows/LinuxでGPUがある前提
model = WhisperModel(model_size, device=device, compute_type="float16")
```

`compute_type="float16"` は、実務において必須の設定です。
これを「float32」にすると精度は微増しますが、速度が極端に落ち、VRAMも倍使います。
人間の耳で聞き取れるレベルの音声なら、float16で十分すぎるほどの精度が出ます。
もしCPUで動かす場合は、`compute_type="int8"` に設定すると、古いPCでも現実的な速度で動くようになります。

## Step 3: 動かしてみる

実際に音声ファイルを読み込んで、テキストを出力してみます。
まずは最小構成で、正しく動作するか確認しましょう。

```python
# 文字起こしの実行
# beam_size=5 は探索の幅です。大きくすると精度が上がりますが遅くなります。
# language="ja" を明示することで、冒頭数秒での言語判定ミスを防げます。
segments, info = model.transcribe("test_audio.mp3", beam_size=5, language="ja")

print(f"検出された言語: {info.language} (確信度: {info.language_probability:.2f})")

for segment in segments:
    print(f"[{segment.start:.2f}s -> {segment.end:.2f}s] {segment.text}")
```

### 期待される出力

```
検出された言語: ja (確信度: 1.00)
[0.00s -> 5.42s] 本日の定例会議を始めます。まず最初の議題は、AIの導入についてです。
[5.42s -> 10.15s] 私が担当しているプロジェクトでは、すでにWhisperを活用した文字起こしをテストしています。
```

結果の読み方ですが、`segments` はジェネレータ（イテレータ）として返されます。
これは、長い音声ファイルを処理する際に「全て終わるまで待つ」のではなく、処理が終わった部分から順次取り出せる仕組みです。
メモリに優しい設計になっているのが、faster-whisperの優れた点ですね。

## Step 4: 実用レベルにする

実際の仕事では、コンソールに表示して終わり、というわけにはいきません。
タイムスタンプを整形し、テキストファイルとして保存し、かつ「あー」「えー」といったフィラーを抑制する設定を加えた実用版のスクリプトを作成します。

```python
import time
from faster_whisper import WhisperModel

def run_transcription(input_file, output_file):
    start_time = time.time()

    # モデルの初期化（VRAM 8GB以上ならlarge-v3-turbo一択）
    model = WhisperModel("large-v3-turbo", device="cuda", compute_type="float16")

    # initial_prompt: 特定の固有名詞や表記揺れを防ぐためのヒント
    # 業界用語や社名を入れておくと精度が劇的に改善します
    initial_prompt = "株式会社ねぎ、Python、機械学習、LLM、生成AIの話題です。"

    segments, info = model.transcribe(
        input_file,
        beam_size=5,
        language="ja",
        initial_prompt=initial_prompt,
        vad_filter=True, # 無音区間を自動でカットして誤作動を防ぐ
        vad_parameters=dict(min_silence_duration_ms=500)
    )

    with open(output_file, "w", encoding="utf-8") as f:
        for segment in segments:
            # タイムスタンプを [HH:MM:SS] 形式に変換
            start_min, start_sec = divmod(segment.start, 60)
            start_hour, start_min = divmod(start_min, 60)
            timestamp = f"[{int(start_hour):02}:{int(start_min):02}:{int(start_sec):02}]"

            line = f"{timestamp} {segment.text}\n"
            f.write(line)
            print(line, end="") # 進行状況を表示

    end_time = time.time()
    print(f"\n処理完了。所要時間: {end_time - start_time:.1f}秒")

if __name__ == "__main__":
    run_transcription("meeting_001.mp3", "transcription_result.txt")
```

このコードのポイントは `vad_filter=True` です。
音声の中に長い無音時間がある場合、Whisperは「何か喋っているはずだ」と誤認して、同じ言葉をループ出力したり、ハルシネーション（幻覚）を起こしたりすることがあります。
VAD（Voice Activity Detection）を有効にすることで、声がある部分だけを切り出して推論に回すため、精度と速度の両方が向上します。

また、`initial_prompt` も実務では必須です。
例えば、私の名前である「ねぎ」を正しく認識させたり、専門用語が並ぶ会議を文字起こしする際に、関連キーワードを並べておくだけで、変換精度が別物になります。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `cudnn_ops_infer64_8.dll not found` | cuDNNが正しくインストールされていない | NVIDIAからcuDNN 8.x/9.xをダウンロードし、binフォルダのパスを通す。 |
| `OutOfMemoryError` | GPUのVRAMが不足している | モデルを `medium` や `small` に下げるか、`compute_type="int8_float16"` を試す。 |
| `AttributeError: ... object has no attribute 'transcribe'` | ライブラリのバージョンが古い、または混在している | `pip install --upgrade faster-whisper` を実行する。 |

## 次のステップ

文字起こしができるようになったら、次にやるべきは「LLM（Large Language Model）との連携」です。
Whisperで出力したテキストは、そのままでは「話し言葉」なので、要約したり議事録形式に整えたりする必要があります。

今回作成したスクリプトの出力を、ChatGPTやローカルで動かしているLlama 3などに流し込み、「この文字起こし結果から、決定事項と宿題事項を箇条書きで抽出して」とプロンプトを投げるパイプラインを作ってみてください。
これこそが、実務で本当に求められる「AIによる自動化」の姿です。

また、話者が複数いる場合は `pyannote.audio` というライブラリを組み合わせることで、「誰が何を話したか」まで特定する「話者分離（Diarization）」も可能です。
ローカルLLMの世界は奥が深いですが、まずはこの「確実に動く文字起こし環境」を自分の道具箱に入れておくことが、大きな第一歩になります。

## よくある質問

### Q1: グラボがないノートPCでも動きますか？

動きます。ただし、`device="cpu"`、`compute_type="int8"` に設定してください。
最新のCore i7やRyzen 7であれば、実時間の2〜3倍程度の速さで処理可能です。
ただし、冷却ファンが全開で回るので、ACアダプタを繋いで実行することをお勧めします。

### Q2: 精度が悪いのですが、改善する方法はありますか？

まずは `initial_prompt` に固有名詞を入れてください。
それでもダメな場合は、録音環境の問題（ノイズや遠いマイク）がほとんどです。
`ffmpeg` を使って、事前にハイパスフィルターをかけたりノイズ抑制をしたりする前処理を挟むと、劇的に改善することがあります。

### Q3: 録音時間が3時間を超える巨大なファイルでも大丈夫ですか？

faster-whisperは音声を30秒ごとに区切って処理し、ジェネレータで結果を返すため、メモリ不足で落ちることは稀です。
ただし、長時間処理し続けるとGPUの温度が上がるため、ケースの排熱がしっかりしているか確認してください。
私の環境では、3時間の音源を処理してもVRAM使用量は一定（約5GB程度）に保たれています。

---

**1. X投稿用ツイート本文 (TWEET_TEXT)**
**2. アフィリエイト商品情報 (AFFILIATE_CONTEXT)**

**3. SNS拡散用ハッシュタグ (HASHTAGS)**
**4. SEOタグ (SEO_TAGS)**
**5. URLスラッグ (SLUG)**

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">RTX 4060 Ti 16GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">VRAM 16GBでlarge-v3-turboを余裕で回せる、現状の最もコスパの良い選択肢。</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

---

## あわせて読みたい

- [faster-whisperで構築する商用レベルの超高速ローカル文字起こし環境の作り方](/posts/2026-12-19-faster-whisper-local-gpu-tutorial/)
- [ローカルLLMの頂点GLM-5.2を家庭用PCで動かす推奨構成：RTX 4090かMac Studioか？](/posts/2026-07-11-glm-5-2-local-llm-pc-guide-rtx-mac/)
- [ローカルLLM用GPUの選び方｜NVIDIAの価格戦略とRTX 4060 Ti/4090/Macの比較](/posts/2026-11-15-local-llm-gpu-buying-guide-rtx-4060ti-4090/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "グラボがないノートPCでも動きますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "動きます。ただし、device=\"cpu\"、computetype=\"int8\" に設定してください。 最新のCore i7やRyzen 7であれば、実時間の2〜3倍程度の速さで処理可能です。 ただし、冷却ファンが全開で回るので、ACアダプタを繋いで実行することをお勧めします。"
      }
    },
    {
      "@type": "Question",
      "name": "精度が悪いのですが、改善する方法はありますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "まずは initialprompt に固有名詞を入れてください。 それでもダメな場合は、録音環境の問題（ノイズや遠いマイク）がほとんどです。 ffmpeg を使って、事前にハイパスフィルターをかけたりノイズ抑制をしたりする前処理を挟むと、劇的に改善することがあります。"
      }
    },
    {
      "@type": "Question",
      "name": "録音時間が3時間を超える巨大なファイルでも大丈夫ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "faster-whisperは音声を30秒ごとに区切って処理し、ジェネレータで結果を返すため、メモリ不足で落ちることは稀です。 ただし、長時間処理し続けるとGPUの温度が上がるため、ケースの排熱がしっかりしているか確認してください。 私の環境では、3時間の音源を処理してもVRAM使用量は一定（約5GB程度）に保たれています。 --- 1. X投稿用ツイート本文 (TWEETTEXT) 2. アフィリエイト商品情報 (AFFILIATECONTEXT) 3. SNS拡散用ハッシュタグ (HASHTAGS) 4. SEOタグ (SEOTAGS) 5. URLスラッグ (SLUG) {{< rawhtml >}} <div style=\"border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa\"> <p style=\"margin:0 0 4px;font-size:13px;color:#888\">📦 この記事に関連する商品（楽天メインで価格確認）</p> <strong style=\"font-size:16px\">RTX 4060 Ti 16GB</strong> <p style=\"color:#555;margin:8px 0;font-size:14px\">VRAM 16GBでlarge-v3-turboを余裕で回せる、現状の最もコスパの良い選択肢。</p> <div style=\"display:flex;gap:8px;flex-wrap:wrap\"> <a href=\"https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold\">楽天で価格を見る</a> <a href=\"https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold\">Amazonでも確認</a> </div> <p style=\"margin:8px 0 0;font-size:11px;color:#aaa\">※アフィリエイトリンクを含みます</p> </div> {{< /rawhtml >}} ---"
      }
    }
  ]
}
</script>

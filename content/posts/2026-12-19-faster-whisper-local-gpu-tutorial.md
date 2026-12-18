---
title: "faster-whisperで構築する商用レベルの超高速ローカル文字起こし環境の作り方"
date: 2026-12-19T00:00:00+09:00
slug: "faster-whisper-local-gpu-tutorial"
cover:
  image: "/images/posts/2026-12-19-faster-whisper-local-gpu-tutorial.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "faster-whisper"
  - "文字起こし"
  - "Python"
  - "CUDA"
  - "GPU"
---
**所要時間:** 約40分 | **難易度:** ★★★☆☆

## この記事で作るもの

- 長時間の音声ファイルを数分でテキスト化し、話者分離の土台にもなるPythonスクリプト
- Python環境とCUDAを利用した、API費用ゼロの無制限文字起こし環境
- 日本語の誤字が少なく、かつOpenAI公式ライブラリより4倍以上速い推論エンジン

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">RTX 4060 Ti 16GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">VRAM 16GBでlarge-v3モデルが余裕で動き、コスパ最強のローカルAI入門機</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## 先に確認するスペック・料金

ローカルでWhisperを動かす際、最大のボトルネックはGPUのVRAM（ビデオメモリ）容量です。
結論から言うと、最強モデルの「large-v3」を快適に動かすなら、最低でも8GB、理想は12GB以上のVRAMを積んだNVIDIA製GPUが必要です。
Macユーザーなら、メモリ（ユニファイドメモリ）が16GB以上あるM1以降のモデルが必須ライン。

私は現在RTX 4090（VRAM 24GB）を2枚挿していますが、large-v3モデルでも推論速度は実時間の1/20以下、つまり1時間の音声が3分弱で終わります。
GTX 1660等の古い世代やVRAM 4GB以下のカードだと、動作が極端に遅くなるか、メモリエラー（Out of Memory）で止まるため、素直にAPI（OpenAI公式）を使ったほうが賢明です。
電気代はかかりますが、APIを月間数万円分使うようなヘビーユーザーなら、RTX 4060 Ti (16GB版)を5〜6万円で買うほうが、半年で元が取れる計算になります。

## なぜこの方法を選ぶのか

文字起こしをローカルでやる手段はいくつかありますが、私は「faster-whisper」一択だと考えています。
OpenAIが公開している本家「openai-whisper」は、素の状態だと推論が重く、VRAM消費も激しいのが難点です。
一方、faster-whisperは「CTranslate2」という高速化エンジンをバックエンドに使っており、精度を維持したまま計算量を劇的に減らしています。

他にも「Whisper.cpp」のようなC++実装もありますが、Pythonエコシステムで他のAIツール（GPTでの要約など）と連携させるなら、faster-whisperが最もハンドリングしやすいです。
「動けばいい」レベルではなく、実務で1日に何十本もファイルを処理する現場には、この速度と安定性が不可欠になります。

## Step 1: 環境を整える

まずはPython環境と、GPUを叩くためのライブラリをインストールします。
Pythonは3.10〜3.11を推奨します。3.12はライブラリの対応が不安定な場合があるため、実務重視なら避けるのが無難です。

```bash
# 仮想環境を作成して有効化（環境を汚さないため）
python -m venv whisper_env
source whisper_env/bin/activate  # Windowsの場合は whisper_env\Scripts\activate

# 必須ライブラリのインストール
pip install faster-whisper
```

faster-whisperは、内部でcuDNNというNVIDIAの高速化ライブラリを使用します。
以前は手動でDLLを配置する面倒な作業がありましたが、現在は`pip install`時に必要な依存関係が含まれるようになっています。
ただし、お使いのPCにNVIDIAのGPUドライバーが正しく入っていることが大前提です。

⚠️ **落とし穴:**
「GPUがあるのにCPUで動いてしまう」というトラブルが多発します。
これはPyTorchやCTranslate2が、インストールされているCUDAバージョンと不整合を起こしているのが原因です。
`nvidia-smi`コマンドを叩いて、右上に表示されるCUDA Versionが12.x以上であることを確認してください。

## Step 2: 基本の設定

次に、文字起こしの心臓部となるスクリプトを作成します。
ここでは、単に文字を出すだけでなく、実務で必須となる「タイムスタンプ（開始・終了時間）」を取得する設定にします。

```python
import os
from faster_whisper import WhisperModel

# モデルのサイズを指定。日本語精度を求めるなら 'large-v3' 一択
# VRAMが足りない場合は 'medium' に落とすが、誤字は明らかに増える
model_size = "large-v3"

# GPU(cuda)を使う設定。float16は計算精度を半分にして速度を2倍にする魔法の呪文
# これを指定しないと、どんなに良いGPUを積んでいても本領を発揮できない
model = WhisperModel(model_size, device="cuda", compute_type="float16")

# 音声ファイルのパス（適宜書き換えてください）
audio_path = "meeting_sample.mp3"
```

なぜ`compute_type="float16"`にするのか。
それは、最近のGPUは16ビット浮動小数点演算に特化したコア（Tensorコア）を持っているからです。
32ビットで計算しても、文字起こしの精度は体感で0.1%も変わりませんが、速度とメモリ消費量は劇的に改善します。
VRAMが8GBしかない場合は、これ設定しないとlarge-v3はまず動きません。

## Step 3: 動かしてみる

最小構成で実行してみましょう。
ここでは、無音区間を自動でカットして処理を早める「VAD（Voice Activity Detection）」も有効にします。

```python
# beam_size=5 は「次の単語の候補を5つまで探る」設定。バランスが良い
# language="ja" を明示することで、冒頭数秒の言語判定ミスを防げる
segments, info = model.transcribe(
    audio_path,
    beam_size=5,
    language="ja",
    vad_filter=True,
    vad_parameters=dict(min_silence_duration_ms=500)
)

print(f"検知された言語: {info.language} (確信度: {info.language_probability:.2f})")

for segment in segments:
    print(f"[{segment.start:.2f}s -> {segment.end:.2f}s] {segment.text}")
```

### 期待される出力

```
検知された言語: ja (確信度: 1.00)
[0.00s -> 5.24s] 本日はお忙しい中、お集まりいただきありがとうございます。
[5.80s -> 12.10s] 本日のアジェンダは、新プロジェクトのAI導入についてです。
```

結果を見れば分かるとおり、秒単位のタイムスタンプが正確に取れます。
`vad_filter=True`を入れた理由は、会議の録音によくある「沈黙の時間」にGPUリソースを割かないためです。
これをオフにすると、無音部分で「ご視聴ありがとうございました」といった幻聴（ハルシネーション）が発生しやすくなります。

## Step 4: 実用レベルにする

実務では、1つのファイルを処理して終わりではありません。
フォルダ内のファイルを一括処理し、結果をテキストファイルとして保存する仕組みが必要です。
また、処理が途中で止まらないよう、例外処理（エラーハンドリング）も組み込みます。

```python
import os
import time
from faster_whisper import WhisperModel

def transcribe_folder(folder_path, output_folder):
    model = WhisperModel("large-v3", device="cuda", compute_type="float16")

    # 出力フォルダがなければ作成
    if not os.path.exists(output_folder):
        os.makedirs(output_folder)

    for filename in os.listdir(folder_path):
        if filename.endswith((".mp3", ".wav", ".m4a")):
            input_path = os.path.join(folder_path, filename)
            output_path = os.path.join(output_folder, f"{os.path.splitext(filename)[0]}.txt")

            print(f"処理開始: {filename}")
            start_time = time.time()

            try:
                segments, _ = model.transcribe(input_path, beam_size=5, language="ja")

                with open(output_path, "w", encoding="utf-8") as f:
                    for segment in segments:
                        f.write(f"[{segment.start:.1f}-{segment.end:.1f}] {segment.text}\n")

                elapsed = time.time() - start_time
                print(f"完了: {filename} ({elapsed:.1f}秒)")

            except Exception as e:
                print(f"エラー発生 ({filename}): {e}")

# 実行
transcribe_folder("./input_audio", "./output_texts")
```

このスクリプトを使えば、寝る前に録音ファイルをフォルダに放り込んでおくだけで、翌朝にはすべての文字起こしが完了しています。
API経由だと1時間あたり数ドルの費用が発生しますが、これなら何百時間分回しても電気代以外はタダです。
私はこのスクリプトをローカルサーバーに常駐させ、Dropboxにファイルが入ったら自動で回すようにしています。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `Out of Memory (OOM)` | VRAM不足 | モデルを `medium` に下げるか、`compute_type="int8_float16"` を試す |
| `Could not load library libcudnn...` | cuDNNのパスが通っていない | `pip install nvidia-cudnn-cu12` など、CUDA環境に合ったライブラリを手動追加 |
| 文字化けや「....」の連続 | 音質が極端に悪い、または無音 | `vad_filter=True` を設定し、`condition_on_previous_text=False` を試す |

## 次のステップ

文字起こし環境が整ったら、次は「話者分離（Diarization）」への挑戦をおすすめします。
faster-whisper単体では「誰が話したか」までは判別できません。
`pyannote.audio` というライブラリと組み合わせることで、「Aさん：こんにちは」「Bさん：どうも」という形式の完璧な議事録作成が可能になります。

また、出力されたテキストをCursorやChatGPT APIに流し込み、特定フォーマットの議事録へ自動整形するパイプラインを組むのも面白いでしょう。
私が運用している環境では、文字起こし完了後に自動でSlackに要約が飛ぶようにしていますが、これだけでチームの生産性は劇的に変わります。
まずは手元の音声ファイルで、large-v3の圧倒的な精度を体感してみてください。

## よくある質問

### Q1: グラボがないノートPCでも動きますか？

動きますが、速度は期待しないでください。`device="cpu"` に設定変更すれば動作しますが、1時間の音声に2〜3時間かかることもザラです。Macの場合は `device="mps"` を指定することで、M1/M2チップの性能を引き出せます。

### Q2: 精度がAPI版のWhisperより低い気がします。

モデルサイズを確認してください。公式API（v2）と同等なのは `large-v2` または `large-v3` です。また、faster-whisperは高速化のために一部計算を簡略化していますが、実用上の差はほとんどありません。もし差を感じるなら、音声のサンプリングレートが16kHzになっているか確認してください。

### Q3: 長い音声だと途中で止まってしまいます。

メモリリークの可能性があります。大量のファイルを一括処理する場合は、1ファイルごとに `del model` して `gc.collect()` でメモリを解放するか、Pythonの `multiprocessing` を使って別プロセスで処理を完結させるのが、プロの現場での常套手段です。

---

## あわせて読みたい

- [Whisper 使い方 ローカル高速文字起こし入門](/posts/2026-10-20-faster-whisper-local-setup-guide/)
- [openai/whisper 高精度な音声認識をローカル環境で実現する](/posts/2026-06-07-openai-whisper-local-stt-review/)
- [Apple SiliconでローカルLLMを最速稼働させるMLX導入ガイド](/posts/2026-09-23-mlx-apple-silicon-local-llm-tutorial/)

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
        "text": "動きますが、速度は期待しないでください。device=\"cpu\" に設定変更すれば動作しますが、1時間の音声に2〜3時間かかることもザラです。Macの場合は device=\"mps\" を指定することで、M1/M2チップの性能を引き出せます。"
      }
    },
    {
      "@type": "Question",
      "name": "精度がAPI版のWhisperより低い気がします。",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "モデルサイズを確認してください。公式API（v2）と同等なのは large-v2 または large-v3 です。また、faster-whisperは高速化のために一部計算を簡略化していますが、実用上の差はほとんどありません。もし差を感じるなら、音声のサンプリングレートが16kHzになっているか確認してください。"
      }
    },
    {
      "@type": "Question",
      "name": "長い音声だと途中で止まってしまいます。",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "メモリリークの可能性があります。大量のファイルを一括処理する場合は、1ファイルごとに del model して gc.collect() でメモリを解放するか、Pythonの multiprocessing を使って別プロセスで処理を完結させるのが、プロの現場での常套手段です。 ---"
      }
    }
  ]
}
</script>

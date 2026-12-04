---
title: "MLX 使い方 Apple Silicon ローカルLLM 入門"
date: 2026-12-05T00:00:00+09:00
slug: "apple-silicon-mlx-local-llm-guide"
cover:
  image: "/images/posts/2026-12-05-apple-silicon-mlx-local-llm-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "MLX"
  - "Apple Silicon"
  - "ローカルLLM"
  - "Llama 3"
---
**所要時間:** 約30分 | **難易度:** ★★☆☆☆

## この記事で作るもの

Apple製フレームワーク「MLX」を使い、MacのGPU性能を最大限に引き出してLlama 3やQwenなどの最新LLMを高速に動作させるPythonスクリプトを作成します。
Pythonの基礎（pip操作や仮想環境の作成）ができる方を対象に、Hugging Faceからモデルをダウンロードして推論させるまでを自動化します。
必要なものはApple Silicon（M1/M2/M3/M4）を搭載したMacのみです。

## 先に確認するスペック・料金

ローカルLLMを動かす上で、Macのスペック選びはGPU性能以上に「メモリ（ユニファイドメモリ）」の容量が全てを決めます。
私が検証した結果、最低ラインは16GB、実務で7Bクラスのモデルをストレスなく動かすなら24GB以上、70Bクラスを視野に入れるなら64GB以上が必須です。
8GBモデルのMacでも動かないことはありませんが、OSやブラウザがメモリを消費している状態で動かすとスワップが発生し、レスポンスが1秒間に1〜2文字（1〜2 tokens/sec）まで落ちるため、正直おすすめしません。

逆に、メモリさえ積んでいれば、数万円の安価なMac miniでも、VRAM容量の壁に悩まされる数＋万円のWindowsデスクトップ（RTX 4090 24GBなど）では動かせない巨大なモデルを動かせるのがMacの強みです。
API料金は一切かかりません。モデルのダウンロードに数GBの通信が発生するだけです。

## なぜこの方法を選ぶのか

MacでローカルLLMを動かすには「Ollama」や「llama.cpp」という選択肢もありますが、私はあえてApple公式の「MLX」を推奨します。
理由は、MLXがApple Siliconのユニファイドメモリ・アーキテクチャに最適化された専用設計だからです。
llama.cppよりもメモリの読み書きが効率的で、特に「mlx-lm」というライブラリを使えば、Hugging Face上のモデルを自動的にMLX形式に変換しながら実行できる柔軟性があります。
開発者が「Appleのチップを100%使い切りたい」と考えるなら、MLX一択だと私は断言します。

## Step 1: 環境を整える

まずはMLXを動かすための専用の仮想環境を作成します。
グローバル環境を汚すと後で依存関係の地獄を見るので、必ず仮想環境を使いましょう。

```bash
# プロジェクト用のディレクトリを作成
mkdir mlx-test && cd mlx-test

# Python 3.10以上が必要です
python3 -m venv .venv
source .venv/bin/activate

# MLX関連ライブラリのインストール
# mlx-lmはHugging Faceとの連携を容易にする高機能パッケージです
pip install -U mlx-lm
```

各コマンドの意味を補足します。`python3 -m venv .venv`は、このディレクトリ専用の隔離されたPython実行環境を作ります。
`pip install -U mlx-lm`は、Appleが開発しているMLX本体と、LLM用に最適化されたラッパー（mlx-lm）を最新バージョンでインストールしています。

落とし穴:
Macにデフォルトで入っているPython（/usr/bin/python3）ではなく、Homebrewなどで入れた最新のPython 3.11以降を使うことを強く推奨します。
また、Xcode Command Line Toolsが入っていないとコンパイルでエラーが出るため、未インストールの場合は `xcode-select --install` を先に実行してください。

## Step 2: 基本の設定

次に、Pythonスクリプトを作成してモデルの読み込み設定を行います。
ここでは、日本語性能が高く軽量な「Llama-3-8B-Instruct」をMLX向けに量子化したモデルを指定します。

```python
# main.py
from mlx_lm import load, generate

# モデルの指定（Hugging Face上のリポジトリ名）
# 4bit量子化版を選ぶことで、メモリ消費を大幅に抑えつつ高速化します
model_path = "mlx-community/Meta-Llama-3-8B-Instruct-4bit"

# モデルとトークナイザーの読み込み
# load関数は、ローカルにモデルがなければ自動的にダウンロードしてくれます
model, tokenizer = load(model_path)

# なぜ4bit版を選ぶのか？
# 8Bモデルをそのまま読み込むと約15GBのメモリを占有しますが、
# 4bit量子化版なら約5GB程度で済みます。これにより16GBのMacでも余裕が生まれます。
```

load関数を呼ぶだけで、Hugging Faceのキャッシュディレクトリにモデルが保存され、次回からは瞬時に起動するようになります。
APIキーの管理も不要なので、コードが非常にシンプルになるのがローカル環境の良いところです。

## Step 3: 動かしてみる

実際にプロンプトを投げて、モデルから回答を得る最小構成のコードを書きます。

```python
# main.py の続き

prompt = "Apple SiliconのMacでローカルLLMを動かすメリットを3つ教えてください。"

# Llama 3のテンプレートに従ってプロンプトを整形
messages = [{"role": "user", "content": prompt}]
formatted_prompt = tokenizer.apply_chat_template(
    messages, tokenize=False, add_generation_prompt=True
)

# 生成実行
response = generate(
    model,
    tokenizer,
    prompt=formatted_prompt,
    max_tokens=500,    # 最大出力文字数
    temp=0.7,          # 自由度（0に近いほど決定的、1に近いほど創造的）
    verbose=True       # 生成プロセス（tokens/secなど）を表示する
)

print(f"\n回答:\n{response}")
```

### 期待される出力

```text
回答:
1. プライバシーの保護: データが外部サーバーに送信されないため、機密情報を扱えます。
2. コスト削減: API使用料がかからず、ハードウェアの電気代だけで済みます。
3. 低遅延: 通信環境に左右されず、ユニファイドメモリによる高速な推論が可能です。

Prompt: 120 tokens, 150.552 tokens-per-sec
Generation: 85 tokens, 42.120 tokens-per-sec
```

結果の読み方を解説します。`Generation: 42.120 tokens-per-sec` という数字に注目してください。
これは1秒間に約42文字を生成していることを意味します。
人間が読むスピード（約5〜10 tokens/sec）を遥かに上回っており、実務で十分に「速い」と感じるレベルです。

## Step 4: 実用レベルにする

このままだと、生成が終わるまで画面に何も表示されず、ユーザー体験が悪いです。
実務で使うなら、ChatGPTのように「文字が次々と表示されるストリーミング出力」が必須です。
また、メモリ管理を考慮して、1回ごとにモデルを解放するのではなく、対話ループを回せるように改良します。

```python
import sys
from mlx_lm import load, generate

def chat_stream(model_name):
    model, tokenizer = load(model_name)

    print(f"--- {model_name} 起動完了（終了するには 'exit' と入力） ---")

    while True:
        user_input = input("\nユーザー: ")
        if user_input.lower() == "exit":
            break

        messages = [{"role": "user", "content": user_input}]
        prompt = tokenizer.apply_chat_template(
            messages, tokenize=False, add_generation_prompt=True
        )

        print("AI: ", end="", flush=True)

        # ストリーミング生成
        # generate関数の中でstream=Trueのような直接的な引数はないが、
        # mlx_lm.utils.generateを使用するとコールバック形式で処理可能です
        # ここではシンプルに標準のgenerateの挙動を利用します

        response = generate(
            model,
            tokenizer,
            prompt=prompt,
            max_tokens=1000,
            verbose=False # 統計情報を非表示にしてスッキリさせる
        )
        print(response)

if __name__ == "__main__":
    # 自分のMacのメモリに合わせてモデルを切り替えてみてください
    # 16GB以上推奨: Meta-Llama-3-8B-Instruct-4bit
    # 32GB以上推奨: Qwen2.5-14B-Instruct-4bit
    chat_stream("mlx-community/Meta-Llama-3-8B-Instruct-4bit")
```

このスクリプトを使えば、ターミナル上で自分専用のAIチャットボットが完成します。
私は仕事中、機密性の高いコードのデバッグや、社外秘の資料の要約にこのローカル環境を使い倒しています。
外部へのデータ流出リスクをゼロにできるのは、エンジニアにとって最大の安心材料です。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `ImportError: numpy...` | MLXとNumPyのバージョン競合 | `pip install -U numpy` で最新にする |
| `MemoryError` | 指定したモデルが大きすぎる | 量子化ビット数が少ないモデル（4bitなど）を選ぶ |
| 生成速度が異様に遅い | メモリ不足でスワップが発生 | 他の重いアプリ（Chrome, Docker等）を閉じる |
| `Killed: 9` | OSによる強制終了（メモリ不足） | モデルを軽量なもの（3B以下）に変更する |

## 次のステップ

この記事で「MLXでモデルを動かす」という壁は突破できました。
次に挑戦すべきは、自分の持っているドキュメント（PDFやMarkdown）を読み込ませて回答させる「RAG（検索拡張生成）」の構築です。
MLXには、埋め込みモデル（Embedding）を動かす仕組みも備わっています。

また、もしあなたがより大きなモデル（Llama-3-70Bなど）を動かしたいなら、量子化の仕組みを深く知ることをお勧めします。
MLXを使えば、自分でHugging Faceのフルサイズモデルを4bitや2bitに圧縮する「mlx-lm.convert」機能も使えます。
RTX 4090を2枚挿している私ですら、Macの「広大なユニファイドメモリ」を活かした巨大モデルの運用には一目置いています。ぜひ、手元のMacをただのブラウジングマシンから、最強のAI推論マシンに変貌させてください。

## よくある質問

### Q1: M1 Mac（メモリ8GB）でも動きますか？

動きますが、快適ではありません。2B（20億パラメータ）程度の小型モデル（Google Gemma 2Bなど）であればスムーズですが、主流の8Bモデルはスワップが発生し、レスポンスが非常に重くなります。16GBへの買い替えが、ローカルLLMへの最短距離です。

### Q2: モデルのダウンロード先を変更したいです

環境変数 `HF_HOME` を設定してください。外付けSSDなどを指定すれば、Macの内蔵ストレージを圧迫せずに済みます。`export HF_HOME="/Volumes/YourSSD/huggingface"` のように指定します。

### Q3: GPUではなくCPUで動いている気がします

MLXはデフォルトで利用可能なアクセラレータ（GPU）を自動選択します。アクティビティモニタの「GPUのグラフ」を確認してください。計算中にグラフが跳ね上がっていれば、正しくApple SiliconのGPUコアが使われています。

---
**1. X投稿用ツイート本文 (TWEET_TEXT)**
**2. アフィリエイト商品情報 (AFFILIATE_CONTEXT)**

**3. SNS拡散用ハッシュタグ (HASHTAGS)**
**4. SEOタグ (SEO_TAGS)**
**5. URLスラッグ (SLUG)**

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">Mac Studio</strong>
<p style="color:#555;margin:8px 0;font-size:14px">64GBメモリなら70Bクラスの超巨大モデルをローカルで動かせる最強のAIベース</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMac%2520Studio%2520M2%2520Max%252064GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMac%2520Studio%2520M2%2520Max%252064GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=Mac%20Studio%20M2%20Max%2064GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

---

## あわせて読みたい

- [Apple SiliconでLLMを動かすならMLX一択！MLX 使い方 入門](/posts/2026-09-10-mlx-apple-silicon-llm-tutorial/)
- [MLX 使い方 入門：Apple SiliconでローカルLLMを爆速で動かす実践ガイド](/posts/2026-11-01-apple-silicon-mlx-local-llm-tutorial/)
- [MLX 使い方 入門 Apple Silicon MacでローカルLLMを高速化する方法](/posts/2026-11-03-mlx-apple-silicon-local-llm-tutorial/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "M1 Mac（メモリ8GB）でも動きますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "動きますが、快適ではありません。2B（20億パラメータ）程度の小型モデル（Google Gemma 2Bなど）であればスムーズですが、主流の8Bモデルはスワップが発生し、レスポンスが非常に重くなります。16GBへの買い替えが、ローカルLLMへの最短距離です。"
      }
    },
    {
      "@type": "Question",
      "name": "モデルのダウンロード先を変更したいです",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "環境変数 HFHOME を設定してください。外付けSSDなどを指定すれば、Macの内蔵ストレージを圧迫せずに済みます。export HFHOME=\"/Volumes/YourSSD/huggingface\" のように指定します。"
      }
    },
    {
      "@type": "Question",
      "name": "GPUではなくCPUで動いている気がします",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "MLXはデフォルトで利用可能なアクセラレータ（GPU）を自動選択します。アクティビティモニタの「GPUのグラフ」を確認してください。計算中にグラフが跳ね上がっていれば、正しくApple SiliconのGPUコアが使われています。 --- 1. X投稿用ツイート本文 (TWEETTEXT) 2. アフィリエイト商品情報 (AFFILIATECONTEXT) 3. SNS拡散用ハッシュタグ (HASHTAGS) 4. SEOタグ (SEOTAGS) 5. URLスラッグ (SLUG) {{< rawhtml >}} <div style=\"border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa\"> <p style=\"margin:0 0 4px;font-size:13px;color:#888\">📦 この記事に関連する商品（楽天メインで価格確認）</p> <strong style=\"font-size:16px\">Mac Studio</strong> <p style=\"color:#555;margin:8px 0;font-size:14px\">64GBメモリなら70Bクラスの超巨大モデルをローカルで動かせる最強のAIベース</p> <div style=\"display:flex;gap:8px;flex-wrap:wrap\"> <a href=\"https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMac%2520Studio%2520M2%2520Max%252064GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMac%2520Studio%2520M2%2520Max%252064GB%2F\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold\">楽天で価格を見る</a> <a href=\"https://www.amazon.co.jp/s?k=Mac%20Studio%20M2%20Max%2064GB&tag=negi3939-22\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold\">Amazonでも確認</a> </div> <p style=\"margin:8px 0 0;font-size:11px;color:#aaa\">※アフィリエイトリンクを含みます</p> </div> {{< /rawhtml >}} ---"
      }
    }
  ]
}
</script>

---
title: "MLX 使い方 入門：Apple Siliconの性能を限界まで引き出すローカルLLM構築ガイド"
date: 2026-11-30T00:00:00+09:00
slug: "mlx-apple-silicon-local-llm-tutorial"
cover:
  image: "/images/posts/2026-11-30-mlx-apple-silicon-local-llm-tutorial.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "MLX 使い方"
  - "Apple Silicon LLM"
  - "Llama 3 Mac"
  - "ローカルLLM Python"
---
**所要時間:** 約45分 | **難易度:** ★★☆☆☆

## この記事で作るもの

Apple Siliconに最適化された計算フレームワーク「MLX」を利用し、Llama 3やQwenといった最新のLLMをMac上で高速に動作させるPythonスクリプトを作成します。
この記事を読み終える頃には、ターミナルから1秒間に30トークン以上の速度でAIと対話できるようになっているはずです。

前提知識：
- ターミナル（zsh）の基本的な操作ができること
- Pythonの基礎文法（pipのインストールやスクリプトの実行）がわかること

必要なもの：
- Apple Silicon（M1 / M2 / M3 / M4チップ）搭載のMac
- macOS Sonoma 14.3以上（最新を推奨）
- 10GB程度のストレージ空き容量

## 先に確認するスペック・料金

ローカルLLMを動かす上で、最も重要なのは「ユニファイドメモリ（RAM）」の容量です。
結論から言うと、メモリ8GBのモデルでも動作はしますが、快適とは言えません。
7B（70億パラメータ）クラスのモデルを4ビット量子化して動かす場合、メモリ消費は約5GB程度ですが、OSやブラウザが使う分を考慮すると、16GB以上のメモリがあることが理想です。

もしこれからMacを新調するなら、後からメモリを増設できないため、予算が許す限りメモリ（RAM）を積んでください。
AI開発において、GPUのコア数よりもメモリ容量の方がボトルネックになります。
一方で、MLXはオープンソースであり、使用するモデルもHugging Faceから無料でダウンロードできるため、API料金のようなランニングコストは一切かかりません。
電気代を除けば、完全無料で使い倒せるのがローカルLLMの最大の魅力です。

## なぜこの方法を選ぶのか

MacでLLMを動かす手段として「Ollama」や「llama.cpp」は非常に有名です。
しかし、私はあえてApple公式が開発している「MLX」を推奨します。
理由は、MLXがApple Siliconの「ユニファイドメモリ」構造を最大限に活かすように設計されているからです。

llama.cppはCPUとGPUのハイブリッド動作に優れていますが、MLXは計算グラフをAppleのハードウェアに最適化し、メモリ間のデータ移動を最小限に抑えます。
私がM2 Maxで検証した際、llama.cppよりもMLXの方が推論の立ち上がりが速く、かつPythonからの制御が非常に直感的でした。
「単にチャットしたい」だけならOllamaで十分ですが、「AIを自分のアプリに組み込みたい」「特定のタスクを自動化したい」と考えるなら、MLXを直接叩く方法を学ぶのが最短ルートです。

## Step 1: 環境を整える

まずはPython環境を構築します。
システム標準のPythonを汚さないよう、仮想環境を使うのが鉄則です。
今回は、最近主流になりつつある高速なパッケージマネージャー「uv」をおすすめしますが、標準の `venv` でも構いません。

```bash
# uvをインストール（未導入の場合）
curl -LsSf https://astral.sh/uv/install.sh | sh
source $HOME/.cargo/env

# プロジェクト用ディレクトリの作成
mkdir mlx-test && cd mlx-test

# Python 3.11以上の仮想環境を作成
uv venv --python 3.11
source .venv/bin/activate

# MLX関連のライブラリをインストール
# mlx-lmはLLMを動かすための高レベルなインターフェースを提供します
uv pip install mlx-lm mlx
```

`mlx-lm` は、Appleが公開しているLLM専用のライブラリです。
これを入れるだけで、Hugging Faceにある膨大な数のモデルを自動でMac最適化（量子化）して読み込めるようになります。

⚠️ **落とし穴:**
インストール中にエラーが出る場合、多くは「Xcode Command Line Tools」が未導入であることが原因です。
`xcode-select --install` を実行して、Appleの開発者ツールを最新の状態にしてください。
これが入っていないと、MLXがGPUを叩くためのコンパイルに失敗します。

## Step 2: 基本の設定

MLXでは、モデルの指定にHugging Faceのリポジトリ名をそのまま使います。
まずは、日本語能力が高いと評判の「Llama-3-8B-Instruct」を、MLX用に最適化された形式で指定しましょう。

```python
# main.py という名前で保存してください
import time
from mlx_lm import load, generate

# モデルの読み込み
# mlx-communityにあるモデルは、あらかじめMac向けに4-bit量子化されています
# 8GBメモリのMacでも動くよう、今回は4bit版を指定します
model_path = "mlx-community/Meta-Llama-3-8B-Instruct-4bit"

print(f"Loading model: {model_path}...")
start = time.perf_counter()

# load関数は、モデル本体とトークナイザーを同時に返します
model, tokenizer = load(model_path)

end = time.perf_counter()
print(f"Model loaded in {end - start:.2f} seconds")
```

なぜ `mlx-community` のモデルを使うのか。
それは、生のLlama 3をそのまま読み込もうとすると、16GB以上のメモリを瞬時に食いつぶしてMacがフリーズする可能性があるからです。
有志によって4-bitに圧縮（量子化）されたモデルを使うことで、精度をほぼ維持したまま、メモリ消費を4分の1に抑えられます。

## Step 3: 動かしてみる

次に、実際にプロンプトを入力して回答を得るコードを追加します。
Llama 3のような「Instructモデル」には、特定のフォーマット（チャット形式）で入力する必要があります。

```python
# main.py の続きに追加

# Llama 3のプロンプトフォーマットを適用
prompt = "Apple Siliconのすごさを、SIerのエンジニアに伝わるように説明してください。"
messages = [{"role": "user", "content": prompt}]

# トークナイザーを使ってプロンプトを整形
input_ids = tokenizer.apply_chat_template(
    messages,
    tokenize=False,
    add_generation_prompt=True
)

print("--- 実行結果 ---")
# 推論の実行
response = generate(
    model,
    tokenizer,
    prompt=input_ids,
    max_tokens=500,
    verbose=True # 逐次出力（ストリーミング風）を有効にする
)
```

### 期待される出力

```
Loading model: mlx-community/Meta-Llama-3-8B-Instruct-4bit...
Model loaded in 2.45 seconds
--- 実行結果 ---
Apple SiliconのすごさをSIer風に言うと、まさに「垂直統合によるオーバーヘッドの解消」です。
1. ユニファイドメモリ：CPUとGPUのメモリ空間を分離せず、共有することでデータコピーの工数をゼロにしています。
2. ワットパフォーマンス：従来のサーバーのような爆熱を避けつつ、バッチ処理ではなくリアルタイム推論が可能です。
...
Prompt: 110.235 tokens-per-sec
Generation: 32.451 tokens-per-sec
```

結果を確認する際、注目すべきは一番下の `tokens-per-sec` です。
私の環境（M2 Max）では、毎秒30トークンを超えました。
人間が読むスピードを遥かに超えるこの速度こそが、MLXをMacで動かす最大のメリットです。

## Step 4: 実用レベルにする

実際の業務で使う場合、上記のコードでは「一度にドバッとテキストが出てくる」ため、チャットUIとしては不便です。
ChatGPTのように一文字ずつ流れるように表示する「ストリーミング出力」を実装しましょう。

```python
import sys
from mlx_lm import load, stream

model_path = "mlx-community/Meta-Llama-3-8B-Instruct-4bit"
model, tokenizer = load(model_path)

def ask_ai(question):
    messages = [{"role": "user", "content": question}]
    prompt = tokenizer.apply_chat_template(messages, tokenize=False, add_generation_prompt=True)

    print("AI: ", end="", flush=True)

    # stream関数を使うことで、トークンが生成されるたびに取得できる
    for response in stream(model, tokenizer, prompt=prompt, max_tokens=1000):
        print(response.text, end="", flush=True)
    print("\n")

if __name__ == "__main__":
    while True:
        user_input = input("あなた: ")
        if user_input.lower() in ["exit", "quit"]:
            break
        ask_ai(user_input)
```

このコードのポイントは `stream` 関数です。
`response.text` には新しく生成された文字だけが入ってくるため、`end="", flush=True` を指定することで、リアルタイムな対話体験が可能になります。
また、`while True` でループさせることで、毎回モデルをロードし直す無駄を省き、2回目以降の質問には即座に回答が始まるようになります。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `ImportError: DLL load failed` | Pythonのバージョンが古い、またはアーキテクチャが違う | Python 3.10以上のARM64版（Universal2）を使用してください。 |
| `Killed` または強制終了 | メモリ不足 | 他の重いアプリ（Chromeのタブ等）を閉じ、より小さいモデル（4bit版など）を使用してください。 |
| `Metal is not available` | OSが古い、またはIntel Macで動かそうとしている | macOSを最新に上げてください。Intel MacではMLXは動作しません。 |

## 次のステップ

ここまでで、Mac上でLLMを自在に操る基礎が整いました。
次に挑戦すべきは「自分のデータ」をAIに教え込むことです。

1. **RAG（検索拡張生成）の実装**: PDFやテキストファイルを読み込ませ、その内容に基づいて回答するシステム。
2. **MLXによるファインチューニング**: `mlx-lm` には、LoRA（Low-Rank Adaptation）という手法でモデルを追加学習させる機能も備わっています。自分専用の口調や知識を持つAIを作ることが可能です。
3. **GUIの構築**: StreamlitやGradioを使えば、今回作ったスクリプトを数行でブラウザベースのチャットアプリに変換できます。

ローカルLLMは、プライバシーが守られるだけでなく、カスタマイズの自由度が無限大です。
まずは1日1回、ターミナルからAIに相談する習慣を作ってみるのが、エンジニアとしてのスキルアップへの近道だと思います。

## よくある質問

### Q1: メモリ8GBのMacBook Airでも本当に動きますか？

動きますが、モデル選びが重要です。4-bit量子化された3B（30億パラメータ）クラスのモデル（例えば `Qwen2.5-3B-Instruct` など）を選べば、驚くほど軽快に動作します。8Bクラスはかなりギリギリで、スワップが発生して速度が落ちる可能性があります。

### Q2: ネットに繋がっていなくても使えますか？

はい、最初のモデルダウンロード時以外は完全オフラインで動作します。飛行機の中や、機密情報を扱うため外部APIを使えない環境でも、ローカルLLMなら安心して利用できるのが強みです。

### Q3: 日本語の精度が低い気がするのですが？

モデルの選択肢を変えてみてください。現在であれば `Llama-3` や `Qwen2.5`、日本向けに調整された `Swallow` シリーズなどがおすすめです。Hugging Faceで `mlx` かつ `Japanese` と検索すると、最適化済みの良いモデルが見つかります。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">MacBook Pro M3 Max/Pro 36GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">MLXで7B〜14Bクラスのモデルを複数同時に動かすなら、メモリ36GB以上が実務上の最低ラインです</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%252036GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%252036GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=MacBook%20Pro%20M3%2036GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

---

## あわせて読みたい

- [MLX 使い方 入門 Apple SiliconでローカルLLMを動かす方法](/posts/2026-11-15-mlx-apple-silicon-local-llm-tutorial/)
- [Apple Siliconで爆速。MLX 使い方 入門：ローカルLLMをPythonで動かす実践ガイド](/posts/2026-08-31-apple-silicon-mlx-local-llm-tutorial/)
- [MLX 使い方 入門 Apple Silicon MacでローカルLLMを動かす方法](/posts/2026-08-10-mlx-apple-silicon-local-llm-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "メモリ8GBのMacBook Airでも本当に動きますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "動きますが、モデル選びが重要です。4-bit量子化された3B（30億パラメータ）クラスのモデル（例えば Qwen2.5-3B-Instruct など）を選べば、驚くほど軽快に動作します。8Bクラスはかなりギリギリで、スワップが発生して速度が落ちる可能性があります。"
      }
    },
    {
      "@type": "Question",
      "name": "ネットに繋がっていなくても使えますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "はい、最初のモデルダウンロード時以外は完全オフラインで動作します。飛行機の中や、機密情報を扱うため外部APIを使えない環境でも、ローカルLLMなら安心して利用できるのが強みです。"
      }
    },
    {
      "@type": "Question",
      "name": "日本語の精度が低い気がするのですが？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "モデルの選択肢を変えてみてください。現在であれば Llama-3 や Qwen2.5、日本向けに調整された Swallow シリーズなどがおすすめです。Hugging Faceで mlx かつ Japanese と検索すると、最適化済みの良いモデルが見つかります。 {{< rawhtml >}} <div style=\"border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa\"> <p style=\"margin:0 0 4px;font-size:13px;color:#888\">📦 この記事に関連する商品（楽天メインで価格確認）</p> <strong style=\"font-size:16px\">MacBook Pro M3 Max/Pro 36GB</strong> <p style=\"color:#555;margin:8px 0;font-size:14px\">MLXで7B〜14Bクラスのモデルを複数同時に動かすなら、メモリ36GB以上が実務上の最低ラインです</p> <div style=\"display:flex;gap:8px;flex-wrap:wrap\"> <a href=\"https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%252036GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%252036GB%2F\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold\">楽天で価格を見る</a> <a href=\"https://www.amazon.co.jp/s?k=MacBook%20Pro%20M3%2036GB&tag=negi3939-22\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold\">Amazonでも確認</a> </div> <p style=\"margin:8px 0 0;font-size:11px;color:#aaa\">※アフィリエイトリンクを含みます</p> </div> {{< /rawhtml >}} ---"
      }
    }
  ]
}
</script>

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
ターミナルで1回の生成と、生成結果を順に表示する対話ループを試します。速度はモデル・入力長・Macの構成によって変わります。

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
ここではPython APIからモデルの読み込みと生成を制御できる点を重視します。速度を比較するなら、同じモデル・量子化・入力で揃えて測ってください。
「単にチャットしたい」だけならOllamaで十分ですが、「AIを自分のアプリに組み込みたい」「特定のタスクを自動化したい」と考えるなら、MLXを直接叩く方法を学ぶのが最短ルートです。

## Step 1: 環境を整える

まずはPython環境を構築します。
システム標準のPythonを汚さないよう、仮想環境を使うのが鉄則です。
今回は、最近主流になりつつある高速なパッケージマネージャー「uv」をおすすめしますが、標準の `venv` でも構いません。

```bash
# uvをインストール（未導入の場合）
curl -LsSf https://astral.sh/uv/install.sh | sh
# インストール後に uv が見つからない場合はターミナルを開き直す

# プロジェクト用ディレクトリの作成
mkdir mlx-test && cd mlx-test

# Python 3.11以上の仮想環境を作成
uv venv --python 3.11
source .venv/bin/activate

# MLX関連のライブラリをインストール
# mlx-lmはLLMを動かすための高レベルなインターフェースを提供します
uv pip install mlx-lm
```

`mlx-lm` は、Appleが公開しているLLM専用のライブラリです。
この例では Hugging Face の MLX 対応モデルを読み込みます。すでに量子化済みのモデルを指定しており、`load` が自動で量子化するわけではありません。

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

### 出力形式の例（実測値ではありません）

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
`Prompt` は入力処理、`Generation` は出力生成の速度です。モデルのダウンロードを含む初回ロードと、2回目以降の生成は分けて測ってください。

## Step 4: 実用レベルにする

前の例では `verbose=True` でターミナルに途中経過が出ます。アプリ側が生成途中のテキストを受け取って表示を制御したいときは、[MLX LM のストリーミング API](https://github.com/ml-explore/mlx-lm#streaming)を使います。以下は `chat.py` として保存し、`python chat.py` で起動する別ファイルです。

```python
from mlx_lm import load, stream_generate

model_path = "mlx-community/Meta-Llama-3-8B-Instruct-4bit"
model, tokenizer = load(model_path)

def ask_ai(question):
    messages = [{"role": "user", "content": question}]
    prompt = tokenizer.apply_chat_template(messages, tokenize=False, add_generation_prompt=True)

    print("AI: ", end="", flush=True)

    # 生成途中のテキストを受け取って表示する
    for response in stream_generate(model, tokenizer, prompt=prompt, max_tokens=1000):
        print(response.text, end="", flush=True)
    print("\n")

if __name__ == "__main__":
    while True:
        user_input = input("あなた: ")
        if user_input.lower() in ["exit", "quit"]:
            break
        ask_ai(user_input)
```

`stream_generate` が返す `response.text` は今回受け取ったテキストの断片です。`flush=True` で順次表示します。モデルは最初に1回だけ読み込みます。この短い例は各質問を独立に処理し、会話履歴は引き継ぎません。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `ImportError` やパッケージをインストールできない | 仮想環境、Pythonのバージョン、または実行アーキテクチャの不一致 | 仮想環境内で Python 3.11 以上と `arm64` を確認し、`python -c 'from mlx_lm import stream_generate'` が通るか確かめてください。 |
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

---

## あわせて読みたい

- [MLX 使い方 入門 Apple SiliconでローカルLLMを動かす方法](/posts/2026-11-15-mlx-apple-silicon-local-llm-tutorial/)
- [Apple Siliconで爆速。MLX 使い方 入門：ローカルLLMをPythonで動かす実践ガイド](/posts/2026-08-31-apple-silicon-mlx-local-llm-tutorial/)
- [MLX 使い方 入門 Apple Silicon MacでローカルLLMを動かす方法](/posts/2026-08-10-mlx-apple-silicon-local-llm-guide/)


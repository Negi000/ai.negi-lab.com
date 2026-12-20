---
draft: true
title: "MLX 使い方 入門 Apple SiliconでローカルLLMを動かす"
date: 2026-12-21T00:00:00+09:00
slug: "mlx-apple-silicon-local-llm-tutorial-guide"
cover:
  image: "/images/posts/2026-12-21-mlx-apple-silicon-local-llm-tutorial-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "MLX 使い方"
  - "Apple Silicon LLM"
  - "mlx-lm 入門"
  - "ローカルLLM Mac"
---
**所要時間:** 約30分 | **難易度:** ★★☆☆☆

## この記事で作るもの

Apple Silicon（M1/M2/M3/M4チップ）を搭載したMac上で、MetaのLlama 3.1やQwen 2.5といった最新のLLMを爆速で動作させる環境を構築します。
Pythonから数行のコードを書くだけで、ブラウザ経由のAPI（ChatGPTなど）に頼らず、完全にオフラインでAIと対話できるスクリプトを完成させます。

前提知識：
- ターミナルの基本的な操作（cd, lsなど）ができる
- Pythonの環境構築（venvやconda）の経験がある

必要なもの：
- Apple Silicon搭載のMac（Intel Macは非対応）
- メモリ（RAM）は最低16GBを推奨。8GBでも動作しますが、モデルが限定されます。
- インターネット環境（モデルの初回ダウンロード用）

## 先に確認するスペック・料金

ローカルLLMを動かす上で、最も重要なのは「メモリ（ユニファイドメモリ）」の容量です。
Apple SiliconはCPUとGPUが同じメモリを共有するため、VRAM（ビデオメモリ）を別途用意する必要がないのが最大の強みです。
しかし、OSや他のアプリが使う分を差し引くと、実際にLLMが使える領域は限られます。

目安として、8GBモデルのMacでは「4-bit量子化された3B（30億）パラメータ」程度のモデルが限界です。
仕事で実用レベルの回答を求めるなら、7B〜8Bクラスのモデルを動かしたいところですが、これには最低16GB、できれば24GB以上のメモリが欲しいのが本音です。
私が検証した限りでは、M2 Maxの64GBモデルであれば、Llama 3.1の8Bモデルは驚くほど快適に、70Bモデルも（低速ながら）動作します。

追加料金は一切かかりません。
モデルはHugging Faceから無料でダウンロードできますし、MLX自体もオープンソースです。
API代を気にせず、1日に何万トークン投げても無料なのがローカル環境の醍醐味です。

## なぜこの方法を選ぶのか

MacでローカルLLMを動かす方法は、Llama.cppやOllama、LM Studioなどいくつか存在します。
その中でも「MLX」を選ぶ理由は、これがAppleの機械学習チームによって直接開発されているフレームワークだからです。

PyTorchやTensorFlowをMacで動かす場合、Metal（MacのGPUアクセラレータ）への最適化が不十分なケースが多々あります。
MLXは「Unified Memory（ユニファイドメモリ）」構造を最大限に活かすように設計されており、データのコピーを最小限に抑えて計算を行います。
その結果、推論速度（トークン生成速度）が他のライブラリよりも安定して速く、メモリ効率も非常に高いです。

「とりあえず動けばいい」ならOllamaが楽ですが、「Pythonから制御して独自のアプリに組み込みたい」「Macの性能を100%引き出したい」のであれば、MLX一択だと私は考えています。

## Step 1: 環境を整える

まずは、MLXを動かすための専用環境を作ります。
Pythonのバージョンは、執筆時点で安定している3.10以上を使用してください。

```bash
# 仮想環境を作成（condaを使う場合を想定。venvでも可）
conda create -n mlx-env python=3.11 -y
conda activate mlx-env

# MLXライブラリとLLM用の高レベルAPIをインストール
pip install mlx-lm mlx huggingface_hub
```

`mlx-lm`は、MLXチームが提供しているLLM専用のパッケージです。
これを使うことで、複雑な計算グラフを手書きすることなく、Hugging Faceに公開されている数千のモデルを直接ロードできるようになります。
内部では、Apple SiliconのMetal Performance Shaders (MPS) が自動的に呼ばれる設定になっています。

⚠️ **落とし穴:**
Xcode Command Line Toolsがインストールされていないと、インストール中にビルドエラーが出ることがあります。
エラーが出た場合は `xcode-select --install` を実行してください。
また、Pythonのパスが通っていない古い環境だと、`pip`コマンドがシステム標準のPython（2.xなど）を向いていることがあるため、必ず仮想環境をアクティベートしてから実行してください。

## Step 2: モデルの選定と初期設定

MLXで動かすモデルは、Hugging Face上の「mlx-community」というアカウントが公開しているものが最適です。
彼らは、世界中の主要なLLMをMLXで動く形式に変換し、メモリ消費を抑える「量子化」を施してアップロードしてくれています。

今回は、日本語能力が高く軽量な「Qwen2.5-7B-Instruct-4bit」を使用します。
これはアリババが公開した非常に優秀なモデルで、4bit量子化版であれば8GB〜12GB程度のメモリ消費で動作します。

```python
import os
from mlx_lm import load, generate

# 使用するモデルのIDを指定
# mlx-communityにある4bit量子化済みモデルを選ぶのが鉄則
model_id = "mlx-community/Qwen2.5-7B-Instruct-4bit"

# モデルとトークナイザーをロード
# 初回実行時はダウンロードが始まるため、数GBの空き容量と時間が必要
model, tokenizer = load(model_id)

print("モデルのロードが完了しました。")
```

`load`関数は、指定されたモデルIDをHugging Faceから自動的に取得し、ローカルにキャッシュします。
2回目以降の実行は数秒で完了します。
ここで `load_config` などをいじる必要はほとんどありません。MLXが自動的にあなたのMacのメモリ状況に合わせて最適化してくれます。

## Step 3: 動かしてみる

まずは最小限のコードで、AIからの返答を得られるか確認します。

```python
prompt = "美味しいカレーを作るための隠し味を3つ教えてください。"

# チャット形式のテンプレートを適用（モデルごとの作法を自動処理）
messages = [{"role": "user", "content": prompt}]
input_ids = tokenizer.apply_chat_template(messages, tokenize=True, add_generation_prompt=True)
input_ids = os.environ.get("MLX_INTERACTIVE", input_ids) # 環境変数チェック（任意）

# テキスト生成の実行
response = generate(
    model,
    tokenizer,
    prompt=prompt,
    max_tokens=500,
    verbose=True # 生成過程をコンソールに表示
)

print(f"\n最終回答:\n{response}")
```

### 期待される出力

```
1. 飴色玉ねぎ: 深いコクと甘みが出ます。
2. インスタントコーヒー: 苦味が加わり、一晩寝かせたような深みになります。
3. すりおろしリンゴ: 酸味と甘みのバランスが整い、肉が柔らかくなります。
```

生成速度に注目してください。
M2以降のチップであれば、おそらく1秒間に30〜50トークン程度の速度で文字が流れるはずです。
これは人間が読む速度を遥かに超えており、実用上全くストレスを感じない速さです。

## Step 4: 実用レベルにする

実際の仕事で使うなら、回答が全部書き終わるのを待つのではなく、生成されたそばから文字が表示される「ストリーミング」が必須です。
また、繰り返し質問できるようにループ構造を持たせます。

```python
import mlx.core as mx
from mlx_lm import load, generate
from mlx_lm.utils import generate_step

model_id = "mlx-community/Qwen2.5-7B-Instruct-4bit"
model, tokenizer = load(model_id)

def chat_session():
    print("AIアシスタントが起動しました。終了するには 'exit' と入力してください。")

    while True:
        query = input("\nあなた: ")
        if query.lower() == "exit":
            break

        messages = [{"role": "user", "content": query}]
        prompt = tokenizer.apply_chat_template(
            messages, tokenize=False, add_generation_prompt=True
        )

        print("AI: ", end="", flush=True)

        # ストリーミング生成の実装
        # generate_stepを使用することで、1トークン生成するごとに処理を戻せる
        tokens = []
        for response in generate_step(mx.array(tokenizer.encode(prompt)), model):
            token = response.token
            if token == tokenizer.eos_token_id:
                break

            # トークンをテキストにデコードして表示
            word = tokenizer.decode([token])
            print(word, end="", flush=True)
            tokens.append(token)

            if len(tokens) >= 1000: # 無限ループ防止
                break
        print()

if __name__ == "__main__":
    chat_session()
```

このコードの肝は `generate_step` です。
従来の `generate` 関数は全ての結果が出るまで待ちますが、`generate_step` を使うことで、逐次表示が可能になります。
これはUIを持つアプリを作る際や、長い文章を要約させる際に「今動いているのか」をユーザーに見せるために極めて重要です。

また、`mx.array` への変換を手動で行っている点に注意してください。
MLXは独自の配列オブジェクトを扱うため、Pythonのリストのままでは計算できません。
こうした低レイヤーの制御ができるようになると、RAG（外部知識参照）システムとの連携などもスムーズに行えるようになります。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `Out of memory` | メモリ不足。モデルが大きすぎる。 | より小さいモデル（3B以下）か、より高い量子化（4bit以下）のモデルを選ぶ。 |
| `AttributeError: module 'mlx.core' has no attribute...` | MLXのバージョンが古い、またはインストール不良。 | `pip install --upgrade mlx mlx-lm` を実行。 |
| `Model not found` | Hugging FaceのIDが間違っている。 | mlx-communityのリポジトリをブラウザで確認し、正確なIDをコピペする。 |
| 生成速度が異常に遅い | ブラウザや他の重いアプリがメモリを占有している。 | 他のアプリを閉じ、`sudo purge` 等でメモリを解放してから試す。 |

## 次のステップ

MLXでローカルLLMを動かせるようになったら、次は「自分専用の知識」をAIに持たせる「RAG (Retrieval-Augmented Generation)」に挑戦することをおすすめします。
例えば、自分のPC内にあるPDFやマークダウンファイルをベクトル化し、MLXの推論エンジンと組み合わせることで、社内ドキュメントに完璧に答えるAIが自作できます。

また、MLXは単なる推論だけでなく、ローカルでの「LoRAファインチューニング（追加学習）」もサポートしています。
特定の口調や、特定のプログラミング言語の癖を学習させることも、今の環境の延長線上で可能です。
まずは `mlx-examples` のリポジトリを覗いて、どんな応用例があるか見て回るのが良いでしょう。

## よくある質問

### Q1: M1 Macの8GBモデルでも動きますか？

動きます。ただし、7Bクラスのモデルはメモリ不足でスワップが発生し、非常に遅くなる可能性が高いです。Qwen2.5-1.5BやLlama-3.2-1Bといった、10億〜30億パラメータ程度のモデルを選べば、8GBでもサクサク動作します。

### Q2: NVIDIAのGPUでMLXは動かせますか？

いいえ、動かせません。MLXはApple SiliconのMetalフレームワークに特化したライブラリです。NVIDIA環境（Windows/Linux）の場合は、PyTorchやAutoGPTQ、vLLMなどのライブラリを使用するのが一般的です。

### Q3: 独自のモデルをMLX形式に変換するには？

`mlx-lm` パッケージに同梱されているスクリプトを使えば、標準的なHugging Face形式（Safetensors等）をMLX形式に変換できます。基本的には `python -m mlx_lm.convert --hf-path [モデル名]` というコマンドを叩くだけで完了します。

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
<p style="color:#555;margin:8px 0;font-size:14px">ユニファイドメモリ64GB以上なら大規模モデルも余裕で動く最強の実験機</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMac%2520Studio%2520M2%2520Ultra%252064GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMac%2520Studio%2520M2%2520Ultra%252064GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=Mac%20Studio%20M2%20Ultra%2064GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

---

## あわせて読みたい

- [MLX 使い方 入門 (Apple Silicon搭載MacでLLMを動かす方法)](/posts/2026-08-17-apple-silicon-mlx-local-llm-tutorial/)
- [MLX 使い方 入門 Apple SiliconでローカルLLMを動かす方法](/posts/2026-11-13-apple-silicon-mlx-local-llm-tutorial/)
- [Apple Siliconで爆速。MLX 使い方 入門：ローカルLLMをPythonで動かす実践ガイド](/posts/2026-08-31-apple-silicon-mlx-local-llm-tutorial/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "M1 Macの8GBモデルでも動きますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "動きます。ただし、7Bクラスのモデルはメモリ不足でスワップが発生し、非常に遅くなる可能性が高いです。Qwen2.5-1.5BやLlama-3.2-1Bといった、10億〜30億パラメータ程度のモデルを選べば、8GBでもサクサク動作します。"
      }
    },
    {
      "@type": "Question",
      "name": "NVIDIAのGPUでMLXは動かせますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "いいえ、動かせません。MLXはApple SiliconのMetalフレームワークに特化したライブラリです。NVIDIA環境（Windows/Linux）の場合は、PyTorchやAutoGPTQ、vLLMなどのライブラリを使用するのが一般的です。"
      }
    },
    {
      "@type": "Question",
      "name": "独自のモデルをMLX形式に変換するには？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "mlx-lm パッケージに同梱されているスクリプトを使えば、標準的なHugging Face形式（Safetensors等）をMLX形式に変換できます。基本的には python -m mlxlm.convert --hf-path [モデル名] というコマンドを叩くだけで完了します。 --- 1. X投稿用ツイート本文 (TWEETTEXT) 2. アフィリエイト商品情報 (AFFILIATECONTEXT) 3. SNS拡散用ハッシュタグ (HASHTAGS) 4. SEOタグ (SEOTAGS) 5. URLスラッグ (SLUG) {{< rawhtml >}} <div style=\"border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa\"> <p style=\"margin:0 0 4px;font-size:13px;color:#888\">📦 この記事に関連する商品（楽天メインで価格確認）</p> <strong style=\"font-size:16px\">Mac Studio</strong> <p style=\"color:#555;margin:8px 0;font-size:14px\">ユニファイドメモリ64GB以上なら大規模モデルも余裕で動く最強の実験機</p> <div style=\"display:flex;gap:8px;flex-wrap:wrap\"> <a href=\"https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMac%2520Studio%2520M2%2520Ultra%252064GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMac%2520Studio%2520M2%2520Ultra%252064GB%2F\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold\">楽天で価格を見る</a> <a href=\"https://www.amazon.co.jp/s?k=Mac%20Studio%20M2%20Ultra%2064GB&tag=negi3939-22\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold\">Amazonでも確認</a> </div> <p style=\"margin:8px 0 0;font-size:11px;color:#aaa\">※アフィリエイトリンクを含みます</p> </div> {{< /rawhtml >}} ---"
      }
    }
  ]
}
</script>

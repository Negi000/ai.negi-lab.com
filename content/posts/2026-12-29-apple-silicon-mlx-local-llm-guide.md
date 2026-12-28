---
title: "MLX 使い方 入門 Apple SiliconでローカルLLMを動かす方法"
date: 2026-12-29T00:00:00+09:00
slug: "apple-silicon-mlx-local-llm-guide"
cover:
  image: "/images/posts/2026-12-29-apple-silicon-mlx-local-llm-guide.jpg"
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
**所要時間:** 約20分 | **難易度:** ★★☆☆☆

## この記事で作るもの

- Apple Silicon（M1/M2/M3/M4チップ）に最適化されたフレームワーク「MLX」を使い、Llama 3などの最新LLMを高速に動作させるPythonスクリプト
- 外部APIに頼らず、完全にオフラインかつ無料で動く自分専用のチャットAI環境
- 日本語を正しく認識し、1秒間に数十トークンを生成できる実用的な推論コード

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">Mac Studio M2 Ultra</strong>
<p style="color:#555;margin:8px 0;font-size:14px">大容量メモリで70Bクラスの巨大LLMを安定して動かせる最強のローカル環境</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMac%2520Studio%2520M2%2520Ultra%252064GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMac%2520Studio%2520M2%2520Ultra%252064GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=Mac%20Studio%20M2%20Ultra%2064GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## 先に確認するスペック・料金

Apple Siliconを搭載したMacが必須です。Intel Macでは動作しません。
最も重要なのは搭載されている「ユニファイドメモリ」の容量です。
LLMはモデルのパラメータをすべてメモリ上に展開するため、メモリ容量がそのまま「動かせるモデルの限界」になります。

- **8GBメモリ:** 厳しいです。最小クラスのモデル（1B〜3Bパラメータ）なら動きますが、OSの動作も重くなり、実用的とは言えません。
- **16GBメモリ:** 入門に最適です。7B〜8Bクラスのモデルを「4-bit量子化」という圧縮状態で動かせます。Llama 3 8Bが快適に動くラインです。
- **32GB〜64GBメモリ:** 業務利用レベルです。14Bや30Bクラスのモデル、あるいは複数のツールを同時に立ち上げた状態での開発が可能です。
- **128GB以上:** 70Bクラスの巨大なモデルを動かせます。私がメイン機にしているRTX 4090 2枚挿し（VRAM 48GB）でも届かない領域を、Mac Studioなら扱えるのが最大の魅力です。

料金については、MLXもHugging Faceからダウンロードするモデルもすべて無料です。
電気代以外、一円もかかりません。

## なぜこの方法を選ぶのか

MacでローカルLLMを動かす手段として、Ollamaやllama.cppが有名です。
それらがある中で、あえてPythonで「MLX」を直接扱うのには明確な理由があります。

1. **ユニファイドメモリのポテンシャルを100%引き出せる:**
   MLXはAppleの機械学習チームが開発した公式フレームワークです。
   CPUとGPUがメモリを共有するMac特有のアーキテクチャを最大限活かすよう設計されています。

2. **Pythonとの親和性が高い:**
   私は普段、機械学習のパイプラインをPythonで組みます。
   MLXはNumPyに近い感覚で書けるため、推論結果をそのまま別の自作プログラムやRAG（検索拡張生成）に組み込むのが圧倒的に楽です。

3. **モデルの変換が容易:**
   Hugging Faceに公開されている最新モデルを、自分好みの精度（量子化ビット数）に変換して試すプロセスが非常にシンプルです。

## Step 1: 環境を整える

まずはPythonの仮想環境を作成し、MLXを実行するためのライブラリをインストールします。
Python 3.10以上を推奨します。

```bash
# プロジェクト用のディレクトリを作成して移動
mkdir mlx-test && cd mlx-test

# 仮想環境を作成（システム環境を汚さないため）
python3 -m venv .venv

# 仮想環境を有効化
source .venv/bin/activate

# MLX推論用のライブラリをインストール
pip install mlx-lm
```

`mlx-lm`は、Apple公式のMLXをLLM向けに使いやすくラップしたパッケージです。
これを入れるだけで、モデルのダウンロード、量子化、推論までがコマンド一つで完結します。

⚠️ **落とし穴:**
macOSのバージョンが古いとMLXが正しく動作しません。
macOS Sonoma 14.3以上を強く推奨します。それ以前のバージョンでは、Metal（GPU）アクセラレーションが十分に効かず、実行速度が極端に遅くなる場合があります。

## Step 2: 基本の設定

まずはモデルを選びます。今回は日本語の性能が高く、16GBメモリのMacでもサクサク動く「Llama-3-8B-Instruct」のMLX版を使用します。

```python
# main.py
from mlx_lm import load, generate

# 1. モデルの指定
# Hugging Face上にあるMLX最適化済みモデルのリポジトリ名を指定します
model_path = "mlx-community/Meta-Llama-3-8B-Instruct-4bit"

# 2. モデルとトークナイザーの読み込み
# 読み込み時に「なぜこのモデルか」：4-bit量子化版を選ぶことで、メモリ消費を大幅に抑えつつ
# Apple Siliconの性能をフルに発揮できます
model, tokenizer = load(model_path)
```

このコードを実行すると、初回のみHugging Faceから数GBのモデルデータがダウンロードされます。
`mlx-community`というアカウントが公開しているモデルは、すでにMLX用に変換されているため、自分で変換する手間が省けます。

## Step 3: 動かしてみる

最小限の構成で、モデルに質問を投げてみます。

```python
# main.py の続き

# プロンプトの設定（Llama 3のフォーマットに従う）
prompt = "Apple Siliconの魅力について、技術的な視点から3行で教えてください。"

# Llama 3の場合、指示（Instruct）モデルなのでチャット形式のテンプレートを適用します
messages = [{"role": "user", "content": prompt}]
formatted_prompt = tokenizer.apply_chat_template(
    messages, tokenize=False, add_generation_prompt=True
)

# 生成の実行
response = generate(
    model,
    tokenizer,
    prompt=formatted_prompt,
    max_tokens=500, # 最大生成トークン数。長すぎるとメモリを圧迫します
    verbose=True    # 生成過程をコンソールに表示する設定
)

print(f"\n最終回答:\n{response}")
```

### 期待される出力

``` text
最終回答:
1. CPUとGPUが同じメモリプールを共有するユニファイドメモリ構造により、データ転送のボトルネックが解消され、大規模なLLMでも高速に動作します。
2. 高い電力効率を維持しつつ、専用のニューラルエンジンと強力なGPUコアを統合しているため、推論処理において圧倒的なワットパフォーマンスを発揮します。
3. ソフトウェアからハードウェアまで垂直統合されており、MLXのような専用フレームワークを通じてチップの性能を限界まで引き出すことが可能です。
```

`verbose=True`に設定しているため、コンソールには「1秒間に何トークン生成できたか（tokens/sec）」が表示されます。
M2 Proクラスなら、20〜30 tokens/sec程度は出るはずです。これは人間が文章を読むスピードよりも圧倒的に速いです。

## Step 4: 実用レベルにする

上記のコードには欠点があります。
「回答がすべて完成してから表示される」ため、長い文章だと数秒間待たされる感覚になります。
実務で使うなら、ChatGPTのように1文字ずつ出力される「ストリーミング出力」が必須です。

また、以前私が試した際に「日本語で質問したのに英語で返ってくる」という問題に直面しました。
これはシステムプロンプトで「あなたは優秀な日本語アシスタントです」と明示することで解決します。

```python
from mlx_lm import load, generate
from mlx_lm.utils import stream_generate

model_path = "mlx-community/Meta-Llama-3-8B-Instruct-4bit"
model, tokenizer = load(model_path)

# システムプロンプトを含めたメッセージ構成
messages = [
    {"role": "system", "content": "あなたは親切で優秀なAIアシスタントです。必ず日本語で回答してください。"},
    {"role": "user", "content": "MacでローカルLLMを動かすメリットを、開発者目線で詳しく教えて。"}
]

formatted_prompt = tokenizer.apply_chat_template(
    messages, tokenize=False, add_generation_prompt=True
)

print("AIの回答: ", end="", flush=True)

# ストリーミング生成の実行
# stream_generateを使うことで、生成されたトークンが順次取り出せます
for response in stream_generate(model, tokenizer, prompt=formatted_prompt, max_tokens=1000):
    print(response, end="", flush=True)
print("\n")
```

このコードに書き換えることで、実行した瞬間から文字が流れ始め、ユーザー体験が劇的に向上します。
`stream_generate`はイテレータを返すため、そのままWebアプリケーション（FastAPIなど）のストリーミングレスポンスに流し込むことも可能です。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `ImportError: No module named 'mlx'` | ライブラリが未インストール、または仮想環境が未有効 | `source .venv/bin/activate` を実行してから `pip install mlx-lm` を行う |
| `Killed` または強制終了 | メモリ不足（RAM不足） | ブラウザなど他の重いアプリを閉じる。またはより小さいモデル（3B等）を試す |
| `Illegal instruction` | CPUがApple Siliconではない | Intel MacではMLXは動きません。llama.cppのCPU版を検討してください |
| 生成が非常に遅い | バッテリー駆動中、またはOSが古い | 電源に接続し、macOSを最新にアップデートしてください |

## 次のステップ

MLXでLLMが動くようになったら、次は「自分だけの知識」を覚えさせるRAG（検索拡張生成）に挑戦してください。
具体的には、自社のマニュアルや過去のソースコードをベクトル化し、それをMLXに読み込ませて回答させる仕組みです。

MLXには`mlx-embedding`という埋め込みモデル用のライブラリもあり、これらを組み合わせれば完全にローカル完結した「社外秘情報を扱えるAIチャット」が作れます。
Python歴が長い方なら、LangChainやLlamaIndexといったフレームワークのカスタムLLMクラスとしてMLXを組み込むのも面白いでしょう。

APIのレスポンス待ちや、従量課金の請求書に怯える日々はもう終わりです。
RTX 4090を2枚挿している私から見ても、Macの「静かに、かつ巨大なメモリでLLMを動かす」体験は、開発の自由度を大きく広げてくれるものだと確信しています。

## よくある質問

### Q1: M1 MacBook Airの8GBモデルでも動きますか？

動くには動きますが、かなり工夫が必要です。4-bit量子化された3B（30億パラメータ）以下のモデルを選んでください。8Bモデルだと、メモリから溢れた分がSSD（Swap）に書き出され、生成速度が極端に低下し、SSDの寿命も縮めるためおすすめしません。

### Q2: Hugging FaceにあるどのモデルでもMLXで動かせますか？

基本的には`mlx-community`が公開しているモデルを使うのが近道です。オリジナルのモデルを動かしたい場合は、`mlx-lm`に含まれる変換スクリプト（`python -m mlx_lm.convert`）を使って、自分でMLX形式に変換する必要があります。

### Q3: GPU（Metal）が使われているか確認する方法は？

アクティビティモニタの「GPUの履歴」を表示しながらコードを実行してください。生成中にグラフが跳ね上がれば、正しくMetalが効いています。もしCPU負荷だけが高い場合は、MLXが正しくインストールされていないか、互換性のないOSバージョンの可能性があります。

---

## あわせて読みたい

- [MLX 使い方 入門 Apple SiliconでローカルLLMを動かす](/posts/2026-12-21-mlx-apple-silicon-local-llm-tutorial-guide/)
- [MLX 使い方 入門 (Apple Silicon搭載MacでLLMを動かす方法)](/posts/2026-08-17-apple-silicon-mlx-local-llm-tutorial/)
- [Apple Siliconで爆速。MLX 使い方 入門：ローカルLLMをPythonで動かす実践ガイド](/posts/2026-08-31-apple-silicon-mlx-local-llm-tutorial/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "M1 MacBook Airの8GBモデルでも動きますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "動くには動きますが、かなり工夫が必要です。4-bit量子化された3B（30億パラメータ）以下のモデルを選んでください。8Bモデルだと、メモリから溢れた分がSSD（Swap）に書き出され、生成速度が極端に低下し、SSDの寿命も縮めるためおすすめしません。"
      }
    },
    {
      "@type": "Question",
      "name": "Hugging FaceにあるどのモデルでもMLXで動かせますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "基本的にはmlx-communityが公開しているモデルを使うのが近道です。オリジナルのモデルを動かしたい場合は、mlx-lmに含まれる変換スクリプト（python -m mlxlm.convert）を使って、自分でMLX形式に変換する必要があります。"
      }
    },
    {
      "@type": "Question",
      "name": "GPU（Metal）が使われているか確認する方法は？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "アクティビティモニタの「GPUの履歴」を表示しながらコードを実行してください。生成中にグラフが跳ね上がれば、正しくMetalが効いています。もしCPU負荷だけが高い場合は、MLXが正しくインストールされていないか、互換性のないOSバージョンの可能性があります。 ---"
      }
    }
  ]
}
</script>

---
title: "llama.cpp 使い方 入門: GGUF量子化モデルをローカルPCで動かす最短ルート"
date: 2026-12-11T00:00:00+09:00
slug: "llama-cpp-gguf-python-beginner-guide"
cover:
  image: "/images/posts/2026-12-11-llama-cpp-gguf-python-beginner-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "llama.cpp 使い方"
  - "GGUF 量子化"
  - "ローカルLLM Python"
  - "Llama 3.1 入門"
---
**所要時間:** 約45分 | **難易度:** ★★☆☆☆

## この記事で作るもの

最新の軽量LLM（Llama 3.1やGemma 2など）を自分のPCにダウンロードし、Python経由でチャット応答を生成するシステムを作ります。
GPUのメモリが足りなくて動かなかったモデルを、GGUFという形式に量子化（軽量化）して、CPUとGPUをハイブリッドで使って高速に動かすことがゴールです。

- 前提知識: 基本的なターミナル操作（cd, git clone等）、Pythonのvenv（仮想環境）の扱い
- 必要なもの: Windows, Mac, LinuxのいずれかのPC（メモリ8GB以上推奨）

## 先に確認するスペック・料金

ローカルLLMを動かす上で、最も重要なのは「VRAM（ビデオメモリ）」の容量です。
私が普段使っているRTX 4090は24GBありますが、これは1枚40万円弱する高価なパーツですので、まずは手元のPCで試しましょう。
目安として、80億パラメータ（8B）のモデルを動かすなら、FP16（標準精度）で15GB以上のVRAMが必要ですが、今回扱う「GGUF量子化」を使えば、4〜5GBのVRAM、あるいはVRAMがゼロのCPU機でも動作します。

Macユーザーなら、M1/M2/M3チップを搭載したメモリ16GB以上のモデルがあれば、非常に快適です。
Windowsユーザーでこれからパーツを買うなら、RTX 4060 Tiの16GB版（約7〜8万円）が、現時点で最もコスパの良い「AI入門用GPU」と言えます。
API料金は一切かかりません。完全にオフラインで、無料で、好きなだけモデルと対話できるのがこの方法の最大のメリットです。

## なぜこの方法を選ぶのか

ローカルでLLMを動かす方法はいくつかありますが、llama.cppとGGUFの組み合わせは、現時点で「最も汎用性が高い」選択肢です。
例えば「Ollama」は導入が非常に楽ですが、内部の挙動がブラックボックスになりがちで、細かいパラメータ調整やPythonコードへの組み込みには不向きな面があります。

llama.cppはC++で書かれたピュアなエンジンであり、非常に軽量で、あらゆるハードウェア（CPU、NVIDIA GPU、Apple Silicon）に最適化されています。
特に「量子化（Quantization）」という技術により、モデルの精度を極力落とさずにサイズを1/4程度まで圧縮できるため、家庭用PCでも巨大なモデルを扱えるようになります。
「仕事で使うシステムに組み込む」ことを考えた場合、ライブラリの依存関係が少なく、挙動が安定しているllama.cppの知識は必須です。

## Step 1: 環境を整える

まずはllama.cppをビルド（自分のPCで動く形に変換）します。
あらかじめコンパイル済みのバイナリを使う方法もありますが、自分のGPUに最適化させるために、ソースからビルドすることをおすすめします。

### Mac（Apple Silicon）の場合
```bash
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp
make
```
Macの場合はこれだけでMetal（GPU加速）が有効になります。レスポンスは驚くほど速いです。

### Windows（NVIDIA GPU使用）の場合
事前に「CMake」と「Visual Studioのビルドツール」をインストールしておく必要があります。
```bash
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp
mkdir build
cd build
cmake .. -DGGML_CUDA=ON
cmake --build . --config Release
```
`-DGGML_CUDA=ON` というフラグが重要です。これを忘れると、せっかくのRTXグラボが使われず、低速なCPUだけで処理することになります。

⚠️ **落とし穴:**
Windowsで「cmakeが見つからない」と言われる場合は、環境パスが通っていません。インストール時に「Add CMake to the system PATH」にチェックを入れたか確認してください。
また、NVIDIAの「CUDA Toolkit」がインストールされていないとGPU版のビルドに失敗します。バージョン12.x系を入れておけば間違いありません。

## Step 2: 基本の設定

次に、動かしたいモデルを探します。
Hugging Faceというサイトで、有志が公開している「GGUF形式」のモデルをダウンロードします。
「Bartowski」氏や「MaziyarPanahi」氏などが、最新モデルを高速でGGUF化してくれています。

今回は「Llama-3.1-8B-Instruct-GGUF」を使ってみましょう。
ダウンロードすべきファイル名は `Meta-Llama-3.1-8B-Instruct-Q4_K_M.gguf` のような形式です。

### 量子化ビット数の選び方
- **Q4_K_M:** 推奨。サイズと精度のバランスが最も良く、迷ったらこれ。
- **Q8_0:** 高精度だがサイズが大きく、VRAMを多く消費する。
- **Q2_K:** 非常に軽いが、日本語が壊れたり知能が著しく低下したりする。

ダウンロードしたファイルは、llama.cppディレクトリ内の `models` フォルダに入れておくと管理が楽です。

## Step 3: 動かしてみる

まずはコマンドラインから、モデルが正しく動作するか確認します。
ビルドした実行ファイル（Windowsなら `build/bin/Release/llama-cli.exe`、Macなら `./llama-cli`）を叩きます。

```bash
./llama-cli -m models/Meta-Llama-3.1-8B-Instruct-Q4_K_M.gguf \
  -p "あなたは優秀なアシスタントです。富士山の高さは？" \
  -n 128 \
  -ngl 99
```

### 設定値の意味
- `-m`: モデルファイルのパス。
- `-p`: プロンプト（入力）。
- `-n`: 生成する最大トークン数（文字数）。
- `-ngl`: GPUにオフロードするレイヤー数。これを `99`（大きな値）に設定することで、可能な限りすべての処理をGPUで行わせ、速度を最大化します。

### 期待される出力
```text
富士山の高さは3,776メートルです。日本で最も高い山であり、ユネスコの世界遺産にも登録されています。
```
もし出力がガタガタと1文字ずつゆっくり出る場合は、`-ngl` が効いておらずCPUで動いている可能性があります。
実行時のログに `cuda_init: found 1 CUDA devices` や `ggml_metal_init: allocating` と出ていれば成功です。

## Step 4: 実用レベルにする

コマンドラインで動かすだけでは、業務アプリには組み込めません。
Pythonから呼び出せるように `llama-cpp-python` をインストールして、チャットボットの雛形を作ります。

```bash
# GPU（CUDA）版をインストールする場合
$env:CMAKE_ARGS = "-DGGML_CUDA=ON" # Windows PowerShell
pip install llama-cpp-python
```

次に、以下のPythonスクリプトを作成します。

```python
import os
from llama_cpp import Llama

# モデルのパスを指定（適宜書き換えてください）
model_path = "./models/Meta-Llama-3.1-8B-Instruct-Q4_K_M.gguf"

# モデルの初期化
# n_gpu_layers=-1 は「全レイヤーをGPUに送る」という意味です
llm = Llama(
    model_path=model_path,
    n_gpu_layers=-1,
    n_ctx=2048, # コンテキストウィンドウ（記憶の長さ）
)

def chat_with_ai(prompt):
    # 推論の実行
    output = llm.create_chat_completion(
        messages=[
            {"role": "system", "content": "あなたは親切なAI専門家です。専門用語を噛み砕いて説明してください。"},
            {"role": "user", "content": prompt}
        ],
        temperature=0.7, # 自由度（0〜1）
    )

    # 応答部分だけを抽出
    return output["choices"][0]["message"]["content"]

# テスト実行
if __name__ == "__main__":
    user_input = "量子化って何？1行で教えて"
    response = chat_with_ai(user_input)
    print(f"User: {user_input}")
    print(f"AI: {response}")
```

### なぜこのコードにするのか
`create_chat_completion` メソッドを使っているのがポイントです。
これはOpenAIのAPI（ChatGPT）とほぼ同じ形式で入力を与えられるため、将来的にローカルLLMからGPT-4oに切り替えたり、その逆を行ったりするのが非常に簡単になります。

また、`n_ctx=2048` は一度に扱える情報の長さです。
これを大きくすると過去の会話をたくさん覚えられますが、その分メモリ消費量が増えます。
実務では、RAG（外部知識参照）を行うなら4096以上に設定することが多いですが、最初は2048で十分です。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `CUDA error 2: out of memory` | VRAM容量に対してモデルが大きすぎる | 量子化ビット数を下げる（Q4→Q3）か、モデルサイズを小さくする（8B→3B） |
| `FileNotFoundError` | モデルのパスが間違っている | 相対パスではなく絶対パス（C:\Users\...）で指定してみる |
| 推論速度が1token/sec以下 | CPUだけで動いている | `n_gpu_layers` を `-1` に設定し、ビルド時にCUDA/Metalが有効か再確認する |
| 文字化けや意味不明な応答 | モデルの日本語能力不足 | 日本語に特化したモデル（Llama-3-Swallow等）のGGUF版を試す |

## 次のステップ

ここまでできれば、あなたは自分のPCを「プライベートなAIサーバー」に変えたことになります。
次に挑戦すべきは、以下の3つです。

1. **RAG（検索拡張生成）の実装**:
自分のメモ帳やPDFファイルを読み込ませて、その内容に基づいて回答させる仕組みを作ってみましょう。LangChainというライブラリを使うとスムーズです。

2. **DPO（直接選好最適化）モデルの試用**:
同じLlama-3ベースでも、ファインチューニングの仕方によって回答の「クセ」が全く違います。Hugging Faceで「DPO」と検索して、より賢いモデルを探してみてください。

3. **マルチモーダルGGUFの検証**:
`Llava` などのモデルを使えば、画像を入力して「この画像に何が写っている？」と聞くことも可能です。llama.cppは画像解析モデルのGGUF化もサポートしています。

ローカルLLMの世界は日進月歩ですが、その根幹にあるのは「いかに効率的に推論を回すか」という技術です。llama.cppを使いこなせれば、クラウドAIのコストやプライバシーを気にせず、無限の実験ができるようになります。

## よくある質問

### Q1: ノートPCのメモリ8GBでも動きますか？

動きます。ただし、8BモデルのQ4量子化でもメモリを5GB程度消費するため、ブラウザをたくさん開いていると動作が重くなります。3B以下のモデル（Gemma-2-2Bなど）を選べば、8GBメモリでも非常に快適に動作します。

### Q2: 量子化すると、どれくらいバカになりますか？

Q4（4ビット）量子化の場合、性能低下は数パーセント程度と言われています。実務で使う分には、モデルのサイズが半分になるメリットの方が圧倒的に大きいです。Q2まで下げると、一気に文章の論理性が崩れるのを私の検証でも確認しています。

### Q3: Pythonライブラリの更新が速すぎてエラーが出ます

llama.cpp周辺は開発スピードが凄まじく、1週間前のコードが動かなくなることもあります。エラーが出たら、まずは `pip install --upgrade llama-cpp-python` で最新版に更新してみてください。それでもダメな場合は、Hugging Faceのモデルが新しいGGUFフォーマットに変更されていないか確認が必要です。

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
<p style="color:#555;margin:8px 0;font-size:14px">VRAM 16GBで8Bモデルをフルロード可能。ローカルLLM入門に最も現実的なGPUです。</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

---

## あわせて読みたい

- [llama.cpp 使い方 入門：GGUF量子化でローカルLLMを爆速にする方法](/posts/2026-07-12-llama-cpp-gguf-quantization-tutorial-python/)
- [llama.cpp 使い方 入門 | GGUF量子化でローカルLLMを動かす](/posts/2026-08-06-llamacpp-gguf-python-setup-guide/)
- [llama.cpp 使い方 入門 GGUF 量子化でローカルLLMを動かす方法](/posts/2026-10-17-llamacpp-gguf-quantization-local-llm-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "ノートPCのメモリ8GBでも動きますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "動きます。ただし、8BモデルのQ4量子化でもメモリを5GB程度消費するため、ブラウザをたくさん開いていると動作が重くなります。3B以下のモデル（Gemma-2-2Bなど）を選べば、8GBメモリでも非常に快適に動作します。"
      }
    },
    {
      "@type": "Question",
      "name": "量子化すると、どれくらいバカになりますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Q4（4ビット）量子化の場合、性能低下は数パーセント程度と言われています。実務で使う分には、モデルのサイズが半分になるメリットの方が圧倒的に大きいです。Q2まで下げると、一気に文章の論理性が崩れるのを私の検証でも確認しています。"
      }
    },
    {
      "@type": "Question",
      "name": "Pythonライブラリの更新が速すぎてエラーが出ます",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "llama.cpp周辺は開発スピードが凄まじく、1週間前のコードが動かなくなることもあります。エラーが出たら、まずは pip install --upgrade llama-cpp-python で最新版に更新してみてください。それでもダメな場合は、Hugging Faceのモデルが新しいGGUFフォーマットに変更されていないか確認が必要です。 --- 1. X投稿用ツイート本文 (TWEETTEXT) 2. アフィリエイト商品情報 (AFFILIATECONTEXT) 3. SNS拡散用ハッシュタグ (HASHTAGS) 4. SEOタグ (SEOTAGS) 5. URLスラッグ (SLUG) {{< rawhtml >}} <div style=\"border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa\"> <p style=\"margin:0 0 4px;font-size:13px;color:#888\">📦 この記事に関連する商品（楽天メインで価格確認）</p> <strong style=\"font-size:16px\">RTX 4060 Ti 16GB</strong> <p style=\"color:#555;margin:8px 0;font-size:14px\">VRAM 16GBで8Bモデルをフルロード可能。ローカルLLM入門に最も現実的なGPUです。</p> <div style=\"display:flex;gap:8px;flex-wrap:wrap\"> <a href=\"https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold\">楽天で価格を見る</a> <a href=\"https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold\">Amazonでも確認</a> </div> <p style=\"margin:8px 0 0;font-size:11px;color:#aaa\">※アフィリエイトリンクを含みます</p> </div> {{< /rawhtml >}} ---"
      }
    }
  ]
}
</script>

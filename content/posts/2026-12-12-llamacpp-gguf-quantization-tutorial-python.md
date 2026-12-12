---
title: "llama.cppとGGUF量子化でローカルLLMを最速で動かす方法"
date: 2026-12-12T00:00:00+09:00
slug: "llamacpp-gguf-quantization-tutorial-python"
cover:
  image: "/images/posts/2026-12-12-llamacpp-gguf-quantization-tutorial-python.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "llama.cpp 使い方"
  - "GGUF 量子化 やり方"
  - "Python ローカルLLM 構築"
  - "Llama 3 量子化 手順"
---
**所要時間:** 約40分 | **難易度:** ★★★☆☆

## この記事で作るもの

- 自分のPC上でLlama 3などの大規模言語モデルを高速に動作させる、Python連携済みの推論環境。
- Hugging Faceにある最新モデルをGGUF形式へ量子化し、メモリ消費を1/4に抑えて動かすスクリプト。
- CPUとGPUを組み合わせて、限られたリソースで最高のレスポンス（秒間20トークン以上）を出す設定。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">RTX 4060 Ti 16GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">VRAM 16GB搭載で、8Bモデルを最高精度で余裕を持って動かせる現実的な選択肢。</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

前提知識として、ターミナル（コマンドプロンプト）の基本操作と、Pythonの環境構築ができることを想定しています。

## 先に確認するスペック・料金

ローカルLLMを動かす上で、最も重要なのは「VRAM（ビデオメモリ）」の容量です。
メインメモリ（RAM）でも動きますが、推論速度は10倍以上の差が出ます。
私がRTX 4090を2枚挿しているのは、合計48GBのVRAMがあれば、現存する実用的なモデルのほとんどを最高精度で動かせるからです。

最低でもVRAM 8GB以上のNVIDIA製GPU（RTX 3060 12GBがコスパ最高です）を推奨します。
Macユーザーなら、ユニファイドメモリを32GB以上積んだM2/M3チップ搭載モデルがあれば、非常に快適です。
メモリが8GBしかないPCの場合、最小クラスのモデル（3B以下）しか動かせず、実務での利用は厳しいのが現実です。

導入にかかる費用は、PCさえあれば無料です。
API経由での課金も一切発生しません。
電気代は、4090をフル稼働させると1時間あたり20円〜30円程度かかりますが、検証中だけであれば無視できるレベルです。

## なぜこの方法を選ぶのか

ローカルLLMを動かす手段は、OllamaやLM Studioなど、今は他にもたくさんあります。
それでも私が「llama.cpp」と「GGUF」を推奨するのは、カスタマイズ性とデプロイの柔軟性が圧倒的だからです。

Ollamaは内部でllama.cppを使っていますが、細かい量子化パラメータの調整や、最新の量子化手法（IQ4_XSなど）を試すにはllama.cppを直接叩くのがベストです。
また、GGUF形式は「1つのファイルにモデルの重みもメタデータも全て入っている」という特性があり、管理が非常に楽です。
一度構築すれば、Pythonから数行で呼び出せるため、実務で自社データを扱わせるRAG（検索拡張生成）などのシステムにも組み込みやすいというメリットがあります。

## Step 1: 環境を整える

まずはllama.cppをビルドする環境を作ります。
Windowsの場合は「Git for Windows」と「CMake」、そして「Visual Studio 2022（C++によるデスクトップ開発にチェック）」が必要です。

```bash
# リポジトリのクローン
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp

# ビルド用ディレクトリの作成
mkdir build
cd build

# NVIDIA GPU（CUDA）を使う場合の設定
# これをしないとCPU推論になり、1文字ずつゆっくり出力されることになります
cmake .. -DGGML_CUDA=ON

# ビルド実行
# -j は並列処理数です。PCのコア数に合わせて調整してください
cmake --build . --config Release -j 8
```

cmake時に `-DGGML_CUDA=ON` を指定するのが最大のポイントです。
Macユーザーなら `-DGGML_METAL=ON` を指定してください。
これを行わないと、どれだけ高価なGPUを積んでいても、そのパワーを1%も発揮できません。

⚠️ **落とし穴:**
Windows環境で `cmake` が通らない場合、ほとんどが「パスが通っていない」か「Visual Studioのコンパイラが古い」ことが原因です。
特に、NVIDIAのCUDA Toolkit（12.x系を推奨）がインストールされているかを事前に確認してください。
インストール後にPCを再起動しないと、cmakeがCUDAを見つけてくれないことがあります。

## Step 2: 基本の設定

次に、モデルをダウンロードして量子化（ファイルサイズを小さくする工程）を行います。
今回は、日本語性能が高い「Llama-3-8B」系のモデルを例にします。
Hugging Faceから `Safetensors` 形式のファイルを落としてきても良いですが、最近は最初からGGUF形式で配布している有志も多いです。

ここでは、自分で量子化を行うためのPython環境設定を解説します。
量子化することで、15GBあるモデルファイルを約5GB（4bit量子化）まで軽量化でき、メモリ消費を劇的に抑えられます。

```bash
# 必要なライブラリのインストール
# llama.cppのルートディレクトリに戻ってから実行
cd ..
pip install -r requirements.txt

# 量子化ツールの準備
# 元のモデル（FP16/BF16）をGGUF形式に変換します
# ※既にGGUF形式を落としている場合は、このステップは飛ばしてOKです
python convert_hf_to_gguf.py モデルがあるフォルダパス --outfile model-f16.gguf
```

次に、この `f16` ファイルを「4bit量子化」します。
私が実務で最も多用するのが `Q4_K_M` という設定です。
精度低下が極めて少なく、計算速度とファイルサイズのバランスが最強だからです。

```bash
# build/bin/Release（Windows）または build/bin（Linux/Mac）にある量子化実行ファイルを使用
./build/bin/llama-quantize model-f16.gguf model-Q4_K_M.gguf Q4_K_M
```

なぜ `Q4_K_M` なのか。
8bit（Q8_0）にすれば精度は上がりますが、ファイルサイズは倍になります。
逆に2bitまで下げると、回答が支離滅裂になります。
数多くの案件で比較検証した結果、8Bクラスのモデルなら `Q4_K_M` が最も「仕事で使える」落としどころだと確信しています。

## Step 3: 動かしてみる

いよいよ、量子化したモデルを動かします。
まずはコマンドラインから、GPUが正しく使われているかを確認しましょう。

```bash
# 推論の実行
./build/bin/llama-cli -m model-Q4_K_M.gguf -p "AI専門ブロガーのねぎさんに、ローカルLLMの魅力を3行で説明してください。" -n 128 -ngl 33
```

ここで重要な引数が `-ngl 33` （Number of GPU Layers）です。
これは「モデルの層のうち、いくつをGPUに載せるか」という指定です。
Llama-3-8Bの場合、全部で33層あります。
VRAMに余裕があるなら、すべての層をGPUに載せる（モデルによって異なりますが、33や81など）ことで、爆速の推論が可能になります。

### 期待される出力

```text
llama_print_timings: prompt eval time = 12.50 ms / 22 tokens ( 0.57 ms per token, 1760.00 tokens per second)
llama_print_timings: eval time = 2500.00 ms / 50 tokens ( 50.00 ms per token, 20.00 tokens per second)

回答：
1. データが外部に漏れないため、機密情報を安心して扱えます。
2. インターネットがなくても、高速かつ無料で推論が可能です。
3. 量子化技術を使えば、市販のPCでも最新AIがサクサク動きます。
```

出力結果の `eval time` が秒間20トークン程度出ていれば、人間が読むスピードよりも速いので合格点です。
もし秒間1〜2トークンしか出ていない場合は、GPUが使われずCPU推論になっている可能性が高いです。

## Step 4: 実用レベルにする

単に動かすだけでなく、Pythonから呼び出して自作アプリに組み込めるようにします。
`llama-cpp-python` というライブラリを使うのが最もスマートです。
これを使えば、OpenAI API互換のサーバーを立てることも可能です。

```python
import os
from llama_cpp import Llama

# モデルのパスを指定
# n_gpu_layers=-1 は「全レイヤーをGPUに載せる」という便利な設定です
model_path = "./model-Q4_K_M.gguf"

# モデルの初期化
llm = Llama(
    model_path=model_path,
    n_gpu_layers=-1, # 全てGPUに振る
    n_ctx=4096,      # コンテキストサイズ（記憶の長さ）。用途に合わせて増やす
    verbose=False
)

# 推論実行
# stream=True にすることで、ChatGPTのように1文字ずつ出力される心地よい体験が作れます
def ask_ai(prompt):
    print(f"User: {prompt}")
    print("AI: ", end="", flush=True)

    output = llm(
        f"Q: {prompt} A:",
        max_tokens=512,
        stop=["Q:", "\n"],
        echo=False,
        stream=True
    )

    for chunk in output:
        text = chunk['choices'][0]['text']
        print(text, end="", flush=True)
    print("\n")

# 実用的なエラーハンドリングを含めた呼び出し
try:
    ask_ai("Pythonで株価予測をするスクリプトの骨子を書いて")
except Exception as e:
    print(f"エラーが発生しました。VRAM不足の可能性があります: {e}")
```

実務で使う際のポイントは `n_ctx` （コンテキストウィンドウ）の設定です。
これを大きくしすぎると、VRAMを大量に消費します。
デフォルトの512では短いですが、RAGなどで長い文書を読み込ませるなら、自分のGPUと相談しながら `8192` や `16384` 程度まで広げるのが一般的です。

また、`verbose=False` を指定しないと、内部のログが画面を埋め尽くします。
ユーザー向けのツールを作る際は、この設定を忘れずに入れておきましょう。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `CUDA error: out of memory` | GPUのメモリが足りない | `n_gpu_layers` を少しずつ減らす（例: 33 → 20） |
| `CMAKE_C_COMPILER not found` | Visual Studio等が未インストール | Visual Studio Build Toolsを入れ、C++開発環境を有効にする |
| 回答が途中で切れる | `max_tokens` が小さい | パラメータの `max_tokens` を 1024 などに増やす |
| 動作が異常に重い | CPUで動いている | `n_gpu_layers` が 0 になっていないか、ビルド時にCUDAを有効にしたか再確認 |

## 次のステップ

ここまでの手順で、あなたは「自分の手でモデルを最適化し、プログラムから制御する」というローカルLLMの核心部分をマスターしました。
これからは、以下の3つの方向に進むのがおすすめです。

1. **RAG（検索拡張生成）の構築:**
自社のPDFや社内Wikiの情報をベクトル化して、llama.cppと連携させてみてください。
完全にオフラインで動く「社内専用AI」が作れます。

2. **OpenAI互換サーバーの起動:**
`python -m llama_cpp.server --model model-Q4_K_M.gguf` を実行すれば、既存のChatGPT向けアプリ（Cursorなど）の接続先を自分のPCに変更できます。
これにより、課金なしで開発支援AIを使い倒せます。

3. **マルチモーダルへの挑戦:**
Llavaなどの画像認識モデルも、llama.cppで動かせます。
防犯カメラの映像をローカルで解析して、「不審者がいたら通知する」といったエッジAI的な活用も視野に入ってきます。

ローカルLLMの世界は、一度足を踏み入れると「APIの残り残高」を気にするストレスから解放されます。
ぜひ、この自由な環境で自分だけのAI活用法を追求してみてください。

## よくある質問

### Q1: 量子化すると、どれくらい頭が悪くなるのですか？

8bit量子化なら人間には差がわかりません。
4bit（Q4_K_M）でも、ベンチマーク上の低下は数%以内です。
それ以上に「VRAMに載るかどうか」のほうが重要で、GPUで高速に回せるメリットのほうが圧倒的に大きいです。

### Q2: メモリ（RAM）が16GBしかないのですが、動きますか？

8Bクラスのモデルを4bit量子化したファイル（約5GB）であれば、16GBのメモリでも十分動きます。
ただし、GPUがない場合はCPU推論になるため、1秒間に数文字という「ちょっと遅いタイピング」程度の速度になります。

### Q3: どのモデルをダウンロードすればいいか迷います。

まずは「Llama-3-8B-Instruct」の日本語強化版（Llama-3-Swallowなど）を探してみてください。
英語で良ければオリジナルのLlama-3が最強ですが、日本語での自然さを求めるなら、国内の有志が調整したモデルが使いやすいです。

---

## あわせて読みたい

- [llama.cppとGGUFを使って手元のPCで高性能なLLMを高速動作させる環境を構築します。](/posts/2026-07-11-llamacpp-gguf-python-setup-guide/)
- [llama.cppとGGUF量子化でローカルLLMを動かす完全ガイド](/posts/2026-08-22-llamacpp-gguf-local-llm-beginner-guide/)
- [llama.cppとGGUF量子化でローカルLLMを爆速かつ低コストに動かす方法](/posts/2026-11-14-llama-cpp-gguf-python-local-llm-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "量子化すると、どれくらい頭が悪くなるのですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "8bit量子化なら人間には差がわかりません。 4bit（Q4KM）でも、ベンチマーク上の低下は数%以内です。 それ以上に「VRAMに載るかどうか」のほうが重要で、GPUで高速に回せるメリットのほうが圧倒的に大きいです。"
      }
    },
    {
      "@type": "Question",
      "name": "メモリ（RAM）が16GBしかないのですが、動きますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "8Bクラスのモデルを4bit量子化したファイル（約5GB）であれば、16GBのメモリでも十分動きます。 ただし、GPUがない場合はCPU推論になるため、1秒間に数文字という「ちょっと遅いタイピング」程度の速度になります。"
      }
    },
    {
      "@type": "Question",
      "name": "どのモデルをダウンロードすればいいか迷います。",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "まずは「Llama-3-8B-Instruct」の日本語強化版（Llama-3-Swallowなど）を探してみてください。 英語で良ければオリジナルのLlama-3が最強ですが、日本語での自然さを求めるなら、国内の有志が調整したモデルが使いやすいです。 ---"
      }
    }
  ]
}
</script>

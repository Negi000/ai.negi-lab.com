---
title: "llama.cppとGGUFでローカルLLMを動かす方法：PCスペック別設定ガイド"
date: 2026-12-20T00:00:00+09:00
slug: "llamacpp-gguf-local-llm-guide-beginners"
cover:
  image: "/images/posts/2026-12-20-llamacpp-gguf-local-llm-guide-beginners.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "llama.cpp 使い方"
  - "GGUF 量子化"
  - "Llama-3.1 ローカル"
  - "Python LLM 構築"
---
**所要時間:** 約40分 | **難易度:** ★★☆☆☆

## この記事で作るもの

自分のPCリソースを最大限に活用して、Llama-3.1などの最新AIをオフライン・高速で動作させるPython実行環境を構築します。
「ただ動かす」だけでなく、VRAM（ビデオメモリ）の容量に合わせて最適な推論速度を引き出すための、量子化モデルの選定とパラメータ設定までを網羅します。
最終的には、既存のPythonプログラムから自作のローカルLLMサーバーを呼び出し、機密データを外部に送らずに要約やコード生成を行うスクリプトを完成させます。

前提知識：
- 基本的なコマンドライン操作（cd, git, pipなど）ができる
- Python 3.10以上の環境がインストールされている

必要なもの：
- インターネット接続（モデルのダウンロードに5GB〜20GB程度使用）
- NVIDIA製GPU（RTX 3060以上推奨）またはApple Silicon搭載Mac（M1以上）
- 16GB以上のシステムメモリ

## 先に確認するスペック・料金

ローカルLLMを実務で使うための最低ラインは「VRAM 12GB」です。
RTX 3060 12GB版なら3万円台で手に入りますが、7B〜8Bクラスのモデルを快適に動かすならこれがスタートラインになります。
もしVRAMが8GB以下の場合、動作はしますが推論速度が1秒間に数文字程度まで落ち、実用性が著しく低下することを覚悟してください。

Macユーザーの場合、ユニファイドメモリの恩恵でメモリ量＝VRAM量として扱えるため、16GB以上のメモリを積んだモデルなら非常に快適です。
私はRTX 4090を2枚挿していますが、これは70Bクラスの巨大なモデルを仕事で検証するためであり、個人の学習や小規模なタスクならRTX 4060 Ti 16GB版が最もコストパフォーマンスに優れています。
クラウドAPI（GPT-4oなど）を使う場合、月額$20や従量課金が発生しますが、llama.cppによるローカル運用は電気代以外「完全無料」です。

## なぜこの方法を選ぶのか

ローカルでLLMを動かす手段は、OllamaやLM Studioなど他にも存在します。
しかし、あえてllama.cppとGGUF形式を選ぶ理由は、エンジニアとしての「制御性の高さ」と「圧倒的な軽量さ」にあります。
llama.cppはC++で書かれており、依存関係が非常に少なく、CPUのみの環境からマルチGPU環境まで、コンパイルオプション一つで最適化できます。

GGUF（GPT-Generated Unified Format）は、量子化（モデルの軽量化）の情報を一つのファイルに保持できるフォーマットです。
この形式を使えば、32bitの浮動小数点で構成された巨大なモデルを、精度を維持したまま4bitや8bitに圧縮してVRAMに収めることができます。
「どの程度の精度低下を許容し、どれだけの速度を出すか」を自分で1bit単位でコントロールできるのが、この手法の最大のメリットです。

## Step 1: 環境を整える

まずはllama.cppをビルドするためのツールをインストールします。
バイナリをダウンロードするだけでも動きますが、自分のPCのCPU/GPU命令に最適化するために、ソースからのビルドを推奨します。

```bash
# Windows (PowerShell) の場合。Git, CMake, VS Build Toolsが必要です。
# NVIDIA GPUを使うためのフラグを立ててクローン
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp

# ビルド用ディレクトリの作成
mkdir build
cd build

# CUDA（NVIDIA GPU）を有効化してビルド
# Macの場合は -DGGML_METAL=ON を使用してください
cmake .. -DGGML_CUDA=ON
cmake --build . --config Release
```

このコマンドは、llama.cppのソースコードをローカルに落とし、お使いのGPU（CUDA）で動くように「翻訳」する作業をしています。
Release構成でビルドすることで、デバッグ用のコードが除かれ、最高の推論パフォーマンスが発揮されます。

⚠️ **落とし穴:**
Windows環境で「cmakeが見つかりません」というエラーが出る場合、Pathが通っていないか、Visual StudioのC++によるデスクトップ開発ワークロードがインストールされていません。
また、NVIDIA GPUを使っているのに推論が遅い場合は、CUDA Toolkit（12.x以上）がインストールされているか必ず確認してください。

## Step 2: モデルのダウンロードと量子化の選択

次に、動作させるモデル本体（GGUFファイル）をHugging Faceから取得します。
今回は「Llama-3.1-8B-Instruct」を例にします。

```bash
# huggingface-cliをインストール（モデルのダウンロードを高速化するため）
pip install huggingface_hub

# 8BモデルのQ4_K_M（4bit量子化）をダウンロード
# 4bit量子化は、精度をほぼ維持しつつ、サイズを1/4に抑える「実務の黄金律」です
huggingface-cli download lmstudio-community/Meta-Llama-3.1-8B-Instruct-GGUF Meta-Llama-3.1-8B-Instruct-Q4_K_M.gguf --local-dir . --local-dir-use-symlinks False
```

ここで「Q4_K_M」というタイプを選んだのには明確な理由があります。
量子化にはQ2（2bit）からQ8（8bit）までありますが、Q2は出力が支離滅裂になりやすく、Q8はファイルサイズが大きすぎてVRAMを圧迫します。
Q4_K_Mは、重要な重みには高いビット数を割り当て、そうでない部分を削る賢い手法（K-Quants）を採用しており、8Bモデルなら約5GBのVRAMで動作します。

## Step 3: 動かしてみる

ビルドした実行ファイルを使って、実際にLLMに質問を投げます。
ここでは「サーバーモード」ではなく、シンプルな「対話モード」で動作確認をします。

```bash
# llama.cpp/build/bin/Release に実行ファイルがある前提
./llama-cli -m Meta-Llama-3.1-8B-Instruct-Q4_K_M.gguf \
  -n 512 \
  --color \
  -i \
  -ngl 33 \
  -p "あなたは優秀なアシスタントです。日本語で答えてください。以下はユーザーからの質問です。"
```

各設定項目の意味：
- `-m`: 使用するモデルファイルのパス。
- `-n 512`: 最大で生成するトークン（文字数のようなもの）の数。
- `-ngl 33`: 「GPUレイヤー数」。8Bモデルなら33を指定すると、全ての計算をGPUで行います。VRAMが足りない場合はこの数字を減らします。
- `-i`: インタラクティブモード。人間とAIが対話形式でやり取りできます。

### 期待される出力

```text
llama_print_timings: prompt eval time = 150.23 ms / 24 tokens ( 6.26 ms per token)
llama_print_timings:        eval time = 4500.12 ms / 120 tokens ( 37.50 ms per token)
> こんにちは、何かお手伝いできることはありますか？
```

eval time（生成速度）が 30〜50ms per token 程度（1秒間に20〜30文字）出ていれば、人間が読む速度を上回っており、実用レベルと言えます。

## Step 4: 実用レベルにする

単体で動かすだけでは不便なので、PythonからAPIとして呼び出せるようにします。
`llama-cpp-python`というライブラリを使い、自作アプリに組み込める形式に拡張しましょう。

```python
import os
from llama_cpp import Llama

# モデルのパスを指定
# パスが通っていないとエラーになるため、絶対パスでの指定を推奨します
model_path = os.path.abspath("Meta-Llama-3.1-8B-Instruct-Q4_K_M.gguf")

# LLMの初期化
# n_gpu_layers=-1 は「可能な限り全ての計算をGPUに投げる」という設定です
llm = Llama(
    model_path=model_path,
    n_gpu_layers=-1,
    n_ctx=2048, # コンテキストウィンドウ（過去の会話を覚える長さ）
)

def ask_ai(question):
    # 構造化されたプロンプトの作成
    prompt = f"User: {question}\nAssistant: "

    response = llm(
        prompt,
        max_tokens=256,
        stop=["User:", "\n"], # 生成を止めるキーワード。これがないとAIが一人芝居を始めます
        echo=False
    )

    return response["choices"][0]["text"].strip()

# 実行
if __name__ == "__main__":
    result = ask_ai("Pythonで素数を判定する関数を書いてください。")
    print(f"AIの回答:\n{result}")
```

このスクリプトでは、`n_ctx`を2048に設定しています。
これを大きくしすぎるとVRAM消費量が急増するため、最初は2048〜4096程度で運用し、必要に応じて増やすのがセオリーです。
また、`stop`パラメータを設定することで、ローカルLLM特有の「出力が止まらずに勝手に会話を捏造する」現象を防いでいます。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| CUDA error: out of memory | VRAM容量に対してモデルが大きい、またはGPUレイヤーを載せすぎ | `-ngl`（n_gpu_layers）の値を減らす。またはより小さい量子化（Q3_K_S等）を使う |
| 無意味な文字列がループする | モデルのテンプレート形式（Chat Template）が不適切 | Llama-3なら `<|begin_of_text|>` 等の特殊タグを含むプロンプト形式に修正する |
| 動作が異常に遅い（0.1 token/sなど） | GPUが使われず、CPUのみで推論している | ビルド時に `GGML_CUDA=ON` が反映されているか確認。ドライバとToolkitのバージョンを合わせる |

## 次のステップ

ここまでの手順で、外部サーバーに1円も払わずにLLMをフル活用する土台が整いました。
次に挑戦すべきは「RAG（検索拡張生成）」の実装です。
今回構築したllama.cppのAPIをバックエンドとして使い、自分のPC内にあるPDFやMarkdownファイルをベクトルデータベース（ChromaDBなど）に読み込ませてみてください。

「自分の過去の日記や仕事のメモをすべて記憶したAI」をオフラインで構築できるのは、ローカルLLMならではの特権です。
また、複数のGPUを積んでいる場合は、モデルを分割してロードする機能もllama.cppには備わっています。
もし推論速度に満足できなくなったら、次はモデルをFP8（8bit浮動小数点）で動かすための変換ツールに手を出してみるのも面白いでしょう。

## よくある質問

### Q1: NVIDIA以外のGPU、例えばAMDのRadeonでも動かせますか？

動作します。llama.cppはROCm（AMD向けライブラリ）をサポートしています。ビルド時に `-DGGML_HIPBLAS=ON` を指定してください。ただし、CUDAほど情報が多くないため、ドライバ周りのトラブル解決にはある程度の慣れが必要です。

### Q2: 性能が低いノートPCでも動かす方法はありますか？

あります。モデルの量子化サイズを極限まで下げた「Q2_K」などを選び、GPUレイヤーを0に設定してCPUのみで動かしてください。生成速度は遅いですが、要約などの非リアルタイムなタスクであれば、一晩中回しておくような使い方が可能です。

### Q3: llama.cppで動かせるモデルはどうやって探せばいいですか？

Hugging Faceで「GGUF」と検索してください。Bartowski氏やMaziyarPanahi氏といった有名な投稿者が、最新モデルをすぐにGGUF形式に変換して公開してくれています。基本的には「Instruct」と名の付く、対話用に調整されたモデルを選ぶのが正解です。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">RTX 4060 Ti 16GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">VRAM 16GBで8Bモデルを余裕を持って動かせる、個人開発者の最適解</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

---

## あわせて読みたい

- [llama.cpp 使い方 入門！GGUF量子化でローカルLLMを動かす全手順](/posts/2026-09-29-llamacpp-gguf-local-llm-setup-guide/)
- [llama.cppとGGUFでローカルLLMを動かす方法](/posts/2026-11-15-llamacpp-gguf-python-setup-guide/)
- [llama.cpp 使い方 入門：GGUF量子化モデルをローカルで爆速実行する方法](/posts/2026-12-19-llamacpp-gguf-setup-guide-for-beginners/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "NVIDIA以外のGPU、例えばAMDのRadeonでも動かせますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "動作します。llama.cppはROCm（AMD向けライブラリ）をサポートしています。ビルド時に -DGGMLHIPBLAS=ON を指定してください。ただし、CUDAほど情報が多くないため、ドライバ周りのトラブル解決にはある程度の慣れが必要です。"
      }
    },
    {
      "@type": "Question",
      "name": "性能が低いノートPCでも動かす方法はありますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "あります。モデルの量子化サイズを極限まで下げた「Q2K」などを選び、GPUレイヤーを0に設定してCPUのみで動かしてください。生成速度は遅いですが、要約などの非リアルタイムなタスクであれば、一晩中回しておくような使い方が可能です。"
      }
    },
    {
      "@type": "Question",
      "name": "llama.cppで動かせるモデルはどうやって探せばいいですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Hugging Faceで「GGUF」と検索してください。Bartowski氏やMaziyarPanahi氏といった有名な投稿者が、最新モデルをすぐにGGUF形式に変換して公開してくれています。基本的には「Instruct」と名の付く、対話用に調整されたモデルを選ぶのが正解です。 {{< rawhtml >}} <div style=\"border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa\"> <p style=\"margin:0 0 4px;font-size:13px;color:#888\">📦 この記事に関連する商品（楽天メインで価格確認）</p> <strong style=\"font-size:16px\">RTX 4060 Ti 16GB</strong> <p style=\"color:#555;margin:8px 0;font-size:14px\">VRAM 16GBで8Bモデルを余裕を持って動かせる、個人開発者の最適解</p> <div style=\"display:flex;gap:8px;flex-wrap:wrap\"> <a href=\"https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold\">楽天で価格を見る</a> <a href=\"https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold\">Amazonでも確認</a> </div> <p style=\"margin:8px 0 0;font-size:11px;color:#aaa\">※アフィリエイトリンクを含みます</p> </div> {{< /rawhtml >}} ---"
      }
    }
  ]
}
</script>

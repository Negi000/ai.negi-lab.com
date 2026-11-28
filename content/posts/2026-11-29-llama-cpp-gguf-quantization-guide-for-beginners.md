---
title: "llama.cppとGGUF量子化の入門：小さなモデルで変換・比較する"
date: 2026-11-29T00:00:00+09:00
slug: "llama-cpp-gguf-quantization-guide-for-beginners"
description: "llama.cppの現行CMake手順で小型モデルをGGUFに変換し、FP16とQ4_K_Mの容量、速度、出力を比較する入門です。"
cover:
  image: "/images/posts/2026-11-29-llama-cpp-gguf-quantization-guide-for-beginners.jpg"
  alt: "GGUF量子化を解説する記事のイメージ"
  relative: false
categories:
  - "AI Guide"
tags:
  - "llama.cpp"
  - "GGUF"
  - "ローカルLLM"
---

ローカルで動くかを知りたいだけなら、まず開発元が案内する配布済みGGUFを読み込むのが手軽です。この記事では一歩進めて、小さな元モデルを **FP16のGGUFに変換し、Q4_K_M版を作って比べる** 手順を紹介します。PCの買い替えは不要です。

> 訂正：初出の旧ビルド手順とツール名を更新し、未確認の速度・メモリ削減率や購入推奨を削除しました。以下は公式資料に沿った手順であり、当サイトの実機ベンチマークではありません。

## 1. llama.cppを準備する

以下はmacOSまたはLinuxのシェル例です。Git、CMake、C/C++コンパイラ、Pythonを用意します。macOSではXcode Command Line Toolsが必要です。[llama.cppの公式ビルド手順](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md)ではmacOSのMetalが既定で有効です。Windowsでは同じCMake方式を使えますが、コンパイラの準備と実行ファイルの出力先が異なるため、公式手順を参照してください。

```sh
git clone https://github.com/ggml-org/llama.cpp.git
cd llama.cpp
git rev-parse HEAD
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release -j 4
```

再現性が必要なら、ビルドしたコミットとビルド条件を記録します。NVIDIA GPUを使うビルドは、まず標準構成で動くことを見てから、公式のCUDA手順に切り替えると切り分けやすくなります。

## 2. 小さい元モデルで変換と量子化を試す

例は[Qwen公式のQwen2.5-0.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct)です。元モデル、一時的なFP16ファイル、最終GGUFの保存領域を用意してください。制限付きモデルを選ぶ場合は、別途そのアクセス条件とライセンスを確認します。

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements/requirements-convert_hf_to_gguf.txt
python -m pip install huggingface_hub
mkdir -p models
hf download Qwen/Qwen2.5-0.5B-Instruct --local-dir models/qwen25-05b
python convert_hf_to_gguf.py models/qwen25-05b --outtype f16 --outfile models/qwen25-05b-f16.gguf
./build/bin/llama-quantize models/qwen25-05b-f16.gguf models/qwen25-05b-q4_k_m.gguf Q4_K_M
```

ダウンロード方法は[Hugging FaceのCLI資料](https://huggingface.co/docs/huggingface_hub/en/guides/cli)、量子化の引数は[llama-quantizeの公式資料](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md)で確認できます。Q4_K_Mは比較を始めるための候補で、用途を問わず最適という意味ではありません。すでに量子化したファイルをさらに量子化すると品質が変わるので、この例は元の重みから作ります。

## 3. 同じ入力で比べる

```sh
ls -lh models/qwen25-05b-{f16,q4_k_m}.gguf
./build/bin/llama-cli -m models/qwen25-05b-f16.gguf -c 1024 -n 64 -ngl 0 -p "量子化を一文で説明してください。"
./build/bin/llama-cli -m models/qwen25-05b-q4_k_m.gguf -c 1024 -n 64 -ngl 0 -p "量子化を一文で説明してください。"
```

まずCPU条件を揃え、ファイル容量、推論時のメモリ、生成速度、回答の使いやすさを別々に見ます。ファイルが小さくなった割合と、実行時メモリが減った割合は同じではありません。実行中はモデル以外に、過去のトークンを保持するKVキャッシュなども使うためです。機材を選ぶなら、自分のモデルとコンテキスト長で測った値を基準にしてください。

## よくある質問

### 最初からGPUを買う必要はありますか？

ありません。まず小型モデルを今のPCで動かし、メモリ使用量、生成速度と回答の質を確認します。

### 配布済みGGUFと自分で量子化する手順はどちらが簡単ですか？

最初に動かすだけなら、配布元が確認できるGGUFを使う方が簡単です。自作の手順は、元モデルから異なる設定を比較したいときに向いています。

### ファイルサイズの差で実行中のメモリも分かりますか？

分かりません。実行中はモデルに加えてKVキャッシュや作業領域も使用します。コンテキスト長などの条件も揃えて別々に測ります。

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "最初からGPUを買う必要はありますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "ありません。まず小型モデルを今のPCで動かし、メモリ使用量、生成速度と回答の質を確認します。"
      }
    },
    {
      "@type": "Question",
      "name": "配布済みGGUFと自分で量子化する手順はどちらが簡単ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "最初に動かすだけなら、配布元が確認できるGGUFを使う方が簡単です。自作の手順は、元モデルから異なる設定を比較したいときに向いています。"
      }
    },
    {
      "@type": "Question",
      "name": "ファイルサイズの差で実行中のメモリも分かりますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "分かりません。実行中はモデルに加えてKVキャッシュや作業領域も使用します。コンテキスト長などの条件も揃えて別々に測ります。"
      }
    }
  ]
}
</script>

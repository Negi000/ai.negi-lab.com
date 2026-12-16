---
title: "llama.cppとGGUFの始め方：CLIとPythonを分けて試す"
description: "手元のPCで小型GGUFをまずCPUで試す方法。llama.cppのCLIとPythonバインディングの導入、GPU利用時の確認を分けて解説。"
date: 2026-09-03T00:00:00+09:00
slug: "llamacpp-gguf-local-llm-setup-guide"
cover:
  image: "/images/posts/2026-09-03-llamacpp-gguf-local-llm-setup-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "llama.cpp 使い方"
  - "GGUF 量子化"
  - "ローカルLLM 構築"
---

## まず手元のPCで、小型モデルを1つ試す

GGUFはモデルの重みなどを格納する形式です。まずは、たとえば [Qwen2.5-0.5B-Instruct-GGUF](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct-GGUF) のような小型の指示応答モデルを1つ選び、短い入力から始めます。配布元とライセンスを確認し、量子化の選び方は[GGUFの入門記事](/posts/llamacpp-gguf-local-llm-guide-for-beginners/)を参照してください。

## ターミナルで使う：llama.cppのCLI

[公式リリース](https://github.com/ggml-org/llama.cpp/releases)からOS・CPUに合うビルドを選ぶか、[公式ビルド手順](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md)に従って自分でビルドします。最初は `llama-cli` の `--help` でオプションを確認し、`-m` で保存したGGUFを指定して短い応答を試します。CPUだけで比較するなら、GPUへのレイヤー割り当てを0にして、起動ログで確認します。macOSではMetalが既定で有効なので、ビルド時にフラグを省くだけではCPU専用になりません。

## Pythonから使う：llama-cpp-python

CLIをビルドしてもPython側は設定されません。[Pythonバインディングの公式インストール手順](https://llama-cpp-python.readthedocs.io/en/latest/#installation)に従い、仮想環境に別途導入します。CPU基準は `Llama(model_path="…", n_gpu_layers=0)`。GPUを使うなら、環境に合うバックエンドを有効にしたビルドまたは対応wheelを選びます。`n_gpu_layers=-1` はGPUへの割り当てを要求する設定で、CPUビルドにGPU対応を足すものではありません。

## 買い替えは、手元で測ってから

応答速度とメモリは、モデル、量子化、コンテキスト長、ビルド、割り当てで変わります。CPUとGPUを併用してもメモリ不足は起こり得ます。まず同じモデル・入力で読み込み可否、メモリ使用量、応答時間を測ってください。比較しないまま「秒速40トークン」や「落ちない」を前提にしたり、GPUを買い替えたりする必要はありません。

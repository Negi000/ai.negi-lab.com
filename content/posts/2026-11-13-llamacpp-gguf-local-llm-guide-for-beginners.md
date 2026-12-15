---
title: "llama.cppとGGUF入門：CPUでの動作確認からPython・GPU設定まで"
date: 2026-11-13T00:00:00+09:00
slug: "llamacpp-gguf-local-llm-guide-for-beginners"
description: "llama.cppでGGUFモデルをCPUから試し、GPU設定とPython連携を別々に確認する手順。"
cover:
  image: "/images/posts/2026-11-13-llamacpp-gguf-local-llm-guide-for-beginners.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "llama.cpp 使い方"
  - "GGUF 量子化"
  - "ローカルLLM 環境構築"
  - "Python AI 実装"
---

手元のPCでGGUFモデルを試すなら、最初に **llama.cppのCLIで短い文章を生成** します。その後、必要な場合だけPython連携やGPU設定へ進みます。CLIが動くことと、Python側がGPUを使えることは別です。

## 1. 配布バイナリと小さなモデルを用意する

- [llama.cppの公式リリース](https://github.com/ggml-org/llama.cpp/releases)で、OS・CPUのアーキテクチャ・使いたいバックエンドに合う配布物を確認します。該当する配布物がなければ、[公式のCMakeビルド手順](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md)を使います。
- GGUFはモデル重みなどを収めたファイル形式、`Q4_K_M`は量子化方式の一つです。モデル配布元でアーキテクチャの対応状況とライセンスを確認し、初回は手元のメモリに余裕を持って収められる小さめの指示追従モデルを1件選びます。サイズだけでは必要メモリは決まりません。実行時には会話の長さやキャッシュも影響します。

## 2. まずCPUで読み込みを確認する

配布物の展開先で、次を実行します。`MODEL.gguf`は手元のファイル名に置き換えてください。Windows PowerShellでは実行ファイルを `.\llama-cli.exe` と指定します。

```bash
./llama-cli --version
./llama-cli -m "./MODEL.gguf" --n-gpu-layers 0 -p "自己紹介を一文で。" -n 64
```

モデルが読み込まれ、文章が生成されるか確認します。モデルを開けないなら、まずパス、GGUFの破損、モデル形式への対応を確認してください。メモリ不足なら、コンテキスト長を下げるか、より小さいモデル・量子化を試します。

## 3. GPUを使う場合は読み込みログで確認する

macOSの標準CMakeビルドはMetalが既定で有効です。NVIDIAのCUDA対応をソースからビルドする場合は、[公式のCUDAビルド手順](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md#cuda)を参照してください。対応したバイナリでGPUに載せる層数を設定し、起動ログで実際に選ばれたバックエンドとオフロードを確認します。GPU購入を前提にする必要はありません。

## 4. Pythonは別のインストールとして扱う

`llama-cpp-python`は[公式README](https://github.com/abetlen/llama-cpp-python)に従い、仮想環境へ導入します。CLIをCUDAやMetal対応で用意しても、Pythonパッケージのバックエンドは自動で切り替わりません。Python側でGPUを使うなら、対応する配布物かビルド設定を選び、最初は短い入力に対する生成結果と起動ログを確かめてください。

モデルと依存関係を取得した後はローカルで推論できますが、別のWeb UIや外部連携に接続した場合のデータの扱いは、そのアプリの構成にも依存します。

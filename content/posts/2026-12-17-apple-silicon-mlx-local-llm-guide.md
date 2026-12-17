---
title: "Apple Silicon MacでMLX LMを試すには"
date: 2026-12-17T00:00:00+09:00
slug: "apple-silicon-mlx-local-llm-guide"
description: "手元のApple Silicon Macで、MLX LMと小型モデルを試す入門手順への案内です。"
cover:
  image: "/images/posts/2026-12-17-apple-silicon-mlx-local-llm-guide.jpg"
  alt: "MLX LM入門のイメージ"
  relative: false
categories:
  - "AI Guide"
tags:
  - "MLX"
  - "ローカルLLM"
---

MLX LMを初めて使うなら、新しいMacを買う前に、手元のApple Silicon Macで小型の量子化モデルを1回動かしてみてください。

**[小型モデルから始めるMLX LMのPython入門](/posts/apple-silicon-mlx-llm-tutorial/)** に、環境の作り方、短い回答の生成、ストリーミング対話の例をまとめています。

- 現行の [MLX LMのパッケージ定義](https://github.com/ml-explore/mlx-lm/blob/main/pyproject.toml) はPython 3.11以降を指定しています。macOSとMLXの要件は [MLXの公式インストールガイド](https://ml-explore.github.io/mlx/build/html/install.html) で確認してください。
- Pythonで生成の温度を指定するときは、`generate()` に `temp` を直接渡すのではなく、入門ガイドの例のようにサンプラーを渡します。[MLX LMの公式リポジトリ](https://github.com/ml-explore/mlx-lm) には、温度を指定しない最小例もあります。
- モデルの初回取得には通信が必要です。生成速度と必要メモリは、モデルのサイズ、量子化、入力の長さで変わります。

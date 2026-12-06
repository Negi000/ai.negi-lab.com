---
title: "Dockerで固定のPythonコードを試す：コンテナとサンドボックスの違い"
date: 2026-12-06T00:00:00+09:00
slug: "ai-agent-docker-sandbox-tutorial"
cover:
  image: "/images/posts/2026-12-06-ai-agent-docker-sandbox-tutorial.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "AIエージェント"
  - "Docker"
  - "サンドボックス構築"
  - "Python API 使い方"
description: "通常のDockerコンテナで固定サンプルだけを実行し、未確認コードを任せる場合との違いを整理します。"
---
## この手順で確認できること

普段の作業環境に Python の依存関係を増やさず、内容が分かっている計算を一度だけ実行します。Docker Engine または Docker Desktop が必要です。API キーや専用 GPU は使いません。

通常のコンテナは、コンテナを動かす Linux のカーネルを共有します。Docker Desktop が Linux VM を使っていても、通常のコンテナごとに別の VM があるわけではありません。この例は、AI が生成した未確認コードを安全に実行できるという保証ではありません。

## 固定サンプルを実行する

```sh
docker pull python:3.12-slim
docker run --rm --network none --read-only --user 65534:65534 --cap-drop ALL --security-opt no-new-privileges --memory 128m --cpus 0.5 --pids-limit 32 python:3.12-slim python -B -c "print(sum(range(1, 11)))"
```

想定出力は `55` です。イメージ取得には通信が必要ですが、実行するコンテナにはネットワークを割り当てません。手元のフォルダ・Docker ソケット・鍵などは渡しません。読み取り専用なのはコンテナのルートファイルシステムで、CPU やメモリの上限と同様、これだけで完全な隔離になるわけではありません。繰り返し検証する場合は、確認済みのイメージ digest を記録して同じイメージを使います。

## AI コーディングエージェントに作業を任せたい場合

通常の `docker run` と、[Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) は別物です。後者のローカル版はサンドボックスごとに microVM と独立した Docker Engine を持ちます。VM が分かれていても、共有フォルダ、外部通信、渡した認証情報の権限は別に確認してください。まずは公開してよいファイルだけを置いた使い捨ての作業領域で確認し、未確認の生成コードをこのサンプルに渡す運用はしないでください。

関連：[Docker コンテナのリソース制限](https://docs.docker.com/engine/containers/resource_constraints/) / [通常コンテナと Docker Sandboxes の使い分け](https://ai.negi-lab.com/posts/docker-sandbox-ai-agent-tutorial/)

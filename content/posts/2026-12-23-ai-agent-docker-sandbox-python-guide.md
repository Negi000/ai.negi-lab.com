---
title: "DockerでAIエージェントを隔離するには？ 自動コード実行の安全性と注意点"
date: 2026-12-23T00:00:00+09:00
slug: "ai-agent-docker-sandbox-python-guide"
description: "Dockerによるコード実行の隔離には限界があります。AIエージェントを検証するときに確認したい権限、秘密情報、通信、資源制限を公式資料に基づいて整理します。"
cover:
  image: "/images/posts/2026-12-23-ai-agent-docker-sandbox-python-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "AIエージェント 構築"
  - "Docker Python SDK"
  - "コード実行 サンドボックス"
  - "セキュリティ 対策"
---

> **訂正（2026年12月23日）:** 初稿では、通常のDockerコンテナを使用すればAIが生成したコードをホストに影響なく実行できると説明していました。これは安全性を保証するものではありません。未検証の自動実行コード、根拠のない性能測定や購入推奨を取り下げ、公式資料に基づく安全性の解説に改めました。

## Dockerは隔離の手段の一つ

Dockerはアプリケーションの実行環境を分離し、依存関係を管理するのに役立ちます。ただし、通常のコンテナは独立した仮想マシンと同じ境界を持つわけではありません。コンテナが利用するカーネルや、Dockerの管理機能、ホストとの共有設定も考慮する必要があります。

AIの生成したPythonコードは、実際に内容を確認するまでは信頼できるコードとして扱えません。モデルの出力をそのまま自動実行する仕組みを、一般的なDockerコンテナだけで安全に運用できるとは判断しないでください。

## Dockerを使う前に確認したいこと

| 確認項目 | 注意点 |
| --- | --- |
| 権限 | 管理機能にAIから直接アクセスさせず、必要な権限だけを付与します。 |
| ファイル | ホストの個人ファイル、秘密鍵、認証情報を共有しないことを確認します。 |
| ネットワーク | 通信を制限することは有効ですが、ファイルや権限、資源の問題をすべて防ぐ機能ではありません。 |
| リソース | メモリ、CPU、ディスク、実行時間などを制限し、異常時に停止できる設計が必要です。 |
| 実行内容 | 生成されたコードは実行前に確認し、未知の入力を無条件で実行しないようにします。 |

LinuxのDocker環境では、一般ユーザーを `docker` グループに追加すると、root相当の権限を与えることになります。これは必須の初期設定ではありません。Docker公式の[Linuxのインストール後の設定](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user)にも警告が明記されています。安易に管理権限を与えないようにしましょう。

Dockerの[Rootless mode](https://docs.docker.com/engine/security/rootless/)も権限を見直す際の選択肢です。ただし、rootless化だけで未知のコードの安全性を保証できるわけではありません。

## 最初の検証は使い捨て環境で

AIエージェントの動作を検証するときは、まず本番環境や個人データから切り離された環境を用意し、内容を確認済みの短いコードとダミーデータだけを使用してください。

モデルへの入力にも注意が必要です。コンテナ内で実行するコードの通信を制限していても、外部のモデルAPIにプロンプトやデータを送る処理が別に存在する場合があります。コンテナのネットワーク設定だけで、モデル提供元へのデータ送信がなくなるとは限りません。

未知のコードを扱う必要がある場合は、より強い隔離境界を備えた専用の検証環境を検討し、運用全体のリスクを評価してください。この記事では実データを使った検証や、安全性の保証を行っていません。

## 必要なPCスペックについて

一般的なDockerの検証に、一律のGPUやメモリ容量の下限を設定することはできません。必要な資源は実行する処理、同時に動かすコンテナ数、推論をローカルと外部APIのどちらで行うかによって変わります。既存環境で小さく検証し、実測をもとに判断するのが適切です。

## 参考資料

- [Docker Engineのセキュリティ](https://docs.docker.com/engine/security/)
- [LinuxでのDocker権限に関する公式警告](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user)
- [Docker Rootless mode](https://docs.docker.com/engine/security/rootless/)
- [Dockerのnoneネットワークドライバー](https://docs.docker.com/engine/network/drivers/none/)

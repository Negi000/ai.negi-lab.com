---
title: "DockerでAIの実行環境を分ける：通常コンテナとDocker Sandboxesの違い"
date: 2026-12-05T00:00:00+09:00
slug: "docker-sandbox-ai-agent-tutorial"
cover:
  image: "/images/posts/2026-12-05-docker-sandbox-ai-agent-tutorial.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "AIエージェント サンドボックス"
  - "Docker Sandboxes"
  - "LLM コード実行 安全"
  - "Python Docker 連携"
---

通常のDockerコンテナは、手順を確認済みのコードをホストと分けて試すのに便利です。ただし、**AIが生成した未確認コードを、普段使いのPCで自動実行してよいという意味ではありません。** この記事では固定の計算を1回だけ実行し、通常コンテナを使う範囲と、別の隔離方式を選ぶ場面を整理します。

## 固定のサンプルを1回だけ動かす

Linuxコンテナを動かせるDocker環境で、以下の固定コードを試せます。AIへの接続、APIキー、GPU、ホストのフォルダは不要です。イメージが手元になければ、最初にDockerがレジストリから取得します。実行中のコンテナはネットワークを使いません。

```bash
docker run --rm --network none --read-only --cap-drop ALL --security-opt no-new-privileges --user 65534:65534 --memory 128m --cpus 0.5 --pids-limit 32 python:3.12-slim python -I -B -c "print(sum([12, 8, 10]))"
```

期待する出力は `30` です。例はファイルを書かず、処理が終わればコンテナは削除されます。取得したイメージは別途キャッシュに残ります。コマンド末尾の固定コードを、チャットの回答や外部入力で置き換えないでください。

## 資源の上限と実行時間は別

メモリ・CPU・プロセス数の上限は、使える資源を絞る設定です。CPU上限を設定しても、終わらないプログラムが自動で停止するわけではありません。実行を自動化するなら、呼び出し側の待ち時間とは別に、実行環境に対する停止と終了確認、ログ・出力の量の制限が必要です。この固定例は、そうした自動実行基盤を実装したものではありません。

## 未確認コードはどこで動かす？

通常のLinuxコンテナは、同じDockerホスト側のカーネルを共有します。ネットワーク無効化や読み取り専用化は使える機能を絞りますが、完全隔離を保証しません。Dockerソケット、ホームディレクトリ、作業外のリポジトリ、本番の認証情報は渡さないでください。

名称が似ている **Docker Sandboxes** は別製品です。[Docker公式の隔離方式](https://docs.docker.com/ai/sandboxes/security/isolation/)では、ローカルサンドボックスごとに別のLinuxカーネルと独立したDockerデーモンを持つmicroVMを説明しています。ただし許可したワークスペースは共有されるため、そこに置いたファイルを保護するものではありません。

まずは固定サンプルと合成データで手順を確かめ、未確認コードが必要になったら、機密のない専用作業領域とVM側での隔離・終了管理を別途設計します。通常コンテナを手軽に使えることと、未確認コードを安全に任せられることは別です。

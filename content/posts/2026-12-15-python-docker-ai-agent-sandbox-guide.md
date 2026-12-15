---
title: "DockerでAI生成コードを試す前に：コンテナの隔離とWSL 2の設定"
date: 2026-12-15T00:00:00+09:00
slug: "python-docker-ai-agent-sandbox-guide"
description: "WSL 2でDockerを使う正規の設定、確認済みPythonコードの試し方、コンテナだけでは守れない範囲を整理します。"
cover:
  image: "/images/og-default.png"
  alt: "Negi AI Lab"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Docker"
  - "WSL 2"
  - "AIエージェント"
---

Dockerは、動作を確認したPythonコードを、ホストの開発環境を汚さずに試すのに便利です。ただし、**通常のコンテナは、出所不明のコードを自動実行してよいという保証にはなりません。** Linuxコンテナ同士は実行環境のカーネルを共有します。ホストのフォルダやDockerソケットを渡すと、渡した先にまで影響が及ぶ可能性があります。[Docker公式：Engineのセキュリティ](https://docs.docker.com/engine/security/)

## Windows＋WSL 2：認証なしのポートは開かない

Docker DesktopのWSL 2バックエンドと **Settings → Resources → WSL Integration** を使い、必要なディストリビューションを有効にします。通常のWSL連携に、認証・TLSなしでDockerデーモンをTCP公開する設定は不要です。互換性のためのその設定は無効のままにしてください。WSL側に別のEngineを追加して二重運用する必要もありません。[Docker公式：WSL 2の設定](https://docs.docker.com/desktop/features/wsl/)・[Docker Desktopの設定と注意点](https://docs.docker.com/desktop/settings-and-maintenance/settings/)

## 最初は中身が分かるPythonだけ

WSLのターミナルで、スクリプト生成やホストのフォルダ共有を行わず、固定の1行を実行します。

```bash
docker run --rm --network none --read-only --cap-drop ALL --security-opt no-new-privileges --user 65534:65534 --memory 128m --cpus 0.5 --pids-limit 32 python:3.12-slim python -I -B -c 'print(2 + 3)'
```

期待する出力は `5` です。イメージが手元になければ、Dockerが初回に取得します。`--network none` は実行中のコンテナの設定で、イメージの取得までオフラインにするものではありません。これは起動と出力を確認する練習で、悪意あるコードを閉じ込められるかを試すものではありません。

## 自動化するなら、実行より先に境界を決める

- **実行前：** 生成コードをそのまま実行せず、まず差分を確認します。検証には本物の作業フォルダ・認証情報・Dockerソケットを渡さず、必要なテストデータだけをコピーします。
- **実行中：** 通信、書き込み先、CPU・メモリ・プロセス数、出力サイズに上限を設けます。運用で再現する場合は、イメージを確認したダイジェストで固定します。
- **異常終了：** Python SDKなどで待機がタイムアウトしても、コンテナが止まったとは限りません。実行ごとのIDを追跡し、失敗時も停止・削除と残存確認を行い、終了コードが非ゼロなら成功扱いにしません。

不明なコードを無人で動かす用途では、普段使うPCの作業環境とは分離した使い捨てVMなどを候補にします。VMでも共有フォルダ、外向き通信、資格情報を有効にすれば、その分だけ境界は広がります。たとえば[Docker Sandboxesの分離モデル](https://docs.docker.com/ai/sandboxes/security/isolation/)はマイクロVMを用いる別機能で、通常の `docker run` とは区別してください。

この記事は公式資料に基づく構成例です。実機での性能測定や、未知のコードに対する隔離の実証は行っていません。

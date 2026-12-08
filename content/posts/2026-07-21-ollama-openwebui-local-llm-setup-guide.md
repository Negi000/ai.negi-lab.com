---
title: "OllamaとOpen WebUIを同じPCだけで使うための設定"
date: 2026-07-21T00:00:00+09:00
slug: "ollama-openwebui-local-llm-setup-guide"
lastmod: 2026-12-08T20:15:00+09:00
description: "OllamaとOpen WebUIを使うときのポート公開範囲と、文書検索を試す前の確認点。"
cover:
  image: "/images/posts/2026-07-21-ollama-openwebui-local-llm-setup-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Ollama 使い方"
  - "Open WebUI インストール"
  - "ローカルLLM 環境構築"
  - "Llama 3.1 日本語"

---

Ollamaはモデルを動かす役、Open WebUIはブラウザで操作する画面です。同じPC内だけで使うなら、モデルの選定より先に、両方のサービスがどこから接続できるかを確認してください。

> **訂正（2026年12月8日）**：以前は、接続元を限定しないDocker設定をローカル専用として紹介していました。その設定では、同じネットワーク上の別端末などから接続される可能性があります。該当する設定例を削除しました。

## 同じPCから使うときの確認点

- **Open WebUI：** Dockerでポートを割り当てるときは、同じPCのブラウザだけで使うならホスト側を `127.0.0.1` に限定します。ホストIPを省略した場合は既定で全インターフェースが対象です。[Docker公式：ポート公開](https://docs.docker.com/engine/network/port-publishing/)
- **Ollama：** ローカルAPIには認証がありません。ネットワークへそのまま公開しないでください。Open WebUIのログインは、別途公開したOllama APIを保護しません。[Ollama公式：APIの認証](https://docs.ollama.com/api/authentication)
- **文書や外部サービス：** 最初は架空の文書で試します。モデル取得には通信が必要で、外部APIやWeb検索を有効にした場合も構成に応じて通信します。「ローカル」というだけで機密性が保証されるわけではありません。

構築手順と動作確認は、[OllamaとOpen WebUI：文書検索を架空のPDFで試す](/posts/ollama-open-webui-local-llm-tutorial/) にまとめています。

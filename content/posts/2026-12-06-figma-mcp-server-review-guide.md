---
title: "Figma MCPの使い方：公式サーバーにつないでデザインを参照する"
date: 2026-12-06T00:00:00+09:00
slug: "figma-mcp-server-review-guide"
cover:
  image: "/images/posts/2026-12-06-figma-mcp-server-review-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Tools"
tags:
  - "Figma MCP server"
  - "Claude Desktop"
  - "Cursor 使い方"
  - "デザインシステム 自動化"
description: "Figma公式のリモートMCPへの接続、デスクトップ版との違い、利用枠を整理します。"
---
Figma MCP は、対応する開発ツールから Figma のデザイン情報を参照するための接続です。たとえばボタンの余白や文字スタイルを確認し、既存コンポーネントでどこまで再現できるかを整理できます。出力されたコードがそのままプロジェクトに合うとは限りません。

## まずは公式のリモート版

1. MCP 対応クライアントでリモートサーバーを追加し、URL に `https://mcp.figma.com/mcp` を指定します。クライアントに公式の Figma 接続が用意されている場合は、その手順を優先してください。
2. 表示される Figma の認可画面でサインインし、アクセスしてよいアカウントか確認します。
3. 読み取りを許可してよいデザインのフレーム URL を渡します。最初は「このボタンの余白・色・文字スタイルを整理して。まだファイルは変更しないで」と頼むと、参照結果だけ確かめられます。

公式のリモート接続に npm パッケージのインストールは不要です。クライアント別の操作は [Figma 公式のリモート設定手順](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation/) を参照してください。

## デスクトップ版を使うなら

条件を満たす場合は、Figma デスクトップアプリの Dev Mode でサーバーを有効にし、同じ PC の対応クライアントから `http://127.0.0.1:3845/mcp` を利用できます。デスクトップ側で選択したフレームを使いたいときの選択肢です。[Figma 公式のデスクトップ設定手順](https://developers.figma.com/docs/figma-mcp-server/local-server-installation/)

## 利用枠とデータの扱い

利用枠はプランやシート、ツール種別によって異なります。Starter または View／Collab シートでは、公式案内上、読み取り系ツールは月 20 回です。チームで使う場合は [最新の利用枠と権限](https://developers.figma.com/docs/figma-mcp-server/plans-access-and-permissions/) と、Figma の情報をクライアントや接続するモデルへ渡してよいかを確認してください。本記事は公式資料に基づく接続ガイドで、速度や変換精度の実測はしていません。

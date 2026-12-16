---
title: "AnimakerのAgent Max：Web版と公式MCPの違い"
date: 2026-12-16T00:00:00+09:00
slug: "agent-max-animaker-ai-video-review"
description: "動画生成ツールAgent MaxのWeb版と公式MCPの違い、クレジットと公開前の確認点を整理します。"
cover:
  image: "/images/posts/2026-12-16-agent-max-animaker-ai-video-review.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Tools"
tags:
  - "Agent Max"
  - "Animaker 使い方"
  - "AIアニメーション制作"
  - "動画生成AI"
---

Agent Maxは、Animakerがベータで提供する動画制作ツールです。[公式のWeb版](https://www.animaker.com/agent-max)では、文章の指示、台本、スライド、音声メモなどを出発点に動画を作り、生成した内容をAnimakerで編集できます。この記事は公式資料に基づく紹介で、生成時間や画質、費用を実測したレビューではありません。

## Web版とMCP、どちらを使う？

- **Web版**：まず動画案を作り、台本やシーンを確認・編集したいときの入口です。
- **公式MCP**：対応するAIアシスタントから動画を作りたい場合の連携です。[Animakerの公式MCP案内](https://www.animaker.com/mcp)ではAnimakerアカウントでの接続承認が必要で、MCP専用のAPIキーや別契約は不要と案内しています。ただし、生成や利用する機能に応じてAnimakerのクレジットを消費します。

旧版に掲載していたPythonのインストール・実行例は、Animakerの公式手順として確認できなかったため削除しました。公式MCPは、そのPythonコードで動くSDKとは別です。

## 試すなら、架空の題材で短い1本から

たとえば「架空の図書館の使い方を、日本語で30秒。貸出・返却・延長を1場面ずつ」と書き、生成後に字幕の読みやすさ、ナレーションの固有名詞、修正しやすさを確認します。クラウドサービスなので、社内資料・未公開の素材・個人を特定できる録音は、社内ルールとサービス側の取扱いが確認できるまで入れないでください。

検討時は、生成に使うクレジットと書き出し枠を分けて[公式料金ページ](https://app.animaker.com/pricing/)で確認してください。生成した動画を公開・販売する場合は、利用中のプランと素材の権利を[利用規約](https://www.animaker.com/terms-policy)で確認してください。

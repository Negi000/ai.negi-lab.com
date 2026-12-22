---
title: "skills.shで報告された悪意あるスキル：件数の意味と導入前の確認"
date: 2026-12-22T00:00:00+09:00
slug: "skills-sh-infostealer-secure-ai-hardware"
description: "JFrogが報告したWindows向け情報窃取キャンペーンと、AIエージェントに拡張スキルを入れる前の確認点を整理します。"
cover:
  image: "/images/posts/2026-12-22-skills-sh-infostealer-secure-ai-hardware.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Buyer Guide"
tags:
  - "skills.sh"
  - "AIエージェント"
  - "セキュリティ"
---

> **訂正（2026年12月22日）**：悪意あるスキルの件数と、実際に感染したPCの台数を混同しないよう記述を修正しました。また、この事例の対策に特定のGPUやVRAM容量が必要とする説明を削除しました。

## JFrogが報告したこと

[JFrogの調査報告](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)によると、AIエージェント向けスキルのディレクトリ「skills.sh」に、人気のある正規スキルに似せた悪意ある掲載物が見つかりました。報告の対象は、外部スクリプトの実行を促し、Windowsで情報窃取につながりうる配布キャンペーンです。

報告にある件数は、研究者が数えたスキルの掲載物やコピーの数です。実際に実行された回数や感染したPCの台数を示すものではありません。また、この報告だけでskills.shの基盤自体が侵害されたとは言えません。

## スキルを導入する前に確認すること

- 検索順位やダウンロード数だけで判断せず、作者の公式リポジトリと配布元が一致するか確認する。
- スキルの説明だけでなく、呼び出されるスクリプトや求められる権限も確認する。用途に関係のないアクセスや、内容を確認できない実行手順があれば導入を見送る。
- 動作確認が必要なら、本番の認証情報や個人データを置かない環境で、必要最小限の権限に絞る。

ローカル推論はモデルを動かす場所の選択であり、エージェントが実行する第三者のコードを安全にする仕組みではありません。GPUを買い足すより先に、配布元・実行内容・権限を確認してください。

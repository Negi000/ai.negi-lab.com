---
title: "Sellbirdの導入前チェック：必要な契約・メール環境・送信レビュー"
date: 2026-12-05T00:00:00+09:00
slug: "sellbird-ai-outreach-hardware-guide"
description: "Sellbird（旧Harvey）のClaude Code／Codex連携、メール運用の費用、送信承認を公式READMEから整理します。"
cover:
  image: "/images/posts/2026-12-05-sellbird-ai-outreach-hardware-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Buyer Guide"
tags:
  - "Sellbird"
  - "AI Agent"
  - "営業自動化"
---

Sellbird（旧Harvey）は、見込み先の調査からメールの下書き、返信の管理までを支援するオープンソースのツールです。**SellbirdのためにGPU搭載PCを買う必要はありません。** まず既存PCで、送信しない状態の下書きと承認画面までを試すのがおすすめです。

## 何が必要か

[公式README](https://github.com/ethanplusai/sellbird#no-model-api-bill)にある標準構成は、Python 3.11以降と、ログイン済みのClaude Code（対応するClaude契約）またはCodex CLI（Codexを使えるChatGPT契約）です。別途の従量課金型モデルAPIキーは標準経路では不要ですが、契約の利用上限は残ります。

送信には自分のメールボックスが必要です。宛先の検証や追加のデータ取得に外部サービスを使う場合は、その費用と送信データの範囲も見ておきます。PC購入費より、契約・メール環境・人が確認する時間を先に見積もる方が実態に近いです。

## 送信前に確認すること

最初は自動送信を有効にせず、自分で管理するテスト宛先だけで、下書き、送信前レビュー、返信と配信停止の扱いを確認します。公開サイトから得られる情報でも、連絡に使ってよいとは限りません。実運用に進む場合は、対象地域の規則、メール事業者の規約、宛先の扱いを先に確認してください。

## あわせて読みたい

- [OpenVikingでAIエージェントの記憶を自動進化させる：開発を加速させるGPUとMacの選び方](/posts/2026-08-19-openviking-ai-agent-database-gpu-guide/)
- [AIエージェント開発で失敗しない機材選びとMicrosoft Agent Governance Toolkit比較](/posts/2026-05-27-microsoft-agent-governance-toolkit-hardware-guide/)
- [FlowMarket レビュー：AIエージェントがB2B商談を自動生成する未来](/posts/2026-05-07-flowmarket-ai-agent-b2b-deals-review/)

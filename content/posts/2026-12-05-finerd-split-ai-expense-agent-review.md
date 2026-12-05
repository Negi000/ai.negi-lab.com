---
title: "finerd splitの使い方：グループチャットで割り勘を記録する"
date: 2026-12-05T00:00:00+09:00
slug: "finerd-split-ai-expense-agent-review"
description: "WhatsApp、Telegram、iMessage向けの割り勘ツール。立替の記録方法と、精算前に確認しておきたい点を紹介します。"
cover:
  image: "/images/posts/2026-12-05-finerd-split-ai-expense-agent-review.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Tools"
tags:
  - "finerd split"
  - "割り勘アプリ"
---

finerd splitは、旅行や食事の立替をグループチャットで記録するサービスです。[開発元の公開案内](https://www.producthunt.com/products/finerd-split)では、WhatsApp、Telegram、iMessageのグループで利用でき、無料とされています。LINEやSlackへの対応は確認できていません。この記事は公開情報に基づく紹介で、実機での精度や応答時間は測定していません。

## グループで立替を記録する

1. [finerd splitの案内](https://finerd.ai/split)を開き、普段使う対応チャットへの追加方法を確認します。
2. 参加者にボットを追加することを伝え、支払った人・金額・通貨・負担する人が分かるメッセージを送ります。例えば「私が夕食代6,000円を立て替え。3人で均等」です。日本語での認識は未検証なので、初回は少額の例で結果を確認します。
3. 記録された負担額を参加者で確認します。均等でない割り勘は、誰がどの項目を負担するか明記します。誤りや二重記録があれば直してから精算してください。

立替の記録と実際の送金は別です。精算前に、送金先・通貨・金額を自分で確かめてください。レシートを共有する場合は、割り勘に不要な氏名や会員番号を隠し、カード番号やログイン情報は投稿しないでください。

## ChatGPT向けの連携とは別

[finerdのChatGPT向けMCP](https://finerd.ai/mcp/chatgpt)は、finerdにある取引や残高などをChatGPTから扱うための別の連携です。チャットで割り勘を始めるのに、外部モデルのAPIキーや専用GPUを用意する手順は開発元の案内にありません。

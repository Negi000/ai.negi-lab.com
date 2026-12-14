---
title: "BrewPingの対応端末と使いどころ：LAN内でコーディング作業を確認"
date: 2026-12-14T00:00:00+09:00
slug: "brewping-remote-coding-agent-review"
description: "BrewPingで配布済みの端末、Android版の状況、LAN内で利用するときの注意点を公式資料で確認します。"
cover:
  image: "/images/posts/2026-12-14-brewping-remote-coding-agent-review.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Tools"
tags:
  - "BrewPing"
  - "AIエージェント 遠隔操作"
  - "Codex CLI"
  - "Claude Code"
---

BrewPingは、手元のMacやWindowsで動いているコーディングエージェントの進捗や承認待ちを、別の端末から確認するツールです。[公式README](https://github.com/banmu123/BrewPing/blob/main/README.md)をもとに紹介します。この記事ではインストールや実機での通信試験は行っていません。

## どの端末で使えるか

公式資料に掲載されている配布済みクライアントはmacOS、Windows、iPhone、Apple Watchです。AndroidとWear OSのソースもありますが、公開インストーラーはありません。公式手順はネイティブアプリをペアリングするもので、スマホのブラウザだけで使えるサービスではありません。

接続先として挙げられているエージェントはOpenCode、Claude Code、Codex CLI、piです。エージェントを動かすのは引き続きPC側。離席中の進捗確認や、内容が分かる承認要求への応答に使うのが主な用途です。

## 同じLANでも通信が暗号化されるわけではない

公式READMEはLAN内の通信に平文HTTPを使うと明記しています。承認用のトークンやエージェントとのやり取りが通るため、自分が管理する信頼できるネットワークで使ってください。公共Wi-Fiや共有ネットワークでは使わず、ポートを直接インターネットに公開しないでください。公式の公開中継サービスはありません。

iPhoneを持っていて、自宅の同じLAN内からPCの作業確認をしたい場合は候補です。Androidだけで、インストールしてすぐ使えるものを探しているなら、現時点では別の手段が向いています。

## よくある質問

### Androidのブラウザからすぐ使えますか？

公式のセットアップはネイティブアプリとのペアリングです。Androidのソースは公開されていますが、公式の公開インストーラーはありません。ブラウザだけで使えるとは案内されていません。

### 外出先からも使えますか？

標準の利用範囲は同じローカルネットワークです。公式の公開中継は提供されていません。この用途で直接インターネットへ公開することはおすすめしません。

### どのコーディングエージェントに対応していますか？

公式READMEが挙げるのはOpenCode、Claude Code、Codex CLI、piです。ClineやAiderの対応や、Pythonパッケージでの導入は確認できません。

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Androidのブラウザからすぐ使えますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "公式のセットアップはネイティブアプリとのペアリングです。Androidのソースは公開されていますが、公式の公開インストーラーはありません。ブラウザだけで使えるとは案内されていません。"
      }
    },
    {
      "@type": "Question",
      "name": "外出先からも使えますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "標準の利用範囲は同じローカルネットワークです。公式の公開中継は提供されていません。この用途で直接インターネットへ公開することはおすすめしません。"
      }
    },
    {
      "@type": "Question",
      "name": "どのコーディングエージェントに対応していますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "公式READMEが挙げるのはOpenCode、Claude Code、Codex CLI、piです。ClineやAiderの対応や、Pythonパッケージでの導入は確認できません。"
      }
    }
  ]
}
</script>

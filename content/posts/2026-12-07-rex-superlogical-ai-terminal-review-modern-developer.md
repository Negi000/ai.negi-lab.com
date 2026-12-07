---
title: "Rex by Superlogical入門：CodexやClaude Codeと使う無料ターミナル"
date: 2026-12-07T00:00:00+09:00
slug: "rex-superlogical-ai-terminal-review-modern-developer"
description: "RexはCodexやClaude Codeと連携できる無料のターミナルです。macOSでの導入方法、エージェント連携、利用料金とデータの扱いを公式資料から整理します。"
cover:
  image: "/images/posts/2026-12-07-rex-superlogical-ai-terminal-review-modern-developer.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Tools"
tags:
  - "Rex by Superlogical"
  - "AIターミナル"
  - "Warp 比較"
  - "コマンドライン 自動化"
---

本記事は公式資料に基づく紹介です。実機での速度・メモリ使用量や、他のターミナルからの移行は検証していません。

## Rexは何をするツールか

Rexは、端末のタブや分割ペインをまとめ、開発エージェントからも操作できるターミナルです。CodexやClaude Codeの代わりになるAIモデルではありません。すでに使っているエージェントと、テストやログの画面を並べて扱いたいときに役立ちます。

公式の[エージェント連携ガイド](https://www.superlogical.com/rex/docs/automate/agent-skill)では、別ペインでテストを実行する、開発サーバーを別タブに開く、終了後に結果を読む、といった例が紹介されています。まずは機密情報を含まないプロジェクトで、既存のテストを別ペインに分けると、いつもの作業との違いが分かりやすいです。

## 対応OSと導入方法

[公式ダウンロードページ](https://www.superlogical.com/rex/download)からmacOS版を入手できます。macOS 15以降が必要です。Windowsは招待制のアルファ、Linux版は開発中として案内されています（2026年12月7日確認）。導入は[公式インストール手順](https://www.superlogical.com/rex/docs/installation)を確認してください。

## 料金と比較

| 候補 | 向いている使い方 |
|---|---|
| Rex | 対応する環境で、既存のエージェント・テスト・ログをタブやペインに整理したい |
| 今使っているターミナル | いまのタブ構成とエージェントで足りていて、新たな環境移行はしたくない |

Rex本体は公式配布ページ上で無料です。連携するCodexやClaude Code、追加の外部APIやサーバーの料金は、それぞれの契約・設定によります。Rexだけを理由に、メモリの多いMacへ買い替える根拠はありません。まず手元の対応端末で、普段のIDEや開発サーバーと併用したときに確認するのが妥当です。

## データの扱い

公式サイトでは、セッションをローカルまたはリモートのRex Serverで動かす構成が説明されています。これは、連携したAIの処理も端末内で完結するという意味ではありません。業務で使う場合は、自分で確認した出力だけを渡し、接続先のデータ処理条件と社内ルールを確認してください。パスワード、トークン、個人情報を含むターミナル出力をそのまま共有しないでください。

## よくある質問

### Rexの利用に月額料金はかかりますか？

公式配布ページではRex本体は無料です。接続するClaude CodeやCodexなどの契約、API利用料、リモートの実行環境にかかる費用は別です。

### macOSにどう入れればいいですか？

公式ダウンロードページからmacOS版を入手してください。対象はmacOS 15以降です。対応OSの最新情報は公式配布ページを確認してください。

### 機密ログやソースコードを扱っても大丈夫ですか？

Rexのセッションが手元にあることと、連携したAIが外部に何も送らないことは別です。エージェントに渡す範囲と契約・設定を確認し、会社の承認がない場合は機密ログや認証情報を渡さないでください。

## あわせて読みたい

- [CartAI レビュー：ブラウザ操作不要で決済まで完結するAIエージェント](/posts/2026-07-21-cartai-review-ai-checkout-agent-guide/)
- [Trophy 2.0 レビュー ライフサイクルマーケティングをAIエージェントで自動化する](/posts/2026-12-01-trophy-2-0-ai-lifecycle-marketing-review/)
- [Dots by OpenAI 自律型エージェントの実務導入と技術仕様](/posts/2026-10-01-dots-by-openai-agent-review-and-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Rexの利用に月額料金はかかりますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "公式配布ページではRex本体は無料です。接続するClaude CodeやCodexなどの契約、API利用料、リモートの実行環境にかかる費用は別です。"
      }
    },
    {
      "@type": "Question",
      "name": "macOSにどう入れればいいですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "公式ダウンロードページからmacOS版を入手してください。対象はmacOS 15以降です。対応OSの最新情報は公式配布ページを確認してください。"
      }
    },
    {
      "@type": "Question",
      "name": "機密ログやソースコードを扱っても大丈夫ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Rexのセッションが手元にあることと、連携したAIが外部に何も送らないことは別です。エージェントに渡す範囲と契約・設定を確認し、会社の承認がない場合は機密ログや認証情報を渡さないでください。"
      }
    }
  ]
}
</script>

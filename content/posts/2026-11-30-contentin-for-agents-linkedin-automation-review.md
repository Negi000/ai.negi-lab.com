---
title: "ContentIn for Agentsの使い方：ChatGPT・ClaudeからLinkedIn投稿を確認付きで予約"
date: 2026-11-30T00:00:00+09:00
slug: "contentin-for-agents-linkedin-automation-review"
description: "ContentInの公式MCPでLinkedInに接続する手順、予約・即時公開の確認フロー、無料枠を公式資料に基づいて解説します。"
cover:
  image: "/images/posts/2026-11-30-contentin-for-agents-linkedin-automation-review.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Tools"
tags:
  - "ContentIn for Agents"
  - "LinkedIn"
  - "MCP"
  - "AIエージェント"
---

この記事は2026年11月30日に確認した[ContentInの公式セットアップガイド](https://contentin.io/linkedin-mcp-server/setup/)に基づく解説です。アカウントの接続や投稿の実機検証は行っていません。

## 何ができる？

ContentIn for Agentsを使うと、ChatGPTやClaudeで作った下書きを、会話を切り替えずにLinkedInの予約へ進められます。ただし、AIが無人で予約・公開する機能ではありません。**両方とも、確定前に本文を確認して明示的に承認する必要があります。**

公式の接続方法はMCPです。MCPは、AIアプリが外部サービスの機能を呼び出すための接続方式です。旧版で紹介したRESTエンドポイントとGPTs Actionsの設定例は公式資料で確認できなかったため、撤回しました。

## 接続する

1. ContentInで対象のLinkedInプロフィールを連携します。
2. **ChatGPT**では「アプリ」からContentInを探し、接続してContentInへサインインします。表示されない場合は、利用中のプランやワークスペースでカスタム接続が使えるか確認してください。
3. **Claude**では「コネクタ」からカスタムコネクタを追加し、サーバーURLに `https://mcp.contentin.io/mcp-server` を設定します。
4. OAuthの画面で、対象のプロフィールと求められる権限を確認します。通常の接続にAPIキーの手入力は不要です。

ブラウザで認証できない自動化環境向けには、公式ガイドに同じMCPサーバーを `X-MCP-Key` ヘッダーで利用する方法があります。チャット欄や公開リポジトリに鍵は貼らず、使うツールのシークレット管理に保存してください。接続手順と対応クライアントは[公式ガイド](https://contentin.io/linkedin-mcp-server/setup/)を参照してください。

## 予約する前に何を確認する？

初回は下書きだけを頼み、公開してよい内容に直してから予約に進むのがおすすめです。例えば、依頼はこう書けます。

> LinkedIn向けに下書きを1案作って。まだ予約も公開もしないで。本文を確認したあと、明日9時（日本時間）の予約に進みたいです。

予約の `schedule_post` と即時公開の `publish_post` は、どちらも最初の呼び出しで確認用の本文とトークンを返します。この時点では反映されません。本文・投稿先・添付・日時を見直し、問題がなければ承認します。公式ガイドによると、トークンは5分間・1回限りで、本文を変えた場合は確認からやり直します。予約後は、ContentInの予約一覧に正しい日時で1件だけ入っているかを確認してください。

## 無料枠と向いている使い方

[公式ガイド](https://contentin.io/linkedin-mcp-server/setup/)によると、無料枠はLinkedInプロフィールごとに1日2件・月30件、予約は14日先までです。画像添付には対応しますが、詳細な分析や全文体プロフィールなど、一部機能には有料プランが必要です。

週に数回の技術発信で、下書きから予約に移る手間を減らしたいなら、まず無料枠で試す価値があります。逆に、複数SNSへの一括投稿や、人が本文を見ずに予約まで確定させる運用には、この仕組みを前提にしない方がよいです。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">Dell U2723QE</strong>
<p style="color:#555;margin:8px 0;font-size:14px">AIエージェントのコードとLinkedInの投稿管理画面を並べて確認するのに最適な高精細4Kモニタ</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FDell%2520U2723QE%252027%25E3%2582%25A4%25E3%2583%25B3%25E3%2583%2581%25204K%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FDell%2520U2723QE%252027%25E3%2582%25A4%25E3%2583%25B3%25E3%2583%2581%25204K%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=Dell%20U2723QE%2027%E3%82%A4%E3%83%B3%E3%83%81%204K&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## あわせて読みたい

- [1Password for Agents レビュー：AIエージェントに秘密を教えず仕事をさせる方法](/posts/2026-10-24-1password-for-agents-security-review/)
- [Cursor for iOS レビュー：モバイルでAIエージェントにコードを書かせる実力](/posts/2026-07-01-cursor-ios-mobile-coding-agent-review/)
- [Manus Agents for Telegram 使い方と自律型AIエージェントの実践レビュー](/posts/2026-03-14-manus-agents-telegram-review-autonomous-ai-guide/)

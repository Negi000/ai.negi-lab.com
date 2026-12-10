---
title: "Little Snitch 7：Macの通信先を確認する方法と対応OS"
date: 2026-12-10T00:00:00+09:00
slug: "little-snitch-7-review-network-monitor"
description: "macOS 15.4以降に対応するLittle Snitch 7の接続ログ、ルール、料金を公式資料から整理。ルールの移行方法と通信制御の注意点も紹介します。"
cover:
  image: "/images/posts/2026-12-10-little-snitch-7-review-network-monitor.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Tools"
tags:
  - "Little Snitch 7"
  - "ファイアウォール"
  - "macOS"
---
> **訂正（2026年12月10日）：** 対応OSをmacOS 15.4以降に訂正し、公式資料で確認できないコマンド例と実測のない性能値を削除しました。本記事は公式資料に基づく紹介です。

## 何ができる？

Little Snitch 7はアプリやプロセスのネットワーク接続を確認し、ルールで許可・拒否を設定するMac向けツールです。Connection Logでは接続を時系列で追えます。アプリが急に通信できなくなった場合は、Control Centerでそのアプリの拒否履歴を確認すると、ルールが原因か切り分けられます。

接続元が分からない場合に使えるResearch Assistantは任意機能です。メーカーによると、利用を選んだ接続について、送信前に内容が表示され、プロセス名や接続先などの技術情報が送信されます。オフラインで完結する機能ではありません。[Objective Developmentの公式発表](https://www.obdev.at/press/pr/2026-12-07-Objective-Development-Releases-Little-Snitch-7.html)

## 対応環境と料金

**macOS 15.4（Sequoia）以降**が必要です。対応OSを搭載したAppleシリコン搭載MacとIntel搭載Macの両方に対応します。公式発表時点で新規は59米ドルまたは59ユーロの買い切り。v5・v6からのアップグレードは購入日に応じて39米ドル／39ユーロからで、2026年4月1日以降に購入した対象ライセンスは無料です。購入前に[公式製品ページ](https://www.obdev.at/products/littlesnitch/index.html)で現行条件を確認してください。

## ルールを別のMacへ移すには

Rules画面で選んだルールをファイルメニューから `.lsrules` としてエクスポートし、移行先でインポートします。既存のグループに取り込むときは、結合方法を確認してください。[ルールグループの公式ヘルプ](https://developer.obdev.at/resources/documentation/littlesnitch7/rules-rulegroups)

公式CLIの名前は `littlesnitch` です。管理者や上級者向けであり、通常のルール移行には画面操作で十分です。[コマンドラインの公式ヘルプ](https://help.obdev.at/littlesnitch7/admin-command-line)

## 最初に試すこと

動作を知りたいアプリを一つ選び、接続ログで接続先を確認します。理由が分からない通信をまとめて拒否するより、まず対象を絞り、拒否した場合に更新や認証などに影響が出ないか確かめる方が、原因を追いやすくなります。通信の可視化・制御を補助する道具であり、すべてのデータ流出を防げるという保証ではありません。

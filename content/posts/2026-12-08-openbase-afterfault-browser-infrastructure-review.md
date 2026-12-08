---
title: "OpenBaseとは？ 自分の環境で動かすAIエージェント向けブラウザ基盤"
date: 2026-12-08T00:00:00+09:00
slug: "openbase-afterfault-browser-infrastructure-review"
description: "AfterfaultのOpenBaseを公式資料から解説。ローカルとセルフホストの違い、操作の引き継ぎ、記録機能、ライセンスを整理します。"
cover:
  image: "/images/posts/2026-12-08-openbase-afterfault-browser-infrastructure-review.jpg"
  alt: "OpenBaseを題材にしたサムネイル"
  relative: false
categories:
  - "AI Tools"
tags:
  - "OpenBase"
  - "Afterfault"
  - "AI Agent infrastructure"
  - "セルフホスト"
---

OpenBaseは、AIエージェントが使うChromiumを自分のPCや管理するサーバーで動かすための基盤です。**ブラウザを分単位で借りる有料クラウドAPIとして紹介されている製品ではありません。** 本記事は公式資料に基づく紹介で、導入時間や速度は当サイトで測定していません。

## ローカルとセルフホストの違い

| 使い方 | 向いている場面 | 用意するもの |
| --- | --- | --- |
| ローカルモード | 自分のPCで開発中のページを開き、操作を確認する | 手元の対応ブラウザ。OpenBaseのDocker環境やAPIキーは不要 |
| Docker・Kubernetesでセルフホスト | 複数のブラウザセッションを運用し、操作をチームで確認する | 自分で管理するサーバー環境。リソース、更新、アクセス制御、ログの扱いも運用側の担当 |

ローカルモードでOpenBase用のキーが不要でも、接続するAIツールの利用料金までなくなるわけではありません。セルフホスト構成では、公式資料にBrowserbase互換APIやPlaywrightなどから接続する例があります。公式の例を、自分の開発ページや許可されたテスト環境で試すのがよいでしょう。[開発元のクイックスタート](https://github.com/afterfault/openbase#quickstart)

## 画面を見て、人が途中で引き継げる

公式資料では、ブラウザ画面をライブで見て、必要な場面だけ人が操作を引き継ぎ、その後エージェントに戻す構成が紹介されています。開発中のフォームで、エージェントがどこまで進んだかを見る、手動で一箇所だけ確認する、テスト結果を記録で振り返る、といった使い方に向いています。

操作履歴、画面、通信ログを残す場合は、誰が閲覧できるか、保存期間、テスト用アカウントの扱いを先に決めてください。まず機密情報のない開発ページで試し、既存のPlaywrightだけで十分なら基盤を追加する必要はありません。[開発元の記録機能の説明](https://github.com/afterfault/openbase/blob/main/docs/observability.md)

## プレビュー段階。ライセンスは部品ごとに確認

開発元はv0.3.5を早期プレビューと案内しています。導入前に対象のバージョンで必要な操作を確認してください。現在のライセンス資料では、サーバー・CLIは **AGPL-3.0-only**、例や埋め込みキットなど一部は **Apache-2.0** です。改変してネットワーク越しに提供する場合や再配布する場合は、利用する版のライセンス本文を確認してください。[開発元のライセンス資料](https://github.com/afterfault/openbase/blob/main/docs/licensing.md)

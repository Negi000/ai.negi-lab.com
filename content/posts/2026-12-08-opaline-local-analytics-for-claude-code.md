---
title: "Opalineの使い方：Claude Code・Codexの履歴をローカルで分析"
date: 2026-12-08T00:00:00+09:00
slug: "opaline-local-analytics-for-claude-code"
description: "Opalineの対応OS、公式配布からの導入手順、推定API費用とプラン使用量の違い、セッションログの取り扱いを解説します。"
cover:
  image: "/images/og-default.png"
  alt: "Negi AI Lab"
  relative: false
categories:
  - "AI Tools"
tags:
  - "Opaline"
  - "Claude Code"
  - "AIエージェント"
  - "コスト可視化"
  - "ローカルアナリティクス"
---

Opalineは、Claude CodeやCodexの既存セッションを取り込み、どこでコンテキストを消費したか、どのツール呼び出しで止まったかを振り返るデスクトップアプリです。新しいラッパー経由でエージェントを起動し直す必要はありません。この記事は[開発元のREADME](https://github.com/evrendom/opaline)と[公式リリース](https://github.com/evrendom/opaline/releases)に基づく紹介で、実機での速度計測は行っていません。

## 対応環境と導入方法

1. [公式リリース](https://github.com/evrendom/opaline/releases)から、自分のOSとCPUに合うファイルを選びます。macOSはApple Silicon・IntelそれぞれのDMG、Linux x64はAppImageまたはDEBです。Windowsネイティブ版とLinux ARM64版は、確認した公式配布には見当たりません。
2. macOSではDMGを開き、アプリを「アプリケーション」に移します。LinuxではAppImageに実行権限を付けて開くか、公式リリースの案内に従ってDEBをインストールします。
3. アプリを起動します。開発元によれば、同梱のローカルサービスが起動し、Claude Code、Codex、Gemini CLI、Antigravityの既存セッションを取り込みます。配布済みアプリを使う場合、別途Dockerを立ち上げる手順はありません。

## 確認するのは総量だけでなく、繰り返し

まず直近の長いセッションをひとつ開き、同じファイルの読み直し、失敗したコマンドの再試行、ユーザーが同じ訂正を繰り返した場所を探します。たとえば毎回同じテストコマンドを探しているなら、リポジトリの案内に正式なコマンドと実行ディレクトリを一行足し、次の作業で探索が減ったかを比較できます。タイムラインは、指示や設定の変更前後を見比べる用途に向いています。

## 推定API費用とプラン使用量は別

Opalineが表示するリポジトリ・モデル別の**推定API費用**は、請求額そのものではありません。一方、Claude CodeやCodexの**週次プラン使用量**は、利用枠に対してどれだけ消費したかを見る指標です。改善箇所を探すには推定費用やツール呼び出しの内訳を、枠の残りを確かめるにはプラン使用量を使います。支払額の確認は契約先の請求画面で行ってください。

## セッションログは機密を含む前提で扱う

[開発元のデータ説明](https://github.com/evrendom/opaline#how-its-built)では、Electron、Postgres、ClickHouseなどを同梱し、セッションの分析はローカルで行うとしています。元のログにはプロンプトだけでなく、ソースコード、コマンド出力、秘密情報が含まれることがあります。ローカル動作は、ログを外部に複製してよいという意味ではありません。共有レビューでは、組織のルールに従い、必要な集計や機密を除いた抜粋だけを使ってください。

対応OSで複数のエージェントを使い、読み直しや手戻りの原因を比較したい人に向いています。請求額の確認が目的なら契約先の画面から、対応する配布がない環境なら各エージェントの既存の使用量表示から始めるのが簡単です。

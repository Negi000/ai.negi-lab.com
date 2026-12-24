---
title: "Claude CodeとCursorを併用するAIコーディング実践ガイド：小さな変更とレビュー"
date: 2026-12-23T00:00:00+09:00
slug: "claude-code-cursor-ai-workflow-guide"
description: "Claude Codeで下準備、Cursorで差分確認。ダミーデータだけで株価通知ロジックを試す安全な開発手順を紹介します。"
cover:
  image: "/images/posts/2026-12-23-claude-code-cursor-ai-workflow-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Claude Code 使い方"
  - "Cursor 連携"
  - "AI コーディング"
  - "Python 自動化"
---

**訂正（2026年12月24日）:** 初版の必須API入金、特定GPU・メモリの推奨、未確認の利用料金・性能比較を撤回しました。外部アカウントや通知送信を不要とする例に変更しました。

## この記事で作るもの

Claude CodeでPythonプロジェクトの土台とテストを作り、Cursorで差分を読みながら改善する開発フローです。例題は、架空の株価データから変動率の条件を判定するローカルの通知ロジックです。実際の株価取得、Slackへの送信、売買は行いません。

## Step 1: 開発環境を準備する

[Claude Codeの公式セットアップ](https://code.claude.com/docs/en/setup)で対応OS、インストールと認証方法を確認します。公式の基本要件には4GB以上のRAMが案内されており、Windows向けのネイティブ導入方法も用意されています。利用可能な認証方式と契約は公式案内で確認します。APIへの入金がすべての利用方法で必須というわけではありません。

Claude CodeとCursorの必要容量・料金はそれぞれ確認します。ローカルモデルやDockerを併用するなら、その追加負荷も別に計測します。

## Step 2: 変更範囲を限定して依頼する

空の作業用ディレクトリを準備し、Gitで初期状態を保存してからClaude Codeを起動します。次のような依頼で、変更対象と禁止する副作用を先に分けます。

> Python標準ライブラリで、ダミーの前日価格と現在価格から変動率を計算する関数を作成してください。テストは上昇、下落、同値、価格ゼロ、条件の境界を含めてください。通信・外部サービス利用・ファイル削除・取引を行わず、変更したファイルとテスト結果を示してください。

実行を提案されたコマンドは内容を確認し、関係のない操作を許可しないようにします。

## Step 3: Cursorでレビューする

同じ作業ディレクトリをCursorで開き、Gitの差分を確認します。

- 仕様と実装が一致しているか。
- 浮動小数点の境界、ゼロ除算、エラー処理が適切か。
- ネットワーク接続や秘密情報が追加されていないか。
- テストが本当に不正入力や境界値を扱っているか。

例えば、次の関数は計算だけを行う最小例です。実際の市場データを取得するコードではありません。

```python
def change_percent(previous: float, current: float) -> float:
    if previous <= 0:
        raise ValueError("previous must be positive")
    return (current - previous) / previous * 100

assert change_percent(100.0, 104.0) == 4.0
assert change_percent(100.0, 96.0) == -4.0
```

## Step 4: 外部連携は別工程にする

将来通知機能を追加する場合は、送信先、認証情報の保管、失敗時の再試行上限、同じ通知が二度送られないことを別途確認します。今回はダミーデータのローカル処理までで完了です。

同じAIモデルやエディタでも、入力する要件やレビューの範囲で結果は変化します。複数ツールを併用する効果は同じ課題、同じテスト条件で比較し、未計測の倍速化や費用効果は前提にしないようにしましょう。

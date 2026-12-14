---
title: "Claude CodeとCursorを併用する入門：権限を絞って小さく試す"
date: 2026-12-14T00:00:00+09:00
slug: "claude-code-cursor-setup-guide"
cover:
  image: "/images/posts/2026-12-14-claude-code-cursor-setup-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Claude Code 使い方"
  - "Cursor 連携"
  - "AI コーディング"
  - "Claude Code 権限"
---

最初は、Cursorをエディタとして使い、Claude Codeには練習用フォルダの変更とテストを1つだけ頼みます。普段のエディタでも同じ手順で試せます。外部API、専用GPU、テスト用の課金は必要ありません。

## 1. インストールとログイン

[Claude Codeの公式クイックスタート](https://code.claude.com/docs/en/quickstart)で、自分のOSに合う手順を確認します。インストール後に `claude --version` で起動を確認し、`claude` から利用するアカウントでログインします。すでに [Claude Codeを含むClaudeプラン](https://claude.com/pricing)を使っているなら、別にAPIへ入金する必要はありません。APIキー方式は選択肢の一つで、料金や上限は別に確認します。キーをコード、シェルの設定ファイル、チャットへ貼り付けないでください。

Cursorのインストールは[公式ダウンロード](https://prod.cursor.com/en-US/download)から。本例でCursorのAI機能は使わないので、併用のために有料契約を追加する必要はありません。

## 2. 練習用フォルダで、変更を一つ頼む

仕事のリポジトリではなく、秘密情報のない空のフォルダを用意し、Cursorで開きます。そのフォルダでClaude Codeを起動し、例えば次のように頼みます。この練習でテストを実行する場合は、組み込みのテストランナーが使える現行のNode.jsを用意します。

> 気温が15度以下なら「コート」、25度以上なら「半袖」、それ以外は「長袖」と返す小さな関数を作ってください。境界値15・16・24・25のテストをNode.jsの `node:test` で作り、このフォルダだけを変更してください。外部API、ネットワークアクセス、依存パッケージの追加は不要です。変更前に対象ファイルを示してください。

## 3. 承認とテスト結果を自分で確認する

最初は通常の権限モードを使い、編集やコマンドの確認が出たら、何をどこで実行するかを見て承認します。全ツールを一括許可する必要はありません。理由が分からない操作やフォルダ外の変更は許可せず、説明を求めてください。対象を絞る設定は[公式の権限ガイド](https://code.claude.com/docs/en/permissions)にまとまっています。

テストは `node --test` で実行できます。終わったら、Cursorで変更ファイルを見て、気温の境界4件が意図どおりか、余計なファイルや依存が増えていないか確認します。2つのツールが同じファイルを同時に編集しないようにすると、どちらの変更か追いやすくなります。

## よくある質問

### CursorとClaude Codeは両方必要ですか？

いいえ。Cursorはエディタとして使うだけでも構いません。Claude Codeで編集とテストまで行えるので、普段使っている別のエディタでも同じ手順を試せます。

### 会社のコードやAPIキーを入力してよいですか？

所属先が許可したツール・契約・用途か確かめてください。初回は公開して差し支えない練習用フォルダを使い、APIキーや顧客データを貼り付けないでください。

### Claude Codeに別途APIへの入金が必要ですか？

Claude Codeを含むClaudeプランでログインする場合、別途APIに入金する必要はありません。APIキーで接続する方法を選ぶ場合は、別の利用枠や課金条件を確認してください。

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "CursorとClaude Codeは両方必要ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "いいえ。Cursorはエディタとして使うだけでも構いません。Claude Codeで編集とテストまで行えるので、普段使っている別のエディタでも同じ手順を試せます。"
      }
    },
    {
      "@type": "Question",
      "name": "会社のコードやAPIキーを入力してよいですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "所属先が許可したツール・契約・用途か確かめてください。初回は公開して差し支えない練習用フォルダを使い、APIキーや顧客データを貼り付けないでください。"
      }
    },
    {
      "@type": "Question",
      "name": "Claude Codeに別途APIへの入金が必要ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Claude Codeを含むClaudeプランでログインする場合、別途APIに入金する必要はありません。APIキーで接続する方法を選ぶ場合は、別の利用枠や課金条件を確認してください。"
      }
    }
  ]
}
</script>

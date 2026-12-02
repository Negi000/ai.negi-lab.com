---
title: "Friday Workの使い方：CodexとClaude Codeを1つの画面で管理する"
date: 2026-12-02T00:00:00+09:00
slug: "friday-ai-agent-orchestration-review"
description: "Friday Workの公式インストール手順と、既存のサインインで1エージェントから安全に試す方法。複数エージェントの分担、料金、対応環境も整理します。"
cover:
  image: "/images/posts/2026-12-02-friday-ai-agent-orchestration-review.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Tools"
tags:
  - "Friday AI"
  - "Claude Code"
  - "自律型エージェント"
  - "マルチエージェント"
---

Friday Workは、CodexやClaude Codeなどを同じ画面で動かし、タスクの分担と変更のレビューをまとめるオープンソースの開発ツールです。最初から複数を並列に回す必要はありません。まず1つで試し、実装とレビューのように役割を分けられるときだけ2つ目を足すのがおすすめです。

この記事は2026年12月2日時点の公開資料に基づく導入ガイドです。インストール実機検証や性能比較は行っていません。

## インストールと最初のセッション

まず、使うコーディングツールを1つインストールし、普段の方法でサインインします。すでに使っているツールなら、そのサインインを使えます。次に、[Friday公式のインストールページ](https://www.tryfridaywork.com/install)からOSに合うデスクトップ版を選びます。公開されているLinuxデスクトップ版はx86-64向けです。Raspberry PiなどARM64 Linuxで、ソース経由の起動が可能かはこの記事では未検証です。

ターミナルから試す場合はNode.js 22以上とGitを用意し、[公式のセットアップ手順](https://www.tryfridaywork.com/docs/getting-started)に従います。以下は公式GitHubリポジトリのコードを取得して実行するコマンドです。実行前に配布元を確認してください。

```bash
npx github:splashxmoon/friday-code
```

既定では手元のブラウザの `http://127.0.0.1:4321` で開きます。Fridayで検出されたツールから1つを選び、作業したいGitリポジトリでセッションを開始します。基本の導入にDockerは必須ではありません。

## 1つで試してから、分担を増やす

たとえば「日付変換関数の境界値テストだけ追加。実装は変更しない」と指示すれば、変更範囲を判断しやすくなります。まず1つのエージェントで、差分とテスト結果が確認できるところまで試します。

2つ目を足すなら、同じ作業ファイルを同時に編集させず、一方を実装、一方を読み取りレビューにします。独立した変更を並列に進めるときは、Git worktreeで作業先を分けます。worktreeは同じリポジトリに対する別の作業フォルダです。差分を読んで必要な変更だけを取り込みます。未コミットの変更がある作業場所では、復旧のために一括で変更を捨てる操作は避けます。

公式資料には、タスクボードと、使用上限に達した際に別のエージェントへ引き継ぐ機能が載っています。並列にすれば必ず速くなるわけではなく、変更が重なるとレビューや統合の手間が増えます。まず小さな1件で、待ち時間と差分確認の手間が減るかを見てください。[Fridayの公式リポジトリ](https://github.com/splashxmoon/friday-code)

## 費用と利用上限

Friday本体はMITライセンスです。使うエージェントのプランや利用上限は別で、並列化しても制限がなくなるわけではありません。別途API経由のモデルを設定する場合は、そのサービスのAPIキー、料金、上限を確認してください。通常の初回セットアップでOpenAIとAnthropicの両方のキーを登録したり、上位プランに変更したりする必要はありません。

## よくある質問

### Q1: FridayとCodex・Claude Codeの違いは？

CodexやClaude Codeがコードを編集・検証する担当で、Fridayはそれらのセッションやタスク、作業差分をまとめて扱うアプリです。Friday自体が別のAIモデルを提供するわけではありません。

### Q2: OpenAIとAnthropicのAPIキーは両方必要ですか？

通常の導入では不要です。最初は使いたいコーディングツール1つに、普段の方法でサインインします。別途APIモデルを接続する場合は、その接続先の資格情報と料金・利用上限を確認してください。

### Q3: 作業中のコードへの影響を減らすには？

未コミットの変更を確認し、試用はサンプルや別のGit worktreeで行います。作業担当ごとに変更範囲を決め、差分とテスト結果を確認してから取り込みます。

## あわせて読みたい

- [Claude Code /ultrareview 使い方とレビュー：並列エージェント群がコードレビューを自動化する実力を検証](/posts/2026-04-23-claude-code-ultrareview-parallel-agent-review/)
- [Bench for Claude Code 使い方とレビュー](/posts/2026-03-22-bench-for-claude-code-review-traceability/)
- [Link AI 使い方と実務レビュー：自律型エージェントで業務スタックを再構築できるか](/posts/2026-03-19-link-ai-agentic-workflow-review-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "FridayとCodex・Claude Codeの違いは？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "CodexやClaude Codeがコードを編集・検証する担当で、Fridayはそれらのセッションやタスク、作業差分をまとめて扱うアプリです。Friday自体が別のAIモデルを提供するわけではありません。"
      }
    },
    {
      "@type": "Question",
      "name": "OpenAIとAnthropicのAPIキーは両方必要ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "通常の導入では不要です。最初は使いたいコーディングツール1つに、普段の方法でサインインします。別途APIモデルを接続する場合は、その接続先の資格情報と料金・利用上限を確認してください。"
      }
    },
    {
      "@type": "Question",
      "name": "作業中のコードへの影響を減らすには？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "未コミットの変更を確認し、試用はサンプルや別のGit worktreeで行います。作業担当ごとに変更範囲を決め、差分とテスト結果を確認してから取り込みます。"
      }
    }
  ]
}
</script>

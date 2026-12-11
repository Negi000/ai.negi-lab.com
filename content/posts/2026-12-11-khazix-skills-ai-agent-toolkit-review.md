---
title: "Khazix Skillsの使い方：CodexやClaude Codeで使える7つのスキル"
date: 2026-12-11T00:00:00+09:00
slug: "khazix-skills-ai-agent-toolkit-review"
description: "Khazix Skillsは7つのAgent Skills集。40以上は対応ツールの数です。導入手順とagent-cast、storage-analyzerの使い分けを解説します。"
cover:
  image: "/images/posts/2026-12-11-khazix-skills-ai-agent-toolkit-review.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Tools"
tags:
  - "khazix-skills"
  - "Agent Skills"
  - "Codex"
  - "Claude Code"
---

Khazix Skillsは、CodexやClaude Codeなどに作業手順や補助スクリプトを追加するスキル集です。[公式README](https://github.com/KKKKhazix/khazix-skills#readme)にある「40以上」は対応するエージェントツールの数で、同梱されるスキルは7つです。この記事は公開資料に基づいており、各環境での動作を独自に測定したものではありません。

## どれから使う？

- **agent-cast**：既に端末に導入し、ログインを済ませた別のAIアシスタントに設計案やレビューを頼めます。Web版だけでは代用できません。
- **storage-analyzer**：ディスクの占有状況を調べ、削除候補と影響をレポートします。文書を埋め込み検索するツールではありません。最初は分析だけを頼み、削除は対象を確認してから行います。
- **leader / neat-freak**：前者は曖昧な依頼を目標と合格条件に整理し、後者は作業後にプロジェクト文書と実態を照合します。
- **aihot / hv-analysis / khazix-writer**：それぞれAIニュースの収集、対象の横断・時系列調査、指定の文体での執筆を支援します。

## 1つだけ導入して試す

1. [公式リポジトリ](https://github.com/KKKKhazix/khazix-skills)から使いたいスキルのフォルダを選び、`SKILL.md`と同梱スクリプトを確認します。
2. プロジェクト限定で試すなら、フォルダ丸ごとCodexの`.agents/skills/`、またはClaude Codeの`.claude/skills/`へ配置します。`SKILL.md`だけをコピーしないでください。
3. 例えば設計レビューなら「この変更の設計を独立レビューして。ファイルは編集せず、指摘と根拠だけ返して」と範囲を限定します。重要なファイルを扱う場合は、ホスト側の権限設定も確認してください。指示だけでOSレベルの隔離を保証するものではありません。

`agent-cast`の追加要件は公式READMEの該当節を参照してください。呼び出すサービスの契約や従量課金はスキル本体とは別です。磁気ディスクやSSDの使用状況を調べるだけなら、ベクトルDBや専用GPUを前提にする必要はありません。

## よくある質問

### ルートでpip installする必要はありますか？

共通のPythonパッケージとして導入する手順ではありません。必要なスキルフォルダをホストのskills用ディレクトリに置き、個別の要件は公式説明を確認してください。

### agent-castを使えば各AIも自動で入りますか？

入りません。呼び出したい各ツールのCLIを別途導入し、必要なログインを済ませます。

### storage-analyzerは文書検索に使えますか？

ディスク容量の分析と整理のためのスキルです。PDFの埋め込み検索やベクトルDBの構築を行うものではありません。

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "ルートでpip installする必要はありますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "共通のPythonパッケージとして導入する手順ではありません。必要なスキルフォルダをホストのskills用ディレクトリに置き、個別の要件は公式説明を確認してください。"
      }
    },
    {
      "@type": "Question",
      "name": "agent-castを使えば各AIも自動で入りますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "入りません。呼び出したい各ツールのCLIを別途導入し、必要なログインを済ませます。"
      }
    },
    {
      "@type": "Question",
      "name": "storage-analyzerは文書検索に使えますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "ディスク容量の分析と整理のためのスキルです。PDFの埋め込み検索やベクトルDBの構築を行うものではありません。"
      }
    }
  ]
}
</script>

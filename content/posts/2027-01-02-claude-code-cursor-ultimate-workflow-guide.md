---
title: "Claude CodeとCursorを併用した爆速AI開発環境の構築方法"
date: 2027-01-02T00:00:00+09:00
slug: "claude-code-cursor-ultimate-workflow-guide"
cover:
  image: "/images/posts/2027-01-02-claude-code-cursor-ultimate-workflow-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Claude Code 使い方"
  - "Cursor 連携"
  - "AIエージェント コーディング"
  - "Anthropic CLI 導入"
---
**所要時間:** 約30分 | **難易度:** ★★★☆☆

## この記事で作るもの

- Cursorで全体を俯瞰しつつ、Claude Codeに「ターミナル操作」と「コード生成」を丸投げする統合開発ワークフロー
- 具体的には、FastAPIを使用したAPIサーバーと、その動作を保証するテストコード一式をAI主導で完結させます
- 前提知識：ターミナルの基本操作ができ、Pythonの環境構築（venvなど）が理解できていること
- 必要なもの：Claude APIキー（Tier 2以上推奨）、Cursor Proプラン、Node.js (v18.19.0以上)

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">Dell U2723QE</strong>
<p style="color:#555;margin:8px 0;font-size:14px">AIの提案とコードを同時に並べてレビューするには、高精細な4K環境が不可欠</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FDell%2520U2723QE%252027%25E3%2582%25A4%25E3%2583%25B3%25E3%2583%2581%25204K%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FDell%2520U2723QE%252027%25E3%2582%25A4%25E3%2583%25B3%25E3%2583%2581%25204K%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=Dell%20U2723QE%2027%E3%82%A4%E3%83%B3%E3%83%81%204K&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## 先に確認するスペック・料金

AIコーディングを実務に投入するなら、API料金とPCスペックのバランスが重要です。
まず、Claude CodeはAnthropicの公式CLIツールであり、API利用料がダイレクトにかかります。
モデルはClaude 3.5 Sonnetを叩くため、大規模なプロジェクトで数時間使い倒すと、$10〜$20程度は一瞬で溶けます。
APIの「Tier」にも注意が必要で、Tier 1だとレートリミット（回数制限）にすぐ引っかかり、開発のリズムが崩れてストレスが溜まります。
本気で使うなら、$50以上のプリペイド入金を済ませてTier 2以上にしておくのが、プロとしての最低条件です。
ハードウェアについては、VS CodeのフォークであるCursorが動けば問題ありませんが、AIの提案を瞬時に判断するために、4Kモニター1枚よりも「縦置きを含む2枚以上のモニター環境」を推奨します。
コードの全体像とターミナルの出力を同時に、かつ広範囲に眺めることが、AIの「嘘」を見抜く速度に直結するからです。

## なぜこの方法を選ぶのか

Cursor単体でも「Composer」機能を使えば複数ファイルの書き換えは可能です。
しかし、Cursorは「ターミナルの実行結果を見て、自分でデバッグをループさせる」という自律性が、Claude Codeに比べて一歩劣ります。
Claude Codeは、自身でテストを実行し、エラーが出ればその場で修正し、成功するまで試行錯誤を繰り返す「エージェント」としての能力に特化しています。
一方で、Claude CodeはCLIツールなので、大規模なコードの構造を視覚的に把握するのには向きません。
「エディタとしての視認性が高いCursor」を地図として使い、「実務作業を完遂させるClaude Code」を腕として使うのが、現時点で最も開発スピードが出る組み合わせです。
GitHub CopilotやClineも試しましたが、Anthropic公式が提供するClaude Codeの「コンテキスト理解の深さ」と「コマンド実行の正確性」は、実務レベルでは群を抜いています。

## Step 1: 環境を整える

まずはClaude Codeをシステムにインストールします。
npmを使用しますが、Node.jsのバージョンが古いと動作しないため、事前に `node -v` で確認してください。

```bash
# Claude Codeのインストール
npm install -g @anthropic-ai/claude-code

# インストールの確認
claude --version
```

次に、プロジェクト用のディレクトリを作成し、Cursorで開きます。
ここで重要なのは、Cursorの設定で「Git」と「Terminal」が適切に同期されていることです。

```bash
mkdir ai-fastapi-project
cd ai-fastapi-project
cursor .
```

⚠️ **落とし穴:**
Windows環境でWSL2を使わずにPowerShellで実行しようとすると、権限周りでClaude Codeがファイルを書き換えられないケースがあります。
私は当初Windowsネイティブで試しましたが、シンボリックリンクの作成などでエラーが多発しました。
エンジニアなら迷わずWSL2（Ubuntu等）か、Macの環境で実行することを強くおすすめします。

## Step 2: 基本の設定

Claude Codeを起動する前に、APIキーを環境変数にセットします。
都度入力を求められないよう、`.zshrc` や `.bashrc` に記述しておくのが実務上のセオリーです。

```bash
# APIキーの設定（各自のキーに置き換えてください）
export ANTHROPIC_API_KEY='sk-ant-api03-...'

# Claude Codeの初期化とログイン
claude
```

初回起動時に認証が求められるので、ブラウザ経由で許可を与えます。
ログイン後、Claude Codeのプロンプト（`claude >`）が表示されれば準備完了です。
ここで「なぜCursorの設定ではなく、CLIでAPIキーを入れるのか」という疑問を持つかもしれません。
理由は、Cursorの内部モデル（Proプラン）とは別に、Claude Codeはあなた自身のAPIアカウントのクォータ（割り当て）を使用して動くからです。

⚠️ **落とし穴:**
APIキーの「Usage Limit」を未設定のままにしないでください。
Claude Codeはコンテキスト（過去のやり取り）を大量に送るため、気づかないうちに数千円分消費することがあります。
必ずAnthropicのダッシュボードで「1日の上限」を設定してから作業を開始しましょう。

## Step 3: 動かしてみる

それでは、実際にClaude Codeに命じて、APIサーバーの土台を作らせます。
Cursorのターミナル（Ctrl + `）でClaude Codeを起動した状態で、以下の指示を投げてください。

```text
claude > FastAPIを使って、ユーザー管理（CRUD）ができるAPIの基本構造を作って。
DBはSQLiteを使い、uvicornで起動できるようにして。
作成が終わったら、実際にサーバーを起動して動作確認までやって。
```

### 期待される出力

```
- main.py を作成しました
- models.py を作成しました
- schemas.py を作成しました
- database.py を作成しました
- uvicorn を実行して起動を確認しました。http://127.0.0.1:8000 で待機中です。
```

Claude Codeは、ファイルを生成するだけでなく「実際に `pip install fastapi uvicorn` を実行していいか？」と聞いてきます。
すべて `y` で許可してください。
これが、単なるチャットAIと「エージェント」であるClaude Codeの決定的な違いです。

## Step 4: 実用レベルにする

土台ができたら、ここからがCursorとClaude Codeの併用の真骨頂です。
Cursorの画面で生成された `main.py` を眺めながら、気になる箇所を特定します。
例えば、「バリデーションが甘いな」と感じたら、Cursorの画面でコードをハイライトし、Claude Code側に指示を出します。

```text
claude > Cursorで見ている main.py の25行目のバリデーションを強化して。
メールアドレスの形式チェックを追加し、テストコードを tests/test_main.py に書いて。
書いたら pytest を実行して、全テストが通るまで修正を繰り返して。
```

私は以前、手動でテストを書いてはAIに修正を依頼していましたが、この「テスト実行まで丸投げ」のスタイルに変えてから、実装速度が3倍に跳ね上がりました。
エンジニアが行うのは、AIが書いたテストケースが「仕様を満たしているか」のレビューだけです。

実務で使えるレベルにするための設定ファイル `.clauderc` をプロジェクトルートに作成しておくのも忘れないでください。
これにより、プロジェクト固有のルール（例：「インデントはスペース4つ」「非同期処理には必ず型ヒントを付ける」など）をClaudeに強制できます。

```json
{
  "commands": {
    "test": "pytest",
    "lint": "flake8 ."
  },
  "rules": [
    "Always use type hints.",
    "Follow PEP 8 style guide.",
    "Write docstrings in Google format."
  ]
}
```

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| Rate limit reached | APIのTierが低い、または短時間に大量の命令を投げた | Tier 2以上に上げるか、数分待つ。不要なファイルを無視リストに入れる |
| File not found | Claude Codeがプロジェクトのルートを誤認している | `claude` コマンドを必ずプロジェクトルートで叩く |
| Permission denied | 実行ファイルへの権限不足 | `chmod +x` を手動で行うか、Claudeにsudo権限を一時的に許可する |

## 次のステップ

このワークフローに慣れたら、次は「MCP（Model Context Protocol）」の導入に挑戦してください。
MCPを使えば、Claude CodeにGoogle検索の結果を読み込ませたり、Slackのメッセージを取得させたりすることが可能になります。
例えば、「最新のライブラリのドキュメントをネットで検索し、それを元にコードをアップデートして」という指示が可能になるのです。
私は、自前のローカルLLM（Llama 3など）をMCPサーバーとして立て、Claude Codeからローカルの知見を参照させる構成を研究しています。
RTX 4090などのGPU資産があるなら、API代を節約するために一部の処理をローカルに逃がすハイブリッド構成も面白いでしょう。
AIに「コードを書かせる」段階はもう終わり、「AIに開発プロセスを回させる」段階に移行しましょう。

## よくある質問

### Q1: CursorのComposer機能だけで十分ではないですか？

Composerも強力ですが、ターミナルの出力を監視して「エラーが出たから自発的にコードを直す」というループの精度はClaude Codeが勝ります。特に複雑なライブラリの依存関係エラーの解決にはClaude Codeが必須です。

### Q2: API代が高くなりそうで怖いのですが、節約術はありますか？

`.claudeignore` ファイルを作成し、`node_modules` や `venv`、巨大なログファイルをClaudeの読み込み対象から外してください。これだけで、トークン消費量を劇的に抑えることができます。

### Q3: 会社のコードを読み込ませても大丈夫ですか？

AnthropicのAPI利用規約では、API経由で送信されたデータはモデルの学習に使用されないと明記されています。ただし、機密情報の扱いは各社のセキュリティポリシーに従ってください。私は個人開発と割り切って、全権限を与えて運用しています。

---

## あわせて読みたい

- [Claude CodeとCursorを併用して開発効率を3倍にするAIコーディング環境構築ガイド](/posts/2026-12-27-claude-code-cursor-ai-coding-guide/)
- [Claude Code 使い方 Cursor 併用で開発効率を最大化する入門ガイド](/posts/2026-12-03-claude-code-cursor-ai-coding-tutorial/)
- [Claude CodeとCursorを併用したAIコーディング環境構築と実践ガイド](/posts/2026-08-28-claude-code-cursor-ai-coding-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "CursorのComposer機能だけで十分ではないですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Composerも強力ですが、ターミナルの出力を監視して「エラーが出たから自発的にコードを直す」というループの精度はClaude Codeが勝ります。特に複雑なライブラリの依存関係エラーの解決にはClaude Codeが必須です。"
      }
    },
    {
      "@type": "Question",
      "name": "API代が高くなりそうで怖いのですが、節約術はありますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": ".claudeignore ファイルを作成し、nodemodules や venv、巨大なログファイルをClaudeの読み込み対象から外してください。これだけで、トークン消費量を劇的に抑えることができます。"
      }
    },
    {
      "@type": "Question",
      "name": "会社のコードを読み込ませても大丈夫ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "AnthropicのAPI利用規約では、API経由で送信されたデータはモデルの学習に使用されないと明記されています。ただし、機密情報の扱いは各社のセキュリティポリシーに従ってください。私は個人開発と割り切って、全権限を与えて運用しています。 ---"
      }
    }
  ]
}
</script>

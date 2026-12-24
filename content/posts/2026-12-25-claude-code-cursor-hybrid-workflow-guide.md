---
title: "Claude CodeとCursorを併用して爆速でアプリ開発する方法"
date: 2026-12-25T00:00:00+09:00
slug: "claude-code-cursor-hybrid-workflow-guide"
cover:
  image: "/images/posts/2026-12-25-claude-code-cursor-hybrid-workflow-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Claude Code 使い方"
  - "Cursor 併用"
  - "AIコーディング"
  - "FastAPI 入門"
---
**所要時間:** 約40分 | **難易度:** ★★★☆☆

## この記事で作るもの

Claude Codeでプロジェクトの骨格とインフラを自動生成し、Cursorでロジックの微調整を行う「AIエージェント・ハイブリッド開発」で、GitHubスター数を監視してSlackに通知するFastAPIアプリを作ります。

- Python (FastAPI) を使ったバックエンドAPIの構築
- Claude Codeによるターミナル完結の環境構築とパッケージ管理
- CursorのComposer（Ctrl+I）を用いた直感的なUI調整とリファクタリング
- 前提知識: 基本的なターミナル操作ができること、Pythonの基礎（pipなど）を理解していること
- 必要なもの: Anthropic API Key、Cursor Proアカウント、GitHubアカウント

## 先に確認するスペック・料金

この開発スタイルを導入する前に、月額コストとPCスペックを整理しておきます。
まず料金ですが、Cursor Proの$20/月は「必須の投資」です。
無料枠では肝心のClaude 3.5 Sonnetを回数制限なく使えず、思考の連続性が途切れるためです。
加えて、Claude CodeはAnthropicのAPI（従量課金）を直接叩くため、月間で$10〜30程度のプリペイドチャージを推奨します。

ハードウェアについては、VS CodeベースのCursorを動かしつつ、ターミナルでエージェントを走らせるため、メモリは最低でも32GB、できれば64GB欲しいところです。
私はRTX 4090を2枚挿した自作機とMacBook Pro（M3 Max / 128GB）を使い分けていますが、この構成でメモリ不足を感じることはありません。
もし8GBや16GBのMacを使っているなら、ブラウザのタブを極限まで閉じるか、買い替えを検討するタイミングかもしれません。

## なぜこの方法を選ぶのか

Cursorだけでもアプリは作れますし、Claude Codeだけでもコードは書けます。
しかし、現時点では「プロジェクト全体を俯瞰して一気に土台を作る」能力はClaude Codeが、 「細かなコードの可読性や特定箇所のデバッグ」はCursorが勝っています。

Claude Codeはターミナル内でシェルコマンドを直接実行できるため、ライブラリのインストールやディレクトリ作成、テスト実行を「許可（Allow）」ボタン一つで任せられるのが強みです。
一方で、UIを伴う修正や、コードの一部を人間の目で追いながら直す作業は、やはりIDEであるCursorの方が圧倒的にスムーズです。
この「司令塔としてのClaude Code」と「職人としてのCursor」を使い分けるのが、現時点で最も開発効率が高いアプローチだと言えます。

## Step 1: 環境を整える

まずはClaude Codeのインストールから始めます。Node.jsが必要です。

```bash
# Node.js 18以上が必要です
npm install -g @anthropic-ai/claude-code

# インストール確認
claude --version
```

次に、Cursorを起動し、ターミナルを開きます。
ここで重要なのは、`claude`コマンドをプロジェクトのルートディレクトリで実行することです。

⚠️ **落とし穴:**
AnthropicのAPIキーに「クレジット」が入っていないと動きません。
普段ブラウザ版のClaudeを使っている月額$20のプランとは別に、APIコンソール（console.anthropic.com）で最低$5以上のチャージを済ませておいてください。
これが原因で「Quota exceeded」と出て詰まる初心者が非常に多いです。

## Step 2: 基本の設定

Claude Codeを初回起動すると認証が始まります。

```bash
claude
```

指示に従ってブラウザで認証し、プロジェクトのコンテキストを読み込ませます。
ここで「なぜ設定ファイルを直接いじらないのか」というと、Claude Code自身に環境を把握させるためです。
次に、プロジェクトの基本構造を定義させます。

```bash
# Claude Codeのプロンプトに入力
FastAPIを使って、GitHubのスター数を監視するプロジェクトを作成してください。
poetryを使ってパッケージ管理を行い、main.pyとGitHub連携用のモジュールを分けてください。
```

この指示により、Claude Codeは自動的に `mkdir` し、 `poetry init` を実行し、必要なライブラリ（fastapi, uvicorn, requests等）をインストールします。
自分ですることは、提案されたコマンドに対して `y` を押すだけです。

## Step 3: 動かしてみる

プロジェクトの骨格ができたら、実際に動作するか確認します。
Claude Codeに「サーバーを起動して動作確認して」と頼むと、彼はバックグラウンドでプロセスを立ち上げ、自らテストリクエストを送ります。

```bash
# Claude Codeへの指示
サーバーを起動して、GitHubの特定リポジトリ（例: fastapi/fastapi）のスター数を取得するAPIエンドポイントが正常に動くか確認して。
```

### 期待される出力

```text
> Running: poetry run uvicorn main:app --reload
> Testing: curl http://localhost:8000/stars/fastapi/fastapi
{
  "repository": "fastapi/fastapi",
  "stars": 75231,
  "status": "success"
}
```

ここでエラーが出た場合、Claude Codeはスタックトレースを読み取り、勝手に修正案を出してきます。
私たちはそれを見て「Fix it」を選ぶだけです。
「自分でググって原因を探す」という行為が、この時点で過去のものになります。

## Step 4: 実用レベルにする

ここからがCursorの出番です。
Claude Codeはロジック作成は得意ですが、人間が見やすいコード構成や、細かいバリデーションの記述には、IDEの視覚的なインターフェースが向いています。

Cursorで `main.py` を開き、 `Ctrl + I`（Composer）を叩いて以下の指示を出します。

```python
# Cursor Composerへの指示
GitHub APIのレートリミットを考慮して、キャッシュ機能（lru_cache）を追加して。
また、レスポンスがエラーだった場合に詳細なログを出すミドルウェアを実装して。
```

なぜここでCursorを使うのか。
それは、Claude Codeが「ファイル全体を書き換える」傾向があるのに対し、Cursorは「既存のコードとの差分（Diff）」を美しく見せてくれるからです。
特にキャッシュ機能のような「一部への挿入」は、CursorのDiff画面で確認しながら適用するのが最も安全です。

さらに、Slack通知機能を実装します。

```python
import os
import requests
from fastapi import FastAPI, HTTPException
from functools import lru_cache

app = FastAPI()

# 環境変数からSlackのWebhook URLを取得（セキュリティのため直書き禁止）
SLACK_WEBHOOK_URL = os.environ.get("SLACK_WEBHOOK_URL")

@lru_cache(maxsize=128)
def get_github_stars(repo_path: str):
    url = f"https://api.github.com/repos/{repo_path}"
    response = requests.get(url)
    if response.status_code != 200:
        raise HTTPException(status_code=404, detail="Repo not found")
    return response.json()["stargazers_count"]

@app.post("/notify/{repo_owner}/{repo_name}")
def notify_stars(repo_owner: str, repo_name: str):
    repo_path = f"{repo_owner}/{repo_name}"
    stars = get_github_stars(repo_path)

    payload = {"text": f"リポジトリ {repo_path} の現在のスター数は {stars} です！"}
    requests.post(SLACK_WEBHOOK_URL, json=payload)

    return {"message": "Notification sent", "stars": stars}
```

このコードを書く際、Cursorは `os.environ.get` を使うよう推奨してきます。
初心者がやりがちな「APIキーのハードコード」を、AIが先回りして防いでくれるわけです。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| Claude Codeが止まる | APIの残高不足 | Anthropic Consoleでチャージする |
| ファイルが競合する | 両方のツールで同時に編集した | Cursor側で一度保存(Cmd+S)してからClaude Codeを走らせる |
| コマンドが見つからない | PATHが通っていない | `npm install -g` のパスを再確認するか、プロジェクトローカルで実行 |

## 次のステップ

この「Claude Code × Cursor」のフローに慣れたら、次は **MCP（Model Context Protocol）** の導入に挑戦してください。
Claude CodeはMCPサーバーを介して、Google SearchやGitHub、あるいはローカルのデータベースと直接対話できるようになります。

例えば、最新のライブラリ仕様をGoogleで検索させながら、その結果を反映したコードをClaude Codeに書かせ、仕上がりをCursorで磨く。
この連携ができるようになると、もはや「ドキュメントを読む時間」すら削減できます。
まずは、今日作ったFastAPIアプリに、SQLiteを使った「履歴保存機能」をClaude Codeに指示して追加させることから始めてみてください。

## よくある質問

### Q1: Cursorだけで完結させてはいけないのですか？

結論から言うと、完結させることは可能です。
ただし、Cursorは「シェルでのコマンド実行」を伴う一連の自動化（ライブラリを入れて、テストを書き、エラーなら修正して再実行）というループが弱いです。
Claude Codeを「ターミナル側の自律エージェント」として使うことで、このループが劇的に加速します。

### Q2: API代金が高くなりそうで不安です

Claude Codeは、プロジェクトのファイル数が多いとそれだけでコンテキストを消費します。
`.claudeignore` ファイルを作成して、 `node_modules` や `venv`、ビルド成果物を無視するように設定してください。
これだけで消費トークンを30%以上削減できる場合があります。

### Q3: 日本語での指示は通じますか？

全く問題ありません。
Claude 3.5 Sonnetは日本語の理解力が極めて高く、曖昧な指示からも意図を汲み取ってくれます。
むしろ、ヘタな英語で指示するよりも、詳細な日本語で「なぜこの機能が必要か」の背景を伝えた方が、精度の高いコードが返ってきます。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">MacBook Pro M3/M4 Max</strong>
<p style="color:#555;margin:8px 0;font-size:14px">複数のAIエージェントをIDEと同時に走らせるには、32GB以上のメモリが必須のため</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%252064GB%2520Apple%2520Silicon%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%252064GB%2520Apple%2520Silicon%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=MacBook%20Pro%2064GB%20Apple%20Silicon&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

---

## あわせて読みたい

- [Claude CodeとCursorを併用する最強のAIコーディング環境構築ガイド](/posts/2026-10-19-claude-code-cursor-ai-coding-guide/)
- [Claude CodeとCursorの使い分け：FastAPIで小さな天気APIを作る](/posts/2026-11-11-claude-code-cursor-ai-coding-setup-guide/)
- [Claude CodeとCursorの旧稿（重複下書き）](/posts/2026-11-09-claude-code-cursor-ai-coding-setup-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Cursorだけで完結させてはいけないのですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "結論から言うと、完結させることは可能です。 ただし、Cursorは「シェルでのコマンド実行」を伴う一連の自動化（ライブラリを入れて、テストを書き、エラーなら修正して再実行）というループが弱いです。 Claude Codeを「ターミナル側の自律エージェント」として使うことで、このループが劇的に加速します。"
      }
    },
    {
      "@type": "Question",
      "name": "API代金が高くなりそうで不安です",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Claude Codeは、プロジェクトのファイル数が多いとそれだけでコンテキストを消費します。 .claudeignore ファイルを作成して、 nodemodules や venv、ビルド成果物を無視するように設定してください。 これだけで消費トークンを30%以上削減できる場合があります。"
      }
    },
    {
      "@type": "Question",
      "name": "日本語での指示は通じますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "全く問題ありません。 Claude 3.5 Sonnetは日本語の理解力が極めて高く、曖昧な指示からも意図を汲み取ってくれます。 むしろ、ヘタな英語で指示するよりも、詳細な日本語で「なぜこの機能が必要か」の背景を伝えた方が、精度の高いコードが返ってきます。 {{< rawhtml >}} <div style=\"border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa\"> <p style=\"margin:0 0 4px;font-size:13px;color:#888\">📦 この記事に関連する商品（楽天メインで価格確認）</p> <strong style=\"font-size:16px\">MacBook Pro M3/M4 Max</strong> <p style=\"color:#555;margin:8px 0;font-size:14px\">複数のAIエージェントをIDEと同時に走らせるには、32GB以上のメモリが必須のため</p> <div style=\"display:flex;gap:8px;flex-wrap:wrap\"> <a href=\"https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%252064GB%2520Apple%2520Silicon%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%252064GB%2520Apple%2520Silicon%2F\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold\">楽天で価格を見る</a> <a href=\"https://www.amazon.co.jp/s?k=MacBook%20Pro%2064GB%20Apple%20Silicon&tag=negi3939-22\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold\">Amazonでも確認</a> </div> <p style=\"margin:8px 0 0;font-size:11px;color:#aaa\">※アフィリエイトリンクを含みます</p> </div> {{< /rawhtml >}} ---"
      }
    }
  ]
}
</script>

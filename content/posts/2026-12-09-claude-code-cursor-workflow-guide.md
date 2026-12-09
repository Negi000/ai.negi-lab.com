---
title: "Claude CodeとCursorを併用して爆速で開発するAIコーディング環境構築ガイド"
date: 2026-12-09T00:00:00+09:00
slug: "claude-code-cursor-workflow-guide"
cover:
  image: "/images/posts/2026-12-09-claude-code-cursor-workflow-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Claude Code 使い方"
  - "Cursor 連携"
  - "AIコーディング"
  - "Anthropic API 設定"
---
**所要時間:** 約40分 | **難易度:** ★★★☆☆

## この記事で作るもの

GitHubの特定リポジトリから最新のスター数とコミット履歴を取得し、Claude 3.5 Sonnetを使って「技術的な変更点」を要約して通知するPythonスクリプトを作成します。
この記事を読み終える頃には、Cursorでコードの全体像を把握し、Claude Codeに面倒な修正とテスト、さらには外部リサーチを丸投げする「AI二刀流」のフローが身についているはずです。

前提知識：
- 基本的なPythonの文法（importや関数の定義）がわかること
- ターミナル（Command PromptやTerminal.app）でコマンドが打てること
- GitHubのアカウントを持っていること

必要なもの：
- Anthropic APIキー（Claude Code用。月額課金ではなく従量課金）
- Cursor（Proプラン推奨。Claude 3.5 Sonnetが使い放題のため）
- Node.js v18以上（Claude Codeの動作に必須）

## 先に確認するスペック・料金

AIコーディングを本気でやるなら、ケチってはいけないのがAPI料金とエディタのサブスクリプションです。
Cursorは月額$20（約3,000円）で、主要なLLMが使い放題になります。
一方でClaude Codeは「AnthropicのAPI」を直接叩くため、従量課金制です。

目安として、1時間の集中した開発で$1〜$3程度消費します。
「高い」と感じるかもしれませんが、5年SIerで泥臭いデバッグをしてきた私から言わせれば、時給3,000円以上のエンジニアが30分悩むより、数十円払ってAIに解決させる方が圧倒的に安上がりです。
PCスペックはMacBook Air（M2/16GBメモリ以上）あれば十分ですが、VS CodeベースのCursorと、メモリを食うClaude Codeを同時に動かすため、メモリは最低でも16GB、できれば32GB積んでいるマシンが理想です。

## なぜこの方法を選ぶのか

巷では「CursorがあればClaude Codeはいらない」「Claude CodeがあればCursorは不要」という議論がありますが、私は両方の併用がベストだと結論づけました。

Cursorは「エディタ」として優秀です。
コードのシンタックスハイライト、複数ファイルの参照、補完の精度は、IDEとしての安定感があります。
しかし、Cursorのターミナル機能や「Composer」機能は、時にファイルの読み落としがあったり、シェルコマンドの実行結果を正確に反映するのに時間がかかる場面があります。

そこでClaude Codeの出番です。
Claude Codeは「エージェント」です。
ターミナルに常駐し、シェルの実行権限を持ち、必要であればインターネットを検索して最新のライブラリ仕様を調べてきます。
「Cursorで全体図を描き、Claude Codeで泥臭い実装とデバッグを完結させる」。
これが現時点で、最も手戻りが少なく、開発スピードを最大化できる構成です。

## Step 1: 環境を整える

まずはClaude Codeをインストールします。Node.jsがインストールされている環境で、以下のコマンドを実行してください。

```bash
# Claude Codeのインストール
npm install -g @anthropic-ai/claude-code

# インストールの確認（バージョンが表示されればOK）
claude --version
```

次に、AnthropicのダッシュボードからAPIキーを取得し、環境変数にセットします。

```bash
# 認証を開始します
claude auth
```

ブラウザが開くので、ログインして連携を承認してください。
なぜここで`npm`を使うのかというと、Claude Codeは現在CLIツールとして提供されており、システムのどこからでも呼び出せる必要があるからです。

⚠️ **落とし穴:**
Node.jsのバージョンが古いとインストールに失敗します。`node -v`で18以上であることを確認してください。
もし権限エラー（EACCES）が出る場合は、`sudo`をつけるのではなく、`nvm`（Node Version Manager）等を使ってユーザーディレクトリ内にNodeを管理するのがクリーンな開発環境を保つコツです。

## Step 2: 基本の設定

今回作成するスクリプト用のディレクトリを作成し、Cursorで開きます。

```bash
mkdir ai-github-notifier
cd ai-github-notifier
cursor .
```

次に、GitHub APIを叩くためのパーソナルアクセストークンを取得してください（GitHubのSettings > Developer settings > Personal access tokensから）。
取得したら、プロジェクトルートに`.env`ファイルを作成します。

```text
GITHUB_TOKEN=your_token_here
```

次に、Python環境を構築します。私は依存関係でハマるのを防ぐため、常に`venv`を作ります。

```bash
python -m venv .venv
source .venv/bin/activate  # Windowsなら .venv\Scripts\activate
pip install requests python-dotenv
```

ここで重要なのは、`.gitignore`に必ず`.env`と`.venv`を入れることです。
Claude Codeはプロジェクト内のファイルをスキャンするため、これらを無視設定にしておかないと、APIキーを誤って読み取ったり、巨大な仮想環境の中身を分析しようとして無駄なトークンを消費してしまいます。

## Step 3: 動かしてみる

いよいよAIの連携を開始します。Cursorのターミナル（Ctrl + `）で、`claude`と打ち込んでください。

```bash
claude
```

Claude Codeが起動したら、次のように指示を出します。
「GitHub APIを使って、指定したリポジトリのスター数と直近3件のコミットメッセージを取得するPythonスクリプト`monitor.py`を作って。設定は`.env`から読み込むようにして。」

### 期待される出力

Claude Codeがファイルを自動生成し、以下のようなコードが出来上がるはずです。

```python
import os
import requests
from dotenv import load_dotenv

# .envファイルを読み込む
load_dotenv()

def get_github_stats(repo_owner, repo_name):
    token = os.getenv("GITHUB_TOKEN")
    headers = {"Authorization": f"token {token}"}

    # スター数の取得
    repo_url = f"https://api.github.com/repos/{repo_owner}/{repo_name}"
    repo_response = requests.get(repo_url, headers=headers)
    repo_data = repo_response.json()

    # コミット履歴の取得
    commits_url = f"https://api.github.com/repos/{repo_owner}/{repo_name}/commits?per_page=3"
    commits_response = requests.get(commits_url, headers=headers)
    commits_data = commits_response.json()

    return {
        "stars": repo_data.get("stargazers_count"),
        "commits": [c['commit']['message'] for c in commits_data]
    }

if __name__ == "__main__":
    # テストとして、自分の好きなリポジトリを指定
    # なぜここをハードコードしないかというと、後で引数で変えやすくするためです
    owner = "anthropic-ai"
    repo = "claude-code"
    stats = get_github_stats(owner, repo)
    print(f"Repository: {owner}/{repo}")
    print(f"Stars: {stats['stars']}")
    print("Recent Commits:")
    for msg in stats['commits']:
        print(f"- {msg}")
```

コードが生成されたら、Claude Codeにそのまま実行させます。
「このスクリプトを実行して結果を確認して」と伝えてください。
Claude Codeは自分で`python monitor.py`を実行し、エラーが出ればその場で修正します。

## Step 4: 実用レベルにする

ここからが「二刀流」の真骨頂です。
スクリプトに「取得したコミットメッセージがどんな意味を持つか、AIで要約する機能」を追加します。
しかし、ここで最新の`anthropic`ライブラリの使い方を忘れてしまったとしましょう。

Cursorで`monitor.py`を開きつつ、Claude Codeにこう命じます。
「`anthropic`ライブラリを使って、コミットメッセージを要約する関数を追加したい。最新のライブラリ仕様をWebで検索して、非推奨の書き方を避けて実装して。修正が終わったら実際に動かして、コミット内容が技術的にどう進化したかを出力して。」

Claude Codeは、自身のブラウジング機能（MCPツール等）を使い、最新のドキュメントをチェックしに行きます。
人間がブラウザで「Python Anthropic API 使い方」と調べる時間をショートカットできるわけです。

```python
# 追加される実用的なコードのイメージ
from anthropic import Anthropic

def summarize_commits(commit_messages):
    client = Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))

    prompt = f"以下のGitHubコミットメッセージを要約し、技術的な変更点を1行で教えてください:\n\n" + "\n".join(commit_messages)

    message = client.messages.create(
        model="claude-3-5-sonnet-20241022",
        max_tokens=300,
        messages=[{"role": "user", "content": prompt}]
    )
    return message.content[0].text

# mainブロックを更新
if __name__ == "__main__":
    # ...（前述の取得処理）...
    summary = summarize_commits(stats['commits'])
    print(f"\nAI Summary: {summary}")
```

このように、Cursorで全体のコードを見渡しつつ、Claude Codeに「リサーチ」と「テスト実行」を任せることで、私はライブラリのドキュメントを読む時間をほぼゼロにしました。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `ModuleNotFoundError` | 仮想環境外で実行されている | Claude Codeに `use venv` と伝えるか、絶対パスを指定させる |
| `Rate limit reached` | APIの無料枠を超えた | クレジットをリチャージする。Claude CodeはAPI経由なので別途チャージが必要 |
| ファイルが書き換わらない | CursorとClaude Codeの同期ズレ | Cursorでファイルを保存（Ctrl+S）するとClaude Code側にも反映されます |

## 次のステップ

ここまでで、基本的な「AI二刀流」の使い方はマスターできました。
次に挑戦すべきは、**MCP（Model Context Protocol）の活用**です。

Google Search MCPをClaude Codeに導入すれば、社内ドキュメントや最新のテックニュースと連携したコード生成が可能になります。
また、GitHub Actionsと連携させて、このスクリプトを毎日決まった時間に自動実行させるのも良い練習になるでしょう。
AIにコードを書かせるのではなく、AIと一緒にプロダクトを育てる感覚を持つことが、これからのエンジニアに求められる最も重要なスキルです。

## よくある質問

### Q1: CursorのComposer機能だけで十分ではないですか？

Composerも強力ですが、Claude Codeの方が「ターミナルの操作権限」が強く、より複雑なデバッグループ（テストを回してエラーを見て直すの繰り返し）を自律的にこなせます。
また、外部ツール（MCP）との連携の柔軟性においても、現状はClaude Codeに一日の長があります。

### Q2: API料金を抑えるコツはありますか？

Claude Codeに「今からこのタスクに集中して」と範囲を限定して伝えることです。
プロジェクト全体のファイルをすべて読み込ませると、毎回数千トークンを消費します。
`.claudecodeignore`を作成して、不要なデータファイルやバイナリをAIの視界から外すのが最も効果的です。

### Q3: Python以外の言語でも同じことができますか？

もちろんです。むしろ、TypeScriptやGoのようにコンパイルが必要な言語こそ、Claude Codeの「ビルドしてエラーを直す」というループが真価を発揮します。
言語を問わず、同じワークフローを適用してみてください。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">MacBook Pro M3/M4</strong>
<p style="color:#555;margin:8px 0;font-size:14px">CursorとClaude Codeを同時稼働させるには32GB以上のメモリが理想的</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%252032GB%2520Apple%2520Silicon%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%252032GB%2520Apple%2520Silicon%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=MacBook%20Pro%2032GB%20Apple%20Silicon&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

---

## あわせて読みたい

- [Claude CodeとCursorを併用！爆速AIコーディング環境構築ガイド](/posts/2026-07-11-claude-code-cursor-hybrid-workflow-guide/)
- [Claude CodeとCursorを併用する最強のAIコーディング環境構築ガイド](/posts/2026-07-13-claude-code-cursor-hybrid-workflow-guide/)
- [Claude CodeとCursorを使い分けReactアプリを高速開発する方法](/posts/2026-06-25-claude-code-cursor-hybrid-workflow-guide/)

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
        "text": "Composerも強力ですが、Claude Codeの方が「ターミナルの操作権限」が強く、より複雑なデバッグループ（テストを回してエラーを見て直すの繰り返し）を自律的にこなせます。 また、外部ツール（MCP）との連携の柔軟性においても、現状はClaude Codeに一日の長があります。"
      }
    },
    {
      "@type": "Question",
      "name": "API料金を抑えるコツはありますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Claude Codeに「今からこのタスクに集中して」と範囲を限定して伝えることです。 プロジェクト全体のファイルをすべて読み込ませると、毎回数千トークンを消費します。 .claudecodeignoreを作成して、不要なデータファイルやバイナリをAIの視界から外すのが最も効果的です。"
      }
    },
    {
      "@type": "Question",
      "name": "Python以外の言語でも同じことができますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "もちろんです。むしろ、TypeScriptやGoのようにコンパイルが必要な言語こそ、Claude Codeの「ビルドしてエラーを直す」というループが真価を発揮します。 言語を問わず、同じワークフローを適用してみてください。 {{< rawhtml >}} <div style=\"border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa\"> <p style=\"margin:0 0 4px;font-size:13px;color:#888\">📦 この記事に関連する商品（楽天メインで価格確認）</p> <strong style=\"font-size:16px\">MacBook Pro M3/M4</strong> <p style=\"color:#555;margin:8px 0;font-size:14px\">CursorとClaude Codeを同時稼働させるには32GB以上のメモリが理想的</p> <div style=\"display:flex;gap:8px;flex-wrap:wrap\"> <a href=\"https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%252032GB%2520Apple%2520Silicon%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%252032GB%2520Apple%2520Silicon%2F\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold\">楽天で価格を見る</a> <a href=\"https://www.amazon.co.jp/s?k=MacBook%20Pro%2032GB%20Apple%20Silicon&tag=negi3939-22\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold\">Amazonでも確認</a> </div> <p style=\"margin:8px 0 0;font-size:11px;color:#aaa\">※アフィリエイトリンクを含みます</p> </div> {{< /rawhtml >}} ---"
      }
    }
  ]
}
</script>

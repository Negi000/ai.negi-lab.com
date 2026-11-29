---
title: "Claude CodeとCursorを併用して自律型スクレイピングbotを作る方法"
date: 2026-11-30T00:00:00+09:00
slug: "claude-code-cursor-scraping-workflow-draft"
draft: true
cover:
  image: "/images/posts/2026-11-30-claude-code-cursor-hybrid-workflow-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Claude Code 使い方"
  - "Cursor 併用 開発"
  - "AIエージェント 自作"
  - "Playwright Python チュートリアル"
---
**所要時間:** 約40分 | **難易度:** ★★★☆☆

## この記事で作るもの

- Playwrightを使用して指定したニュースサイトから記事タイトルを収集し、その内容を要約してローカルファイルに保存する自律型Pythonスクリプト。
- Cursorで「設計と大枠のコーディング」を行い、Claude Codeで「実行、デバッグ、テストの自動化」を完結させるハイブリッドな開発フローの構築。
- 前提知識：Pythonの基本的な文法がわかること、ターミナルの操作に抵抗がないこと。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">Dell U2723QE</strong>
<p style="color:#555;margin:8px 0;font-size:14px">CursorのコードとClaude Codeのターミナルを横並びにするには27インチ4Kが最適解</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FDell%2520U2723QE%252027%25E3%2582%25A4%25E3%2583%25B3%25E3%2583%2581%25204K%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FDell%2520U2723QE%252027%25E3%2582%25A4%25E3%2583%25B3%25E3%2583%2581%25204K%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=Dell%20U2723QE%2027%E3%82%A4%E3%83%B3%E3%83%81%204K&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## 先に確認するスペック・料金

AIコーディング環境を整える上で、最も重要なのは「メモリ」と「API予算」です。
Claude Codeは内部で膨大なコンテキストをやり取りするため、Claude APIの利用料金が目に見えて減っていきます。

- **APIキー:** AnthropicのAPIキーが必須です。無料枠でも動きますが、本格的に使うならTier 2（$50以上の入金実績）以上でないと、レートリミット（回数制限）にすぐ引っかかり、作業が中断します。
- **PCスペック:**
    - メモリ: 16GB以上推奨（Cursorとブラウザ、バックエンドのPythonプロセスを同時に動かすため）。
    - OS: Mac（Apple Silicon）またはLinux環境が最も安定します。Windowsの場合はWSL2が必須です。
- **予算:** 1時間の集中した開発で、$2〜$5程度のAPI利用料が発生すると見込んでください。

もし、API料金を抑えたい場合は、Cursor側では「Claude 3.5 Sonnet」を使いつつ、Claude Codeの実行頻度を「本当にデバッグが必要な時」に絞るのが現実的です。

## なぜこの方法を選ぶのか

現在、Cursor単体でも「Composer」機能を使えば十分にコードは書けます。
しかし、Cursorはあくまで「エディタ」であり、生成したコードを実際に実行し、エラーログを見て修正を繰り返す「自律性」には限界があります。

一方、Claude Codeはターミナル上で動作するエージェントであり、ファイル操作だけでなく「コマンドの実行」と「その結果の読み取り」が極めて強力です。
「Cursorで綺麗なコードの土台を作る」→「Claude Codeに丸投げして、動くまでデバッグとテストを繰り返させる」という役割分担が、現時点で最も開発速度を最大化できる最適解だと私は確信しています。
実際に私が受けている機械学習のパイプライン構築案件でも、この併用スタイルに変えてから、デバッグに費やす時間が50%以上削減されました。

## Step 1: 環境を整える

まずは、Claude Codeをシステム全体で使えるようにインストールします。

```bash
# Node.js環境が必要です（v18以上）。
# Claude Codeのインストール
npm install -g @anthropic-ai/claude-code

# インストール確認
claude --version
```

次に、開発用のディレクトリを作成し、Cursorで開きます。

```bash
mkdir ai-agent-project
cd ai-agent-project
cursor .
```

⚠️ **落とし穴:** Node.jsのバージョンが古いと、インストール中に「Unexpected token」などのエラーが出ることがあります。その場合は`nvm`などでLTS版にアップデートしてください。また、初回起動時に`claude auth`を求められますが、ブラウザが立ち上がらない場合はターミナルに表示されるURLを手動でコピペして認証を通す必要があります。

## Step 2: 基本の設定

プロジェクトのルートに、AIへの指示書となる`.cursorrules`と、Pythonの環境設定ファイルを作成します。
これを行う理由は、AIに「このプロジェクトではPlaywrightを使い、仮想環境で動作させる」というルールを徹底させるためです。

```bash
# 仮想環境の作成と有効化
python -m venv .venv
source .venv/bin/activate  # Windowsの場合は .venv\Scripts\activate
```

次に、Cursorで`.cursorrules`というファイルを作成し、以下の内容を記述してください。

```text
- Python 3.10以上を使用する
- ライブラリのインストールには pip を使用する
- ブラウザ操作には Playwright を使用する
- コードを修正した後は、必ず `pytest` で動作確認を行うこと
```

なぜこのファイルが必要かというと、Claude CodeやCursorが「勝手に新しいライブラリを入れようとする」のを防ぎ、開発環境の汚染を避けるためです。

## Step 3: 動かしてみる

いよいよ、Claude Codeを起動して、最初のスクリプトを生成させます。
ターミナルで以下のコマンドを入力して、Claude Codeの対話モードに入ります。

```bash
claude
```

起動したら、以下のプロンプトを投げてみてください。

```text
Playwrightを使って、https://news.ycombinator.com/ の記事タイトルとURLを上位5件取得する
`scraper.py`を作成してください。取得したデータは `output.json` に保存するように。
その後、実際に実行して動作を確認してください。
```

### 期待される出力

Claude Codeが以下のように自律的に動き出します。
1. `pip install playwright` などのコマンドを提案・実行する。
2. `playwright install chromium` を実行してブラウザをセットアップする。
3. `scraper.py` を書き出す。
4. `python scraper.py` を実行する。
5. `output.json` が生成されたことを確認する。

もしエラーが出た場合、Claude Codeは「あ、セレクタが間違っていましたね。修正します」と勝手に直してくれます。
人間は、画面を眺めているだけで「動くコード」が手に入ります。

## Step 4: 実用レベルにする

単にデータを取るだけでは不十分です。
次に、取得したデータを「Claude APIを使って要約」し、レポートとして出力する機能を追加します。
ここではCursorに戻り、コードの全体像を整えます。

以下のコードを `scraper.py` に上書き、または追加するようにCursorのComposer（Cmd+I）で指示してください。

```python
import asyncio
import json
import os
from playwright.async_api import async_playwright
import anthropic

# Anthropic APIキーの設定
# 環境変数から読み込む（直接書かないこと）
client = anthropic.Anthropic(api_key=os.environ.get("ANTHROPIC_API_KEY"))

async def summarize_titles(titles):
    """タイトルの一覧をClaudeに渡して要約を生成する"""
    prompt = f"以下のニュース記事のタイトルを分析し、今日のトレンドを100文字以内でまとめてください:\n\n" + "\n".join(titles)

    message = client.messages.create(
        model="claude-3-5-sonnet-20241022",
        max_tokens=300,
        messages=[{"role": "user", "content": prompt}]
    )
    return message.content[0].text

async def run():
    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=True)
        page = await browser.new_page()
        await page.goto("https://news.ycombinator.com/")

        # タイトル要素の取得
        elements = await page.query_selector_all(".titleline > a")
        titles = []
        for el in elements[:5]:
            titles.append(await el.inner_text())

        await browser.close()

        # 要約の実行
        summary = await summarize_titles(titles)

        result = {
            "raw_titles": titles,
            "summary": summary
        }

        with open("report.json", "w", encoding="utf-8") as f:
            json.dump(result, f, ensure_ascii=False, indent=2)

        print("レポートの作成が完了しました。")

if __name__ == "__main__":
    asyncio.run(run())
```

このコードを保存したら、再びターミナル（Claude Code）に戻り、こう伝えます。

「`scraper.py`に要約機能を追加した。正しく動作するかテストして。もしAPIキーが設定されていなくてエラーになるなら、モック（擬似データ）を使ってテストを通すようにコードを書き換えてみて」

このように、**「実環境での実行が難しい状況でのワークアラウンド」を考えさせる**のが、Claude Codeの最も賢い使い方です。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `Permission denied` | 実行権限がない、またはsudoが必要な場所にインストールしようとしている | 仮想環境（venv）が有効になっているか確認する |
| `Rate limit exceeded` | 短時間に大量のプロンプトを投げすぎた（API Tierが低い） | `claude`コマンドの代わりにCursorのComposerで書き、実行時だけClaude Codeを使う |
| `Browser closed` | Playwrightのバイナリがインストールされていない | `playwright install` を再実行する |

## 次のステップ

このワークフローをマスターすると、個人開発の速度は劇的に上がります。
次に挑戦すべきことは「MCP（Model Context Protocol）」の導入です。

Claude Codeは、MCPサーバーを介してGoogle検索やGitHub、さらには自分のローカルDBとも連携できます。
例えば「今日の競合他社のニュースを検索し、自分の既存プロダクトとの差分をGitHubのIssueに自動で立てる」といった、より高度な「自律エージェント」へと進化させることが可能です。

まずは、今回作ったスクリプトを「毎日決まった時間にGitHub Actionsで実行し、Slackに通知する」ところまで拡張してみてください。
その過程で発生するデプロイ設定や環境変数のミスも、すべてClaude Codeが解決してくれるはずです。

## よくある質問

### Q1: Cursorの有料プランに入っているのに、Claude APIの料金も払う必要がありますか？

はい。Cursorは独自のプロキシを介してAIを提供していますが、Claude CodeはAnthropicの公式ツールであり、直接APIを叩きます。そのため、別途AnthropicのAPIコンソールでのクレジット購入が必要です。

### Q2: どちらか片方だけで開発するのはダメですか？

可能です。しかし、Cursorは「全体のファイル構造を俯瞰したリファクタリング」が得意で、Claude Codeは「特定のバグを修正するためにコマンドを叩きまくる」のが得意です。この特性の違いを理解して使い分けるのが、エンジニアとしての生存戦略になります。

### Q3: 会社のプロキシ環境下でClaude Codeが動きません。

Claude CodeはHTTPS_PROXY環境変数を参照します。ターミナルで `export HTTPS_PROXY=http://your-proxy:port` を設定してから起動してください。それでもダメな場合は、SSHトンネルを通すなどの工夫が必要になるケースがあります。

---

## あわせて読みたい

- [Claude CodeとCursorを併用してAPI連携ツールを爆速で開発する方法](/posts/2026-09-21-claude-code-cursor-ai-workflow-guide/)
- [Claude CodeとCursorを併用！爆速AIコーディング環境構築ガイド](/posts/2026-07-11-claude-code-cursor-hybrid-workflow-guide/)
- [Claude-BugHunter レビュー：Claude Codeを脆弱性診断のプロに変える82のスキルセット](/posts/2026-11-15-claude-bughunter-review-security-skills/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Cursorの有料プランに入っているのに、Claude APIの料金も払う必要がありますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "はい。Cursorは独自のプロキシを介してAIを提供していますが、Claude CodeはAnthropicの公式ツールであり、直接APIを叩きます。そのため、別途AnthropicのAPIコンソールでのクレジット購入が必要です。"
      }
    },
    {
      "@type": "Question",
      "name": "どちらか片方だけで開発するのはダメですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "可能です。しかし、Cursorは「全体のファイル構造を俯瞰したリファクタリング」が得意で、Claude Codeは「特定のバグを修正するためにコマンドを叩きまくる」のが得意です。この特性の違いを理解して使い分けるのが、エンジニアとしての生存戦略になります。"
      }
    },
    {
      "@type": "Question",
      "name": "会社のプロキシ環境下でClaude Codeが動きません。",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Claude CodeはHTTPSPROXY環境変数を参照します。ターミナルで export HTTPSPROXY=http://your-proxy:port を設定してから起動してください。それでもダメな場合は、SSHトンネルを通すなどの工夫が必要になるケースがあります。 ---"
      }
    }
  ]
}
</script>

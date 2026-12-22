---
title: "Claude CodeとCursorを併用した最強のAIコーディング環境構築と実践"
date: 2026-12-23T00:00:00+09:00
slug: "claude-code-cursor-ai-workflow-guide"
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
**所要時間:** 約45分 | **難易度:** ★★★★☆

## この記事で作るもの

Claude Codeでプロジェクトの雛形とコアロジックを高速生成し、CursorでUI調整と詳細なコードレビューを行う「株価監視Slack通知Bot」を作ります。
Pythonの基礎知識があれば、この記事の手順通りに進めるだけで、AIエージェントに自律的なコーディングをさせる感覚を掴めるはずです。
必要なものはAnthropicのAPIキーと、いくつかの開発ツールだけですね。

## 先に確認するスペック・料金

AIコーディングを本格的に実務へ投入するなら、まずAPIの利用料金と開発機材に投資する必要があります。
Claude CodeはCLI上で動作し、背後でClaude 3.5 Sonnetをフル回転させるため、1プロジェクトの生成で$1〜$5程度のAPI費用がかかることも珍しくありません。
AnthropicのAPIコンソールで「Tier 2（$50以上の入金）」以上になっていないと、レートリミット（回数制限）に引っかかり、開発のリズムが崩れてしまいます。

また、Cursorを快適に動かすならメモリは最低でも32GB、できれば64GBは欲しいところですね。
私はRTX 4090を2枚挿した自作機を使っていますが、ローカルLLMを動かさない場面でも、ブラウザのタブとIDE、Dockerを同時に開くとメモリ32GBでは心もとないと感じます。
Macユーザーなら、M2/M3のPro以上のチップでメモリを積んだモデルを強く推奨します。

## なぜこの方法を選ぶのか

現在、Cursor単体でも十分に開発は可能ですが、ディレクトリ構造をゼロから考えたり、複数のファイルにまたがる大規模なリファクタリングをしたりする場合、Claude Codeの方が圧倒的に「自律性」が高いからです。
Cursorは「エディタの中の賢い助手」ですが、Claude Codeは「ターミナルを操作できる自律エンジニア」に近い挙動を見せます。
一方で、Claude CodeはCLI（黒い画面）ベースのため、生成されたコードの微調整や視覚的な確認には向きません。
「Claude Codeに土台を作らせ、Cursorで魂を込める」という分業が、2024年現在のAI開発における最短ルートだと私は確信しています。

## Step 1: 環境を整える

まずはClaude Codeをインストールします。これはNode.js環境（v18以上）が必要です。

```bash
# Node.jsのバージョン確認
node -v

# Claude Codeのインストール（公式のCLIツールです）
npm install -g @anthropic-ai/claude-code

# 初期設定
claude auth login
```

`claude auth login`を実行するとブラウザが開き、Anthropicアカウントでの認証が求められます。
この時、APIキーの残高がないとエラーになるため、事前に数ドル分はチャージしておきましょう。

⚠️ **落とし穴:** macOSでインストール時に権限エラーが出る場合は、`sudo`を付けるのではなく、`nvm`（Node Version Manager）を使ってユーザーローカルにNode環境を構築してください。システム領域のNodeを汚すと、後のパッケージ管理で必ずハマります。

## Step 2: Claude Codeによるプロジェクト生成

プロジェクト専用のディレクトリを作成し、Claude Codeを起動します。

```bash
mkdir ai-stock-bot
cd ai-stock-bot
claude
```

ターミナルがClaude Codeの対話モードに切り替わります。ここで、一気に要件を伝えてファイル群を生成させます。

```text
# Claude Codeへの指示例
Pythonで特定の株価（例: NVDA, AAPL）を1時間おきに監視し、
前日比で3%以上の変動があったらSlackの特定チャンネルに通知するBotを作ってください。
以下の構成にしてください：
1. .envで設定（APIキー、Slack Webhook URL）
2. yfinanceライブラリを使用
3. エラーハンドリングとログ出力を適切に行う
4. 依存関係をrequirements.txtにまとめる
```

Claude Codeは「ファイルを生成していいか？」と聞いてくるので、`y`（Yes）を押し続けます。
この「ターミナル上で直接ファイルを作成・編集できる」のがClaude Codeの強みですね。

## Step 3: Cursorでコードを「磨く」

Claude Codeがファイルの生成を終えたら、次はCursorの出番です。
一度Claude Codeを`exit`で終了し、現在のディレクトリをCursorで開きます。

```bash
code . # Cursorをパスに通している場合
```

ここからは、Cursorの「Composer（Ctrl+I / Cmd+I）」を使って、コードの品質を高めていきます。
Claude Codeが書いたコードはロジックは正しいですが、時として「あまりにシンプルすぎる」ことがあります。

CursorのComposerを開き、以下のように指示してコードを修正させます。

```text
# Cursorへの指示
生成されたmain.pyの通知メッセージを、もっと見やすくリッチな形式（SlackのBlock Kit形式）に変更してください。
また、将来的に監視銘柄を増やせるように、監視対象を外部のJSONファイルから読み込む仕様に変更してください。
```

Cursorはファイル全体をスキャンしながら、差分をハイライトで表示してくれます。
`Apply`を押すだけで、複数のファイルが同時に更新される快感は、一度味わうと戻れませんね。

## Step 4: 実用レベルにする（APIキーの設定と実行）

実際の動作確認を行います。
まず、SlackのWebhook URLを取得し、`.env`ファイルを作成します。

```python
# .env（必ず自分のキーに書き換えてください）
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/Txxx/Bxxx/Xxxx
WATCH_LIST=NVDA,AAPL,TSLA
```

次に、ライブラリをインストールして実行します。

```bash
# 仮想環境の作成
python -m venv venv
source venv/bin/activate  # Windowsは venv\Scripts\activate

# 依存ライブラリのインストール
pip install -r requirements.txt

# 実行
python main.py
```

### 期待される出力

```text
[INFO] 監視を開始しました...
[INFO] NVDA: 現在値 135.20 (前日比 +3.5%) - Slack通知を送信しました。
[INFO] AAPL: 現在値 220.10 (前日比 +0.2%) - 変動なし。
```

もしここでエラーが出た場合は、再度Claude Codeを起動してターミナルにエラーログを貼り付けてください。
「このエラーを直して」と言うだけで、自動的にコードを修正してくれます。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `claude: command not found` | パスが通っていない | `npm bin -g`でパスを確認し、`~/.zshrc`等に追加する |
| `Rate limit reached` | APIの使用制限 | Anthropicの管理画面でTierを上げる（課金） |
| `ModuleNotFoundError` | 仮想環境の不一致 | Cursorのインタープリタ設定がvenvになっているか確認 |

## 次のステップ

この記事で、Claude Codeによる「高速生成」とCursorによる「精密編集」の組み合わせを体験できたはずです。
次のステップとしては、以下の課題に挑戦してみてください。

1. **Docker化:** このBotをAWSやGCPで24時間動かすために、Dockerイメージを作成させる。
2. **LLMによる分析追加:** 株価だけでなく、その銘柄に関する最新ニュースをスクレイピングし、Claudeに「買いか売りか」の判断を添えさせる。
3. **GitHub Actions連携:** コードをPushした瞬間に自動テストが走るCI環境をClaude Codeに構築させる。

私自身の経験上、AIツールは「どっちが良いか」ではなく「どう組み合わせるか」が重要です。
CLIのスピード感とIDEの視認性を使い分けることで、開発速度は確実に3倍以上に跳ね上がりますよ。

## よくある質問

### Q1: Claude CodeとCursor、どちらか片方だけで良くないですか？

片方だけでも可能ですが、効率が落ちます。Claude Codeはファイルの一括生成や環境構築（ライブラリのインストール指示など）に強く、Cursorは個別のコード修正やデバッグ、UI調整の視認性に優れているからです。

### Q2: API代が怖いです。節約する方法はありますか？

Claude Codeの設定で、コンテキストに含めるファイルを最小限にするか、頻繁に`exit`してセッションをリセットするのが有効です。また、Cursorのモデルを「Claude 3.5 Haiku」に切り替えることで、日常的な微修正のコストを抑えられます。

### Q3: Windowsでも同じように動きますか？

はい、Node.jsとPythonが入っていれば基本的に同じです。ただし、コマンドプロンプトではなくPowerShellやWSL2（Ubuntu）を使うことを強くおすすめします。Claude CodeはUnixライクな環境の方が親和性が高いですね。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">MacBook Pro (M3 Max / 64GB)</strong>
<p style="color:#555;margin:8px 0;font-size:14px">AIを複数立ち上げても重くならないメモリ容量。64GBは開発者の新標準。</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%252064GB%2520Apple%2520Silicon%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%252064GB%2520Apple%2520Silicon%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=MacBook%20Pro%2064GB%20Apple%20Silicon&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

---

## あわせて読みたい

- [Claude CodeとCursorを併用したAIコーディング環境構築と実践ガイド](/posts/2026-11-17-claude-code-cursor-ai-coding-guide/)
- [Claude CodeとCursorを併用する最強のAI開発環境作り](/posts/2026-10-02-claude-code-cursor-ai-coding-setup/)
- [Claude CodeとCursorを使い分ける最強のAIコーディング環境構築](/posts/2026-11-29-claude-code-cursor-hybrid-workflow-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Claude CodeとCursor、どちらか片方だけで良くないですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "片方だけでも可能ですが、効率が落ちます。Claude Codeはファイルの一括生成や環境構築（ライブラリのインストール指示など）に強く、Cursorは個別のコード修正やデバッグ、UI調整の視認性に優れているからです。"
      }
    },
    {
      "@type": "Question",
      "name": "API代が怖いです。節約する方法はありますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Claude Codeの設定で、コンテキストに含めるファイルを最小限にするか、頻繁にexitしてセッションをリセットするのが有効です。また、Cursorのモデルを「Claude 3.5 Haiku」に切り替えることで、日常的な微修正のコストを抑えられます。"
      }
    },
    {
      "@type": "Question",
      "name": "Windowsでも同じように動きますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "はい、Node.jsとPythonが入っていれば基本的に同じです。ただし、コマンドプロンプトではなくPowerShellやWSL2（Ubuntu）を使うことを強くおすすめします。Claude CodeはUnixライクな環境の方が親和性が高いですね。 {{< rawhtml >}} <div style=\"border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa\"> <p style=\"margin:0 0 4px;font-size:13px;color:#888\">📦 この記事に関連する商品（楽天メインで価格確認）</p> <strong style=\"font-size:16px\">MacBook Pro (M3 Max / 64GB)</strong> <p style=\"color:#555;margin:8px 0;font-size:14px\">AIを複数立ち上げても重くならないメモリ容量。64GBは開発者の新標準。</p> <div style=\"display:flex;gap:8px;flex-wrap:wrap\"> <a href=\"https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%252064GB%2520Apple%2520Silicon%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%252064GB%2520Apple%2520Silicon%2F\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold\">楽天で価格を見る</a> <a href=\"https://www.amazon.co.jp/s?k=MacBook%20Pro%2064GB%20Apple%20Silicon&tag=negi3939-22\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold\">Amazonでも確認</a> </div> <p style=\"margin:8px 0 0;font-size:11px;color:#aaa\">※アフィリエイトリンクを含みます</p> </div> {{< /rawhtml >}} ---"
      }
    }
  ]
}
</script>

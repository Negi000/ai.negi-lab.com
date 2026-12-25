---
title: "Claude CodeとCursorを併用して爆速で開発するAIコーディング環境の構築方法"
date: 2026-12-25T00:00:00+09:00
slug: "claude-code-cursor-ai-workflow-guide"
cover:
  image: "/images/posts/2026-12-25-claude-code-cursor-ai-workflow-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Claude Code 使い方"
  - "Cursor 併用"
  - "AIコーディング エージェント"
  - "Anthropic API 開発"
---
**所要時間:** 約30分 | **難易度:** ★★★☆☆

## この記事で作るもの

Claude CodeとCursorを完全に同期させ、自然言語の指示だけで「特定のWebサイトから情報を抽出し、グラフ化するPythonツール」を完成させます。
Cursorでコードの全体像を俯瞰しつつ、Claude Codeに「ターミナル操作」「テスト実行」「バグ修正」を自律的に行わせるハイブリッドな開発フローを構築するのが目的です。
前提として、Pythonの基本的な実行環境があることと、ターミナル操作に抵抗がないことを想定しています。

## 先に確認するスペック・料金

AIコーディングを本気でやるなら、ハードウェアよりも「API代」と「サブスク代」への投資が優先です。
Claude CodeはAnthropicのAPIを直接叩くため、従量課金制です。1時間の集中した開発で5ドルから10ドル程度（約750円〜1500円）消費することもありますが、エンジニアの時給を考えれば格安と言えます。
一方のCursorは、月額20ドルのProプランが必須です。無料枠では今回のような高度な連携はストレスが溜まるだけなので、投資と割り切りましょう。

PCスペックについては、MacBookならメモリ32GB以上を推奨します。
私は自宅でRTX 4090を2枚挿したUbuntuサーバーを運用していますが、VS CodeやCursor、複数のブラウザタブ、そしてClaude Codeを同時に動かすと、16GBではスワップが発生して開発体験が著しく低下します。
APIのレスポンス自体はクラウド側ですが、ローカルでのファイル解析やLSP（Language Server Protocol）の負荷を侮ってはいけません。

## なぜこの方法を選ぶのか

現在、AIコーディングツールは「Cursor」と「Claude Code」の2強状態です。
CursorはGUIエディタとして最高峰ですが、ターミナルの実行結果を見て、自分でファイルを修正し、また実行するという「ループ」には人間の介在が必要です。
対してClaude Codeは、ターミナルの中で「テストが通るまで自分でコードを書き直す」というエージェント的な動きが得意です。

どちらか一方で完結させるのではなく、Cursorを「設計図と全体確認」に使い、Claude Codeを「泥臭い実装とデバッグの自動化」に使うのが、現時点で最も生産性が高いアプローチです。
GitHub CopilotやAiderも試しましたが、Anthropic公式が提供するClaude Codeの「思考の深さ」と、Cursorの「直感的なコード補完」の組み合わせには勝てませんでした。

## Step 1: 環境を整える

まずはClaude Codeをインストールします。これはNode.js環境で動作するCLIツールです。

```bash
# Node.js 18以上が必要です
node -v

# Claude Codeのインストール
npm install -g @anthropic-ai/claude-code

# 初期設定と認証
claude auth
```

`claude auth`を実行するとブラウザが立ち上がり、Anthropicのアカウントと連携されます。
APIキーを直接環境変数に入れる方法もありますが、このコマンドでの認証が最もトラブルが少なく、設定も自動で行われるため推奨します。
もしインストール時に権限エラーが出る場合は、`sudo`をつけるのではなく、Node.jsの管理を`nvm`や`volta`に切り替えることを検討してください。

⚠️ **落とし穴:**
Claude Codeはデフォルトでプロジェクト内のファイルをスキャンします。
巨大な`node_modules`や`.venv`（仮想環境）が含まれていると、スキャンに時間がかかるだけでなく、無駄なトークンを消費する原因になります。
必ず`.gitignore`を適切に設定し、不要なディレクトリを Claude Code の視界から外しておきましょう。

## Step 2: 基本の設定

Cursorを立ち上げ、新しいプロジェクトフォルダ（例：`ai-stock-tool`）を作成します。
このフォルダ内で、Claude CodeとCursorが喧嘩しないように、いくつかの設定ファイルを用意します。

```bash
mkdir ai-stock-tool
cd ai-stock-tool
git init
```

次に、Claude Codeがプロジェクトのルールを理解するための設定ファイル`.claudecode.md`（または`.cursorrules`を流用）を作成します。
私は、Cursorの設定ファイルである`.cursorrules`をClaude Codeにも読み込ませる運用をしています。

```markdown
# .cursorrules / .claudecode.md
- 言語は日本語で応答すること
- Pythonの外部ライブラリは常に最新版を使用し、uvで管理すること
- コードを書いた後は、必ず `pytest` で動作確認を行うこと
- グラフ作成には `plotly` を使用し、HTML形式で保存すること
```

なぜ`uv`を使うのか。それは、Claude Codeにパッケージ管理を任せる際、`pip`よりも圧倒的に高速で、かつ依存関係の解決が正確だからです。
0.1秒を争うAIとの対話において、ライブラリのインストール待ち時間は思考のノイズになります。

## Step 3: 動かしてみる

それでは、実際にClaude Codeを使って「Yahoo Financeから株価を取得するスクリプト」の土台を作らせます。
ターミナル（Cursor内のターミナルでOK）で以下を打ち込みます。

```bash
claude "yfinanceを使って、日本の個別銘柄（例：7203）の過去1年間の終値を、uvで環境構築して取得するスクリプトを書いて"
```

### 期待される出力

```
- uv init を実行しました
- yfinance, pandas をインストールしました
- main.py を作成しました
- 実行してデータが取得できることを確認しました
```

Claude Codeの凄いところは、コードを書くだけでなく、勝手に`uv init`を実行し、足りないライブラリをインストールし、実行テストまで済ませてしまう点です。
Cursorを使っている私たちは、画面上でファイルがリアルタイムに生成・更新されるのを眺めているだけで済みます。

## Step 4: 実用レベルにする

単にデータを出すだけでは面白くありません。これを「ブラウザで閲覧できる可視化ツール」にアップグレードします。
ここからは、Cursorの「Composer」機能とClaude Codeを使い分けます。

まず、CursorのComposer（Cmd+I / Ctrl+I）で、UIの見た目を整えます。
「main.pyで取得したデータを、美しくインタラクティブなチャートにする機能を追記して。Plotlyを使って」と指示します。
Cursorはコードの「見栄え」や「文脈」を捉えるのが非常に上手いです。

次に、そのコードが「実際に動くか」の検証をClaude Codeに丸投げします。

```bash
# ターミナルで
claude "作成されたスクリプトを実行して。もしエラーが出たら修正して、最終的に output.html が生成されるまで繰り返して"
```

私は以前、この工程を手動でやっていました。
エラーが出る → エラーログをコピーする → AIに貼り付ける → 修正コードをもらう → 自分で書き換える。
この「コピペの往復」をClaude Codeが完全に代行してくれます。
実際に試した際、Plotlyの型定義エラーが出ましたが、Claude Codeは自らエラーログを読み取り、`pip install`の不足を察知して30秒で解決しました。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `claude: command not found` | パスが通っていない | `npm list -g`で場所を確認し、PATHを通すか`npx @anthropic-ai/claude-code`を使う |
| `Rate limit reached` | APIの利用制限 | Anthropicのティア（Tier）を上げるために、少額でも課金実績を作る |
| ファイルが同期されない | Cursorのインデックス遅延 | 一度ファイルを保存（Cmd+S）するか、Cursorを再起動してリロードさせる |

## 次のステップ

ここまでで、Claude Codeが「エージェントとして実行」し、Cursorが「エディタとして俯瞰する」という最強の布陣が整いました。
次に挑戦すべきは、**MCP（Model Context Protocol）**の導入です。
Claude CodeはMCPをサポートしており、例えばローカルのデータベースや、Google Drive、GitHubのIssueと直接連携させることができます。

「GitHubの未解決Issueを読み込んで、それを解決するPRを自動で作っておいて」という指示が、現実味を帯びてきます。
まずは、自分のプロジェクトのテストコードをClaude Codeに100%書かせることから始めてみてください。
手動でテストを書くのが馬鹿らしくなるはずです。

## よくある質問

### Q1: CursorのComposer機能だけで十分ではないですか？

Composerも強力ですが、ターミナルの出力を完璧に理解して、逐次修正を繰り返す「ループの完結」においてはClaude Codeに軍配が上がります。複雑なデバッグほどClaude Codeが輝きます。

### Q2: API代が怖いです。節約する方法はありますか？

`.claudecode.md`で「不必要なファイルは読まない」ように指定するのが最も効果的です。また、大きな修正はCursorのComposer（定額制）で行い、実行とデバッグだけをClaude Codeで行うとコストを抑えられます。

### Q3: Windowsでも同じように動きますか？

WSL2環境を強く推奨します。Claude CodeはUnixライクなコマンド操作を前提として動く場面が多いため、Windows直のPowerShellだとパスの解釈などでAIが混乱することがあります。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">MacBook Pro M3 Max</strong>
<p style="color:#555;margin:8px 0;font-size:14px">AIエージェントとエディタを同時並行で動かすには32GB以上のメモリが必須</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%2520Max%252064GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%2520Max%252064GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=MacBook%20Pro%20M3%20Max%2064GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

---

## あわせて読みたい

- [Claude CodeとCursorを併用したAIコーディング環境の構築と使い方](/posts/2026-10-31-claude-code-cursor-ai-development-guide/)
- [Claude CodeとCursorを併用し、バックエンドのAPIサーバー構築から自動テスト、Gitコミットまでを完全にAI主導で完結させる手法を解説します。](/posts/2026-10-04-claude-code-cursor-workflow-guide/)
- [Claude CodeとCursorの使い分け：FastAPIで小さな天気APIを作る](/posts/2026-11-11-claude-code-cursor-ai-coding-setup-guide/)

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
        "text": "Composerも強力ですが、ターミナルの出力を完璧に理解して、逐次修正を繰り返す「ループの完結」においてはClaude Codeに軍配が上がります。複雑なデバッグほどClaude Codeが輝きます。"
      }
    },
    {
      "@type": "Question",
      "name": "API代が怖いです。節約する方法はありますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": ".claudecode.mdで「不必要なファイルは読まない」ように指定するのが最も効果的です。また、大きな修正はCursorのComposer（定額制）で行い、実行とデバッグだけをClaude Codeで行うとコストを抑えられます。"
      }
    },
    {
      "@type": "Question",
      "name": "Windowsでも同じように動きますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "WSL2環境を強く推奨します。Claude CodeはUnixライクなコマンド操作を前提として動く場面が多いため、Windows直のPowerShellだとパスの解釈などでAIが混乱することがあります。 {{< rawhtml >}} <div style=\"border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa\"> <p style=\"margin:0 0 4px;font-size:13px;color:#888\">📦 この記事に関連する商品（楽天メインで価格確認）</p> <strong style=\"font-size:16px\">MacBook Pro M3 Max</strong> <p style=\"color:#555;margin:8px 0;font-size:14px\">AIエージェントとエディタを同時並行で動かすには32GB以上のメモリが必須</p> <div style=\"display:flex;gap:8px;flex-wrap:wrap\"> <a href=\"https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%2520Max%252064GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%2520Max%252064GB%2F\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold\">楽天で価格を見る</a> <a href=\"https://www.amazon.co.jp/s?k=MacBook%20Pro%20M3%20Max%2064GB&tag=negi3939-22\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold\">Amazonでも確認</a> </div> <p style=\"margin:8px 0 0;font-size:11px;color:#aaa\">※アフィリエイトリンクを含みます</p> </div> {{< /rawhtml >}} ---"
      }
    }
  ]
}
</script>

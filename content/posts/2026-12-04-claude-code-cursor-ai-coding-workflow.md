---
title: "Claude CodeとCursorを使い分ける最強のAIコーディング環境構築ガイド"
date: 2026-12-04T00:00:00+09:00
slug: "claude-code-cursor-ai-coding-workflow"
cover:
  image: "/images/posts/2026-12-04-claude-code-cursor-ai-coding-workflow.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Claude Code 使い方"
  - "Cursor 併用"
  - "AIエージェント コーディング"
  - "Python 開発効率化"
---
**所要時間:** 約40分 | **難易度:** ★★★☆☆

## この記事で作るもの

- Claude CodeとCursorを連携させ、外部API（OpenWeatherMap）から情報を取得してSlackに通知するPythonツールを自動生成します。
- 単なるコード生成ではなく、依存関係の解決、テストコードの作成、GitへのコミットまでをAIエージェントに自律実行させます。
- 前提知識として、基本的なターミナル操作とPythonの基礎（変数や関数の概念）を理解している必要があります。
- 必要なものは、AnthropicのAPIキー、Cursorのプロプラン（推奨）、そしてNode.js環境です。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">MacBook Air M3</strong>
<p style="color:#555;margin:8px 0;font-size:14px">AIエージェントの自律実行とローカルビルドを並行しても動作が安定する</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Air%2520M3%252024GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Air%2520M3%252024GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=MacBook%20Air%20M3%2024GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## 先に確認するスペック・料金

この環境を整える前に、コスト面をシビアに見積もっておく必要があります。
まずCursorは月額$20の有料プランでないと、Composer機能（複数ファイル編集）の恩恵を十分に受けられません。
次にClaude Codeですが、これは「Claude 3.5 Sonnet」のAPIを直接叩くため、従量課金制です。
Claude Codeはターミナルで自律的に動くため、1回のタスクで数十回トークンをやり取りし、複雑な修正だと1タスクで$1〜$3程度消費することもあります。

ハードウェアについては、AI処理をクラウドで行うため、MacBook Air程度のスペックで十分動作します。
ただし、ローカルでのビルドやテストを高速化したいなら、メモリは最低でも16GB、できれば32GB以上を推奨します。
私はRTX 4090を2枚挿した自作サーバーを愛用していますが、この記事の構成なら、M2/M3チップを搭載したMacBookが最も体験が良いと感じました。
API料金を抑えたい場合は、`.claudeignore`の設定を徹底し、不要なファイルをAIに読み込ませない工夫が必須になります。

## なぜこの方法を選ぶのか

現在、AIコーディングの世界には「Cursor」と「Claude Code」という二大巨頭が存在します。
CursorはIDEとして「コードを読み書きする体験」に特化しており、人間がエディタ上で微調整する作業に向いています。
一方でClaude Codeは、ターミナル上で「コマンドを実行し、エラーを読み、修正し、テストを回す」というエンジニアの思考プロセスを代替するエージェントです。

結論から言うと、この2つを併用するのが現状のベストプラクティスです。
Cursorで全体の設計図（アーキテクチャ）を作り、Claude Codeに泥臭い「環境構築・デバッグ・テスト・Git管理」を丸投げする。
これによって、エンジニアは「何を開発するか」という意思決定に集中できるようになります。
他のツールとしてAiderやClineもありますが、Anthropic公式のClaude Codeは、コンテキストの管理能力と実行速度において頭一つ抜けています。

## Step 1: 環境を整える

まずはClaude Codeをインストールするための準備をします。
Node.jsがインストールされている環境で、以下のコマンドを実行してください。

```bash
# Claude Codeをグローバルにインストール
npm install -g @anthropic-ai/claude-code

# Pythonのパッケージ管理ツールuvをインストール（爆速で環境構築するため）
curl -LsSf https://astral.sh/uv/install.sh | sh

# プロジェクトディレクトリの作成
mkdir ai-notifier && cd ai-notifier
```

`npm install`でインストールされる`@anthropic-ai/claude-code`は、Anthropicが提供する公式CLIです。
また、Pythonの管理には`pip`ではなく`uv`を使います。
`uv`はRust製で非常に高速であり、Claude Codeが環境構築を行う際の待ち時間を大幅に短縮できるため、この構成には欠かせません。

⚠️ **落とし穴:** Node.jsのバージョンが古いとインストールに失敗します。v18以上であることを確認してください。また、`claude`コマンドを実行した際に「権限がない」と怒られた場合は、`sudo`を使うのではなく、`nvm`などでNode.jsの実行環境をユーザーディレクトリ管理下に置くのが正解です。

## Step 2: 基本の設定

Claude Codeを動かすには、AnthropicのAPIキーが必要です。
ブラウザでAnthropicのコンソールから「Claude 3.5 Sonnet」が使えるキーを発行してください。

```bash
# APIキーを環境変数に設定（~/.zshrc や ~/.bashrc に追記推奨）
export ANTHROPIC_API_KEY='your-api-key-here'

# Claude Codeの初期化と認証
claude auth
```

`claude auth`を実行すると、ブラウザが開き、Anthropicアカウントとの連携を求められます。
なぜAPIキーの直接入力だけでなく、この認証が必要なのかというと、Claude Codeがターミナル上で安全に操作を行うための権限確認を兼ねているからです。

次に、プロジェクトのルートに`.claudeignore`を作成します。
これを行わないと、AIが巨大なライブラリファイルをすべて読み込もうとして、API料金が爆発します。

```text
# .claudeignore
.venv/
__pycache__/
.git/
node_modules/
```

## Step 3: 動かしてみる

ここからが本番です。
まずはCursorを開き、プロジェクトの雛形を作ります。
Cursorで `Cmd + I` (Composer) を押し、以下の指示を出してください。

「SlackとOpenWeatherMapを使って、毎朝の天気を通知するPythonツールの基本設計をして。`main.py`と設定ファイル、あと要件をまとめた`README.md`を作成して。」

Cursorがファイルを作成したら、ターミナルに切り替えてClaude Codeを起動します。

```bash
claude
```

Claude Codeのプロンプトが表示されたら、以下のように指示を出します。

「Cursorが作った設計をもとに、`uv`を使って仮想環境を構築し、必要なライブラリをインストールして。その後、OpenWeatherMapからデータを取得する関数のユニットテストを`pytest`で作成し、テストが通るまでコードを修正して。」

### 期待される出力

```text
[Claude]
1. Running: uv init
2. Running: uv add requests pytest python-dotenv
3. Creating tests/test_weather.py
4. Running: pytest
   -> Result: Failed (ModuleNotFoundError: No module named 'app')
5. Fixing main.py imports...
6. Running: pytest
   -> Result: Passed (3 tests passed)
```

Claude Codeは、自分の実行したコマンドのエラーを読み取り、自律的にコードを修正します。
私たちが「エラーが出たから直して」と言う必要すらありません。
テストが通るまで、彼は勝手に試行錯誤を繰り返します。

## Step 4: 実用レベルにする

単に動くだけではなく、実務で使えるレベルに磨き上げます。
具体的には、APIキーの漏洩を防ぐための`.env`管理と、エラーログの出力を強化します。
Claude Codeに対して、さらにこう命じてください。

「このツールを商用レベルにしたい。具体的には、APIのタイムアウト処理、リトライロジック、そして構造化ロギングを追加して。最後に、ここまでの変更内容を整理してGitにコミットして。」

```python
# Claude Codeが生成するであろう堅牢なコードのイメージ
import os
import logging
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry
import requests

# ログの設定
logging.basicConfig(level=logging.INFO, format='%(asctime)s - %(levelname)s - %(message)s')
logger = logging.getLogger(__name__)

def get_weather(city_id, api_key):
    session = requests.Session()
    # リトライ戦略の定義：ネットワーク不安定な環境でも耐えられるようにする
    retries = Retry(total=3, backoff_factor=1, status_forcelist=[500, 502, 503, 504])
    session.mount('https://', HTTPAdapter(max_retries=retries))

    try:
        url = f"https://api.openweathermap.org/data/2.5/weather?id={city_id}&appid={api_key}"
        response = session.get(url, timeout=10) # タイムアウト設定は必須
        response.raise_for_status()
        return response.json()
    except requests.exceptions.RequestException as e:
        logger.error(f"Weather API Error: {e}")
        return None
```

Claude Codeはコードを書き換えるだけでなく、実際に`git add .`や`git commit -m "feat: add retry logic and logging"`といった操作まで行います。
指示を出して数分待つだけで、テスト済みのコミット済みの成果物が手元に残ります。
これこそが、従来の「チャットAI」と「AIエージェント」の決定的な違いです。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `Permission denied` | Claude Codeにファイル操作権限がない | 実行中のターミナルにフルディスクアクセス権限を与える |
| `Context window exceeded` | 読み込ませるファイルが多すぎる | `.claudeignore` を見直し、不要なディレクトリを除外する |
| `API Credit exhausted` | プリペイド残高がゼロになった | Anthropic Consoleでクレジットをチャージする |

## 次のステップ

この環境を構築できたあなたは、すでに「AIに指示を出す人」から「AIを指揮する監督」へと進化しています。
次に試すべきは、MCP（Model Context Protocol）の導入です。
MCPを使えば、Claude CodeにGoogleカレンダーの予定を読み込ませたり、Slackのメッセージを直接送信させたりする「独自のツール」を自作して外付けできるようになります。

また、今回はPythonを使いましたが、Claude CodeはTypeScriptやRustのビルドエラー解決も非常に得意です。
特に型定義が複雑なフロントエンド開発において、CursorでUIを作り、Claude Codeで型の不整合を潰すというフローを試してみてください。
開発速度が物理的に2倍、3倍になる感覚を味わえるはずです。

## よくある質問

### Q1: CursorのComposer機能だけで十分ではないですか？

CursorのComposerは非常に優秀ですが、ターミナルの出力を完璧に把握して、自分でパッケージをインストールし、テストが通るまでループを回す「自律性」においてはClaude Codeに軍配が上がります。
Cursorは設計、Claude Codeは実行、と使い分けるのが最も効率的です。

### Q2: API代がいくらかかるか不安です。

Claude Codeは一度の実行で大量のトークンを消費することがあります。
対策として、`claude`起動時に「予算を$1までに制限して」と伝えるか、こまめに会話をリセット（`/compact`コマンド等）して、コンテキストが肥大化しすぎないように調整するのがコツです。

### Q3: 会社のプロジェクトで使っても安全ですか？

Claude Codeは入力データを学習に使わない設定（Zero Data Retention）が、特定のAPIプランで適用されます。
しかし、ターミナルで自由にコマンドを実行させる以上、破壊的な操作を行うリスクもゼロではありません。
必ずサンドボックス環境か、Gitで常にロールバックできる状態で使用してください。

---

## あわせて読みたい

- [Claude CodeとCursorの併用ガイド：小さな変更とテストで始める](/posts/2026-11-26-claude-code-cursor-workflow-guide/)
- [Claude CodeとCursorを併用する最強のAIコーディング環境構築ガイド](/posts/2026-08-19-claude-code-cursor-ai-coding-tutorial/)
- [Claude CodeとCursorを併用した最強のAIコーディング環境構築ガイド](/posts/2026-10-18-claude-code-cursor-ai-coding-workflow-guide/)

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
        "text": "CursorのComposerは非常に優秀ですが、ターミナルの出力を完璧に把握して、自分でパッケージをインストールし、テストが通るまでループを回す「自律性」においてはClaude Codeに軍配が上がります。 Cursorは設計、Claude Codeは実行、と使い分けるのが最も効率的です。"
      }
    },
    {
      "@type": "Question",
      "name": "API代がいくらかかるか不安です。",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Claude Codeは一度の実行で大量のトークンを消費することがあります。 対策として、claude起動時に「予算を$1までに制限して」と伝えるか、こまめに会話をリセット（/compactコマンド等）して、コンテキストが肥大化しすぎないように調整するのがコツです。"
      }
    },
    {
      "@type": "Question",
      "name": "会社のプロジェクトで使っても安全ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Claude Codeは入力データを学習に使わない設定（Zero Data Retention）が、特定のAPIプランで適用されます。 しかし、ターミナルで自由にコマンドを実行させる以上、破壊的な操作を行うリスクもゼロではありません。 必ずサンドボックス環境か、Gitで常にロールバックできる状態で使用してください。 ---"
      }
    }
  ]
}
</script>

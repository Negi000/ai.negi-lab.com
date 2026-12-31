---
title: "Claude CodeとCursorを併用して爆速でWebアプリを開発する方法"
date: 2026-12-31T00:00:00+09:00
slug: "claude-code-cursor-hybrid-workflow-guide"
cover:
  image: "/images/posts/2026-12-31-claude-code-cursor-hybrid-workflow-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Claude Code 使い方"
  - "Cursor 併用"
  - "FastAPI 開発"
  - "AIエージェント コーディング"
---
**所要時間:** 約45分 | **難易度:** ★★★★☆

## この記事で作るもの

Cursorで全体の設計とコード編集を行い、Claude Codeで環境構築・テスト実行・デバッグを自律的に行わせる「FastAPIを用いたSQLite連携のタスク管理API」を作成します。
Pythonの基礎知識（仮想環境やpipの概念）があることを前提に、APIキーの取得からデプロイ可能なコードの状態まで一気に進めます。

必要なもの：
- Anthropic APIキー（Claude 3.5 Sonnetが動くティアであること）
- Cursor（Proプラン推奨）
- Node.js 18以上（Claude Codeの実行に必要）
- Python 3.10以上

## 先に確認するスペック・料金

この環境を構築するにあたって、最も重要なのはハードウェアスペックよりも「APIの予算管理」です。
Claude CodeはCLI上で自律的にファイルを読み書きし、テストを実行するため、1回のタスクで数十円から、複雑なリファクタリングでは数百円単位のトークンを消費します。
月間予算（Usage Limit）を最低でも$50程度に設定しておかないと、作業途中で制限がかかるため注意してください。

PCスペックについては、CursorがElectronベースで重いため、メモリは最低でも16GB、できれば32GB以上を推奨します。
私はMacBook Pro（M3 Max / 64GB）と自宅サーバー（RTX 4090 2枚挿し）を使い分けていますが、APIベースの開発ならMacBook単体で十分です。
また、Claude Codeを利用するためのターミナル環境は、VS Code内蔵のものではなく、iTerm2やWezTermなど、バッファを多く持てる外部ターミナルを使うとログの追いかけが楽になります。

## なぜこの方法を選ぶのか

現在、AIコーディングツールは「Cursor（IDE型）」と「Claude Code / Aider（CLIエージェント型）」の2勢力に分かれています。
CursorのComposer機能は強力ですが、依存関係の解決や、テスト結果を見てコードを修正し続ける「ループ処理」の自律性において、CLI型のClaude Codeに一日の長があります。
一方で、Claude Codeはファイル全体の構造を俯瞰したり、細かいUIの微調整をしたりするのには向きません。

結論として、設計とUI実装はCursorで行い、バックエンドのロジック構築やテスト駆動開発（TDD）のループをClaude Codeに丸投げするのが、現時点で最も開発効率が高い組み合わせです。
どちらか一方に絞るのではなく、それぞれの得意分野を「GUIとCLI」で使い分けるのがベストなアプローチと言えます。

## Step 1: 環境を整える

まずはClaude Codeをインストールし、Cursorでプロジェクトを開く準備をします。

```bash
# Claude Codeのインストール（Anthropic公式）
npm install -g @anthropic-ai/claude-code

# プロジェクトディレクトリの作成
mkdir ai-coding-taskapp
cd ai-coding-taskapp

# Cursorで現在のディレクトリを開く
cursor .
```

`npm install`でエラーが出る場合は、Node.jsのバージョンを確認してください。`v18.0.0`未満では動作しません。
Claude Codeをインストールしたら、ターミナルで `claude` と打ち込み、初回認証を済ませます。
ブラウザが立ち上がり、Anthropicのアカウントでログインを求められますが、これは普段のClaude.aiのログインとは別に、API利用の権限設定が必要です。

⚠️ **落とし穴:**
Claude Codeの認証時に「クレジットが足りません」と表示されることがあります。
これはAPIの請求設定（Billing）が有効になっていないか、無料枠を使い切っている場合に発生します。
事前にAnthropic Consoleで$10程度チャージしておかないと、初回の `claude` コマンドすら通りません。

## Step 2: 基本の設定

次に、Pythonの開発環境を整えます。
ここでは、Claude Codeに「環境構築を任せる」という体験をしてみましょう。

```bash
# ターミナルでClaude Codeを起動
claude
```

Claude Codeのプロンプト（TUI）が起動したら、以下のように指示を出します。

「Pythonの仮想環境を作成し、FastAPI、uvicorn、sqlalchemyをインストールしてください。また、プロジェクトのルートに .gitignore を作成し、Pythonの標準的な設定を入れてください」

なぜ自分で `python -m venv .venv` を打たないのか。
それは、Claude Codeに「現在の環境がどうなっているか」を認識させるためです。
Claude Codeは実行したコマンドの結果をすべて記憶し、その後の提案に活かします。
自身でコマンドを打ってしまうと、エージェントがその履歴を追えず、後のデバッグで食い違いが生じる原因になります。

```python
# Claude Codeが生成するであろう requirements.txt の例
fastapi==0.110.0
uvicorn==0.27.1
sqlalchemy==2.0.27
```

指示が終わると、Claude Codeが勝手にコマンドを実行し、ファイルを作成してくれます。
「実行していいですか？」と聞かれるので、`y` を押して進めてください。

## Step 3: 動かしてみる

ここからがCursorとClaude Codeの併用の本領発揮です。
まず、Cursorの `Cmd+I` (Composer) を開き、アプリの骨格を作らせます。

Cursorへの指示：
「SQLiteをデータベースとして使用し、タスク（タイトル、内容、完了フラグ）を管理するFastAPIアプリの minimalist な実装を main.py に書いてください。PydanticモデルとSQLAlchemyのモデルは分離してください」

Cursorがコードを生成したら、保存してターミナル（Claude Code側）に戻ります。
Claude Codeに以下の指示を投げます。

「main.pyの内容を確認して。サーバーを起動して、curlでタスクの作成と取得ができるかテストして。エラーが出たら修正して」

### 期待される出力

```text
Claude: main.pyを読み込みました。
Claude: uvicorn main:app --reload をバックグラウンドで実行します。
Claude: curl -X POST "http://localhost:8000/tasks" -d '{"title": "test", "content": "test"}' を実行。
Claude: ステータスコード200を確認。取得テストも成功しました。
```

自分でブラウザやPostmanを開く必要はありません。
Claude Codeが自らサーバーを立て、エンドポイントを叩き、ログを見て不具合を修正します。
これが「仕事で使える」レベルのAI開発フローです。

## Step 4: 実用レベルにする

単発のAPIが動くだけでは不十分です。
実務では、バリデーション、例外処理、そしてテストコードが必須になります。
この「面倒な作業」こそAIの得意分野です。

Claude Codeに対し、以下の指示を出してコードを堅牢にします。

「現在の main.py に対して、pytest を使ったテストコードを tests/test_main.py に作成して。DBはテスト用のインメモリDB（sqlite:///:memory:）を使うようにモックして。テストを実行し、100%パスするまでコードを修正して」

```python
# Claude Codeが生成するテストコードのイメージ
import pytest
from fastapi.testclient import TestClient
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from main import app, get_db, Base

# テスト用DB設定
SQLALCHEMY_DATABASE_URL = "sqlite:///./test.db"
engine = create_engine(SQLALCHEMY_DATABASE_URL)
TestingSessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

def override_get_db():
    try:
        db = TestingSessionLocal()
        yield db
    finally:
        db.close()

app.dependency_overrides[get_db] = override_get_db

client = TestClient(app)

def test_create_task():
    response = client.post("/tasks/", json={"title": "Test Task", "content": "Description"})
    assert response.status_code == 200
    assert response.json()["title"] == "Test Task"
```

このプロセスで、Claude Codeは「テスト実行→エラー確認→main.pyの修正→再テスト」というループを自律的に回します。
私が以前、複雑な認証ロジックを実装した際、Cursorだけでは何度も手動で修正を繰り返しましたが、Claude Codeを併用したところ、3分間放置している間に12回の修正ループを経て完動するコードが出来上がりました。

仕上げに、Cursorに戻り「全体のリファクタリング」を依頼します。
Cursor（Composer）にて：
「現在のコードベースを読み取って、ディレクトリ構成を app/routers, app/models, app/schemas に分割して整理して。整理後もClaude Codeで作成したテストが通ることを確認して」

GUIを持つCursorの方が、大規模なファイル移動やリネームの可視化に向いています。
このように、**「動くロジックを作るClaude Code」**と**「構造を整えるCursor」**の役割分担が、最も効率的なのです。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| Claude Codeがファイルを読み込めない | ディレクトリ権限の問題 | ターミナルのフルディスクアクセスを確認し、プロジェクトルートで `claude` を実行する |
| APIのRate Limit（429）が出る | 短時間に大量の修正指示を出した | Anthropicのティアを上げるか、少し時間をおく。`.claudeignore` で不要なファイルを無視させる |
| CursorとClaude Codeでコードが競合する | 両方で同時にファイルを編集している | どちらかが作業中は、もう片方の保存（Save）を待つ。基本は片方ずつ操作する |

## 次のステップ

このガイドで、GUI（Cursor）とCLIエージェント（Claude Code）を使い分ける感覚を掴めたはずです。
次のステップとしては、以下の課題に挑戦してみてください。

1. **MCP（Model Context Protocol）の導入:** Claude CodeにローカルのDBやGoogle Searchを連携させ、最新のライブラリ情報を取得しながら開発させる。
2. **CI/CDパイプラインの構築:** Claude Codeに `.github/workflows/test.yml` を書かせ、GitHub Actionsでの自動テスト環境を構築する。
3. **フロントエンド連携:** CursorでReactのUIを作り、そのAPI疎通確認と型定義の同期をClaude Codeに行わせる。

AIコーディングは、もはや「コードを書かせる」段階から「エージェントをマネジメントする」段階に移っています。
道具に使われるのではなく、複数のツールをオーケストレーションする視点を持つことが、エンジニアとしての生存戦略において極めて重要だと私は確信しています。

## よくある質問

### Q1: Cursorだけで十分ではないのですか？

Cursorも進化していますが、ターミナルでのコマンド実行結果をループして解析する能力は、現時点でClaude Codeの方が圧倒的に高いです。特に環境構築や依存関係のトラブル解決において、エージェントが「自分で試して直す」CLI型は非常に強力です。

### Q2: API料金が高額になりそうで怖いです。

Claude Codeには `--max-tokens` 設定や、セッションごとのコスト表示機能があります。まずは小規模な関数単位で任せることから始め、慣れてきたら大きなリファクタリングを任せるようにすれば、月額$20のサブスク以上の価値は余裕で回収できます。

### Q3: どちらのツールをメインにすべきですか？

「コードを書く手」としてはCursor、「デバッグとテストを回す手」としてはClaude Codeを使い分けるのが正解です。Cursorで大まかな指示を出し、動かない部分やテストの自動化をClaude Codeに「丸投げ」するスタイルを試してみてください。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">MacBook Pro M3 Max</strong>
<p style="color:#555;margin:8px 0;font-size:14px">CursorとClaude Codeを同時並行で動かすには64GBメモリが理想的</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%2520Max%252064GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%2520Max%252064GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=MacBook%20Pro%20M3%20Max%2064GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

---

## あわせて読みたい

- [Claude CodeとCursorを併用する最強のAIコーディング環境構築ガイド](/posts/2026-08-19-claude-code-cursor-ai-coding-tutorial/)
- [Claude CodeとCursorを併用した最強のAIコーディング環境構築ガイド](/posts/2026-10-18-claude-code-cursor-ai-coding-workflow-guide/)
- [Claude CodeとCursorを使い分ける最強のAIコーディング環境構築ガイド](/posts/2026-12-04-claude-code-cursor-ai-coding-workflow/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Cursorだけで十分ではないのですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Cursorも進化していますが、ターミナルでのコマンド実行結果をループして解析する能力は、現時点でClaude Codeの方が圧倒的に高いです。特に環境構築や依存関係のトラブル解決において、エージェントが「自分で試して直す」CLI型は非常に強力です。"
      }
    },
    {
      "@type": "Question",
      "name": "API料金が高額になりそうで怖いです。",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Claude Codeには --max-tokens 設定や、セッションごとのコスト表示機能があります。まずは小規模な関数単位で任せることから始め、慣れてきたら大きなリファクタリングを任せるようにすれば、月額$20のサブスク以上の価値は余裕で回収できます。"
      }
    },
    {
      "@type": "Question",
      "name": "どちらのツールをメインにすべきですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "「コードを書く手」としてはCursor、「デバッグとテストを回す手」としてはClaude Codeを使い分けるのが正解です。Cursorで大まかな指示を出し、動かない部分やテストの自動化をClaude Codeに「丸投げ」するスタイルを試してみてください。 {{< rawhtml >}} <div style=\"border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa\"> <p style=\"margin:0 0 4px;font-size:13px;color:#888\">📦 この記事に関連する商品（楽天メインで価格確認）</p> <strong style=\"font-size:16px\">MacBook Pro M3 Max</strong> <p style=\"color:#555;margin:8px 0;font-size:14px\">CursorとClaude Codeを同時並行で動かすには64GBメモリが理想的</p> <div style=\"display:flex;gap:8px;flex-wrap:wrap\"> <a href=\"https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%2520Max%252064GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%2520Max%252064GB%2F\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold\">楽天で価格を見る</a> <a href=\"https://www.amazon.co.jp/s?k=MacBook%20Pro%20M3%20Max%2064GB&tag=negi3939-22\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold\">Amazonでも確認</a> </div> <p style=\"margin:8px 0 0;font-size:11px;color:#aaa\">※アフィリエイトリンクを含みます</p> </div> {{< /rawhtml >}} ---"
      }
    }
  ]
}
</script>

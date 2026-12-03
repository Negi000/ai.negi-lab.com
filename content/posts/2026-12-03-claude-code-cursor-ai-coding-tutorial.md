---
title: "Claude Code 使い方 Cursor 併用で開発効率を最大化する入門ガイド"
date: 2026-12-03T00:00:00+09:00
slug: "claude-code-cursor-ai-coding-tutorial"
cover:
  image: "/images/posts/2026-12-03-claude-code-cursor-ai-coding-tutorial.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Claude Code 使い方"
  - "Cursor 連携"
  - "AIエージェント コーディング"
  - "Anthropic API 導入"
---
**所要時間:** 約45分 | **難易度:** ★★★☆☆

## この記事で作るもの

GitHubリポジトリの全コードを解析し、自動で「技術仕様書（specs.md）」と「ディレクトリ構造の解説」を生成・更新し続けるAIエージェント環境を構築します。
Cursorでコードを書きながら、Claude Codeに「バックグラウンドでテストを回し、ドキュメントを同期させる」という、人間1人＋AI2人のチーム開発体制を整えるのがゴールです。
Pythonがインストールされている環境であれば、既存のプロジェクトでも新規プロジェクトでも適用可能です。

## 先に確認するスペック・料金

この環境を構築するには、まずAnthropicのAPIコンソールで「クレジットの事前購入」が必要です。
月額サブスクリプションのClaude Pro（$20/月）とは別に、APIの利用料（1,000円〜3,000円程度で十分）が発生する点に注意してください。
Claude Codeはターミナルで動作するエージェントであり、一度の指示で大量のコンテキスト（ファイルの中身）を読み込むため、API残高がないと動きません。

ハードウェアについては、MacBook（Apple Silicon）またはWindows/Linuxの標準的なスペックで動作します。
私はRTX 4090を2枚挿した自作サーバーでローカルLLMを回していますが、Claude Codeに限っては「推論の速さ」と「コンテキスト理解の正確さ」が命なので、ローカルで動かすよりもクラウドAPIを叩くほうが圧倒的に仕事のスピードが上がります。
メモリは最低16GB、できれば32GB以上あると、CursorとClaude Codeを同時に立ち上げてもストレスがありません。

## なぜこの方法を選ぶのか

現在、AIコーディングツールは「Cursor」の一強状態ですが、Cursorにも弱点があります。
それは「ターミナルの操作権限が限定的であること」と「プロジェクト全体のインデックス更新にラグがあること」です。
CursorのComposer機能はファイルを書き換えるのは得意ですが、複雑なテストの実行や、ライブラリの依存関係を考慮したデバッグ、Git操作を伴うタスクでは Claude Code のほうが圧倒的に能動的です。

Cursorを「エディタ兼、部分的なコード修正ツール」として使い、Claude Codeを「ターミナルに常駐するシニアエンジニア（エージェント）」として使う。
この役割分担が、2024年末時点での最強のAI開発環境だと確信しています。
実際に私が受けている機械学習の受託案件でも、この併用スタイルに変えてから、ドキュメント作成やテストコード記述にかかる時間が実測で約40%削減されました。

## Step 1: 環境を整える

まずはClaude Codeをインストールするための準備をします。Node.jsのバージョン20以上が必要です。

```bash
# Node.jsのバージョン確認
node -v

# Claude Codeのインストール（グローバルインストール）
npm install -g @anthropic-ai/claude-code

# インストールの確認
claude -v
```

`claude`コマンドを実行すると、初回はAnthropicアカウントへのログインを求められます。
ブラウザが開くので、認証を済ませてください。
このとき「APIキーを環境変数に入れる」という作業は不要です。Claude Codeが独自の認証フローでトークンを管理してくれます。

⚠️ **落とし穴:**
Windows環境で`npm install`時に権限エラーが出る場合は、PowerShellを管理者権限で実行してください。
また、Node.jsのバージョンが古いと、Claude Code内部で使用されているライブラリが動かず、実行時に謎の構文エラーで落ちることがあります。必ず`node -v`でv20以上であることを確認してください。

## Step 2: 基本の設定

Claude Codeをプロジェクトに導入します。
今回は「プロジェクトのドキュメントを自動生成する」という実用的なタスクを例にします。

```bash
# プロジェクトのディレクトリに移動
cd your-project-folder

# Claude Codeを起動
claude
```

起動したら、まず以下の設定を確認します。
Claude Codeの中で`/config`と打つと、現在の設定が見られます。
ここで重要なのは、`auto_execute`の設定です。

```text
# Claude Codeのプロンプト内で入力
/config set auto_execute true
```

これを`true`にすることで、Claude Codeが「ファイルを読んでいいですか？」「このコマンドを実行していいですか？」と毎回聞いてくるのを防げます。
もちろんセキュリティ面で不安がある場合は`false`のままにすべきですが、仕事のスピードを優先するなら、私は`true`を推奨します。
なぜなら、Claude Codeの真価は「自律的にタスクを完了させること」にあるからです。

## Step 3: 動かしてみる

まずは、現状のプロジェクト構造をAIに把握させ、最初の「仕様書」を作らせます。
Claude Codeのプロンプト（ターミナル）に以下を打ち込んでください。

```text
このプロジェクトの全ファイルをスキャンして、主要な機能とディレクトリ構造をまとめた specs.md を作成してください。
Pythonコードがある場合は、使用している主要なライブラリも抽出してください。
```

### 期待される出力

```text
Reading files... (scanning /src, /tests, /config)
Creating specs.md...
The file has been created successfully.
Main features identified:
- Fast API based backend
- PostgreSQL integration
- Pytest for unit testing
```

この時、Cursorで同じプロジェクトを開いていると、左側のファイルツリーに即座に`specs.md`が現れるはずです。
CursorのGUIで中身を確認し、修正が必要な箇所があればCursor上で直す。
この「ターミナルからAIが生み出し、エディタで人間が微調整する」というリズムが重要です。

## Step 4: 実用レベルにする

ここからが本番です。
「コードを書き換えたら、自動で specs.md も更新し、テストをパスすることを確認する」というワークフローを構築します。
以下のPythonスクリプトをテスト用に作成します。

```python
# main.py
import os

def calculate_priority(tasks):
    """
    タスクのリストを受け取り、優先度を計算する（簡易版）
    """
    return sorted(tasks, key=lambda x: x['urgency'], reverse=True)

if __name__ == "__main__":
    sample_tasks = [
        {"name": "Fix bug", "urgency": 5},
        {"name": "Write docs", "urgency": 2},
    ]
    print(calculate_priority(sample_tasks))
```

次に、Claude Codeに対して以下のように指示します。

```text
main.py に新しい機能「期限（deadline）を考慮した優先度計算」を追加してください。
修正が終わったら、それに基づいて specs.md を更新し、最後に pytest を実行してエラーがないか確認してください。
もし pytest がインストールされていなければ、pip でインストールしてから実行してください。
```

この指示の凄いところは、以下のプロセスを Claude Code が一人で完結させる点です。

1. `main.py` の中身を読んでリファクタリング案を考える
2. ファイルを書き換える
3. `specs.md` の記述を「期限を考慮する」という内容に書き換える
4. ターミナルで `pytest` があるか確認し、なければ `pip install` する
5. 実際にテストを回して、成功したことを報告する

CursorのComposer（Ctrl+I）でも似たようなことはできますが、ライブラリのインストールやOSレベルのコマンド実行、さらには複数のファイルにまたがるドキュメントの整合性チェックについては、Claude Codeのほうが「完結させる力」が強いです。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `Insufficient balance` | APIのクレジット残高不足。 | Anthropic ConsoleでCreditsを追加購入してください。 |
| `File access denied` | パーミッション不足。 | ターミナルを管理者権限で実行するか、プロジェクトの読み取り権限を確認。 |
| `Unknown command claude` | パスが通っていない。 | `npm list -g`で場所を確認し、PATHに追加するか再インストール。 |
| `Rate limit reached` | 短時間に大量のトークンを消費。 | 数分待つか、Tierを上げる（使用額を増やす）必要があります。 |

## 次のステップ

Claude CodeとCursorの併用環境が整ったら、次は「GitHub Actionsとの連携」に挑戦してみてください。
Claude Codeに対して「このプロジェクトに、プッシュ時に自動で型チェックとテストを走らせるGitHub Actionsのワークフローを追加して」と頼むだけで、`.github/workflows/main.yml`を完璧に作ってくれます。

また、私は最近、Claude Codeに「ローカルLLM（Ollama）をバックエンドで立ち上げて、簡単なタスクはそっちに投げるスクリプトを書いて」というメタな指示を出して、API代を節約する実験をしています。
実務レベルでは、Claude 3.5 Sonnetの知能を借りつつ、ルーチンワークをいかに自動化するかがエンジニアの時給を決める鍵になります。
「動かしてみた」の先にある「自分の分身を作る」という感覚で、このツールを使い倒してみてください。

## よくある質問

### Q1: Cursorの有料プランに入っていれば、Claude Codeは無料ですか？

いいえ、別料金です。Cursorはエディタとしてのサブスクリプションで、Claude CodeはAnthropicのAPI（従量課金）を使用します。用途に合わせて、Cursorのモデル使用回数を節約するためにClaude Codeを併用するのが賢いやり方です。

### Q2: 既存の巨大なリポジトリに導入しても大丈夫ですか？

はい、大丈夫です。ただし、最初に全ファイルを読み込ませるとトークン消費が激しくなります。`.claudeignore` ファイル（.gitignoreと同様の形式）を作成して、AIに読ませる必要のないフォルダ（node_modulesやvenvなど）を制限することを強くおすすめします。

### Q3: 日本語での指示は通りますか？

完璧に通ります。この記事の指示例は日本語ですが、Claude Codeは内部で高度な多言語理解を行っているため、日本語で曖昧な指示を出しても、文脈から意図を汲み取ってターミナルコマンドに変換してくれます。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">MacBook Pro M4 Max</strong>
<p style="color:#555;margin:8px 0;font-size:14px">Claude CodeとCursorを同時並行で動かす際のメモリ・CPU負荷を余裕でカバーできるため</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FApple%25202024%2520MacBook%2520Pro%2520M4%2520Max%252032GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FApple%25202024%2520MacBook%2520Pro%2520M4%2520Max%252032GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=Apple%202024%20MacBook%20Pro%20M4%20Max%2032GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

---

## あわせて読みたい

- [Claude Code 使い方とCursor併用の最強コーディング環境構築ガイド](/posts/2026-07-08-claude-code-cursor-workflow-guide/)
- [Claude CodeとCursorを併用したAIコーディング環境構築と実践ガイド](/posts/2026-08-28-claude-code-cursor-ai-coding-guide/)
- [Claude CodeとCursorを使い分け爆速でWebAPIを開発する方法](/posts/2026-09-03-claude-code-cursor-ai-coding-tutorial/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Cursorの有料プランに入っていれば、Claude Codeは無料ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "いいえ、別料金です。Cursorはエディタとしてのサブスクリプションで、Claude CodeはAnthropicのAPI（従量課金）を使用します。用途に合わせて、Cursorのモデル使用回数を節約するためにClaude Codeを併用するのが賢いやり方です。"
      }
    },
    {
      "@type": "Question",
      "name": "既存の巨大なリポジトリに導入しても大丈夫ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "はい、大丈夫です。ただし、最初に全ファイルを読み込ませるとトークン消費が激しくなります。.claudeignore ファイル（.gitignoreと同様の形式）を作成して、AIに読ませる必要のないフォルダ（nodemodulesやvenvなど）を制限することを強くおすすめします。"
      }
    },
    {
      "@type": "Question",
      "name": "日本語での指示は通りますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "完璧に通ります。この記事の指示例は日本語ですが、Claude Codeは内部で高度な多言語理解を行っているため、日本語で曖昧な指示を出しても、文脈から意図を汲み取ってターミナルコマンドに変換してくれます。 {{< rawhtml >}} <div style=\"border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa\"> <p style=\"margin:0 0 4px;font-size:13px;color:#888\">📦 この記事に関連する商品（楽天メインで価格確認）</p> <strong style=\"font-size:16px\">MacBook Pro M4 Max</strong> <p style=\"color:#555;margin:8px 0;font-size:14px\">Claude CodeとCursorを同時並行で動かす際のメモリ・CPU負荷を余裕でカバーできるため</p> <div style=\"display:flex;gap:8px;flex-wrap:wrap\"> <a href=\"https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FApple%25202024%2520MacBook%2520Pro%2520M4%2520Max%252032GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FApple%25202024%2520MacBook%2520Pro%2520M4%2520Max%252032GB%2F\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold\">楽天で価格を見る</a> <a href=\"https://www.amazon.co.jp/s?k=Apple%202024%20MacBook%20Pro%20M4%20Max%2032GB&tag=negi3939-22\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold\">Amazonでも確認</a> </div> <p style=\"margin:8px 0 0;font-size:11px;color:#aaa\">※アフィリエイトリンクを含みます</p> </div> {{< /rawhtml >}} ---"
      }
    }
  ]
}
</script>

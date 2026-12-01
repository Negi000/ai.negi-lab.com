---
title: "Claude CodeとCursorを併用した最強AI開発環境の構築方法"
date: 2026-12-01T00:00:00+09:00
slug: "claude-code-cursor-hybrid-workflow-guide"
cover:
  image: "/images/posts/2026-12-01-claude-code-cursor-hybrid-workflow-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Claude Code 使い方"
  - "Cursor 連携"
  - "AI コーディング 効率化"
  - "Anthropic API Python"
---
**所要時間:** 約40分 | **難易度:** ★★★☆☆

## この記事で作るもの

Cursorでコードを書き、Claude Codeでプロジェクト全体の管理とテストを自動化する、ハイブリッド型のAI開発ワークフローを構築します。
最終的に、既存のPythonプロジェクトを読み取って、機能追加からユニットテストの作成、READMEの自動更新までをAIエージェントに一貫して実行させる環境を完成させます。

- 前提知識: Pythonの基本的な読み書きができる、ターミナルの基本操作ができる。
- 必要なもの: Anthropic APIキー（Claude 3.5 Sonnetが使えるもの）、Cursor（Proプラン推奨）、Node.js（v18以上）。

## 先に確認するスペック・料金

AIコーディングを本気で実務に投入するなら、ツールの選定以上に「APIコスト」と「マシンパワー」の現実を知っておく必要があります。

まず料金ですが、Cursor Proの月額$20は「必須の投資」です。
無料枠でも動きますが、Claude 3.5 Sonnetの利用回数制限にすぐ突き当たり、思考が中断されるストレスは開発効率を著しく下げます。
加えて、Claude CodeはAnthropicのAPIを直接叩くため、従量課金が発生します。
実務で1日中Claude Codeをエージェントモードで動かした場合、1日あたり$1〜$5程度のAPI費用を見込んでおきましょう。
1ヶ月で数千円から1万円程度のコストになりますが、SIer時代の私が残業代で稼いでいた時間を考えれば、格安すぎる先行投資です。

ハードウェアについては、今回紹介する手法はAPIベースなので、MacBook Air（M1以降）や一般的なWindowsノートPCで十分に動きます。
ただし、Cursorのインデックス作成や複数のAIエージェントをバックグラウンドで走らせる場合、メモリは最低でも16GB、できれば32GB以上を推奨します。
ローカルLLMを併用しないのであれば、RTX 4090のようなモンスターGPUは必須ではありません。
しかし、大量のファイルを一度に読み込ませる際の「レスポンスの速さ」を追求するなら、ネットワークの安定性が最も重要になります。

## なぜこの方法を選ぶのか

現在、AIコーディングの世界には「Cursor」「Aider」「Cline（旧Claude Dev）」、そして新星の「Claude Code」という選択肢があります。
多くの開発者は「どれか一つ」を選ぼうとしますが、私は「CursorとClaude Codeの併用」が現在のベストプラクティスだと確信しています。

理由は明確で、Cursorは「局所的なコード編集と視覚的な差分確認」に優れ、Claude Codeは「プロジェクト全体の構造把握とコマンドライン連携」に特化しているからです。
CursorのComposer機能は非常に強力ですが、ターミナルの実行結果をフィードバックループに組み込む際、どうしても人間が「コピペ」や「実行ボタンのクリック」を介在させる必要があります。
一方、Claude Codeはターミナルそのものが人格を持ったようなツールであり、テストの実行、エラーログの解析、修正案の適用を全自動で繰り返します。
この「視覚的な直感性」と「自律的な実行力」を組み合わせることで、開発者は「書く」作業から「レビューして承認する」作業へとシフトできます。

## Step 1: 環境を整える

まずは、Claude Codeをシステムにインストールします。
これはAnthropicが公式に提供しているCLIツールで、npm経由で配布されています。

```bash
# Node.jsがインストールされていることを確認
node -v

# Claude Codeをグローバルにインストール
npm install -g @anthropic-ai/claude-code

# インストールが完了したら、初期設定を開始
claude
```

`claude`コマンドを叩くと、ブラウザが開きAnthropicアカウントでの認証を求められます。
ここで注意したいのは、Claude Codeはまだプレビュー版のような立ち位置であり、強力なファイル操作権限を持つ点です。

次に、Cursor側でClaude 3.5 Sonnetが優先的に使われるよう設定します。
Cursorの設定画面（Cmd + Shift + J）から「Models」を開き、`claude-3-5-sonnet`以外のチェックを外してください。
なぜこれをするかというと、複数のモデルが混在すると、AIが生成するコードの作法が微妙に変わり、プロジェクト内に不整合が生じる原因になるからです。

⚠️ **落とし穴:** Node.jsのバージョンが古いと、インストール中に「Unexpected token」系のエラーが出ます。必ずv18以上、できればv20系のLTSを使ってください。私はこれで15分溶かしました。

## Step 2: 基本の設定

Claude Codeをプロジェクトで効果的に動かすために、設定ファイルを微調整します。
プロジェクトのルートディレクトリで以下の操作を行ってください。

```bash
# 権限の承認を求められるので、内容を確認して進める
# 特に git 関連の操作権限は、自動コミット機能を使う場合に重要
claude config set --global theme dark
```

次に、Cursor側の「Rules for AI」（`.cursorrules`）を作成します。
このファイルに「Claude Codeと併用していること」を明記しておくのが、私なりのコツです。

```text: .cursorrules
あなたはプロのPythonエンジニアです。
このプロジェクトでは、CLIツールとしてClaude Codeを併用しています。
- コードの修正はCursorで行い、テストの実行と大規模なリファクタリングはClaude Codeに依頼します。
- 型ヒント（Type Hints）を厳格に適用してください。
- docstringはGoogle Styleで記述してください。
```

なぜわざわざ「Claude Codeを併用している」と書くのか。
それは、Cursorが生成するコードと、Claude Codeが後から修正するコードの「トーン」を合わせるためです。
これをしておかないと、Cursorが書いたコードをClaude Codeが「スタイルが気に入らない」という理由だけで書き換え始め、APIトークンを無駄に消費する無限ループに陥ります。

## Step 3: 動かしてみる

環境が整ったところで、実際にコードを生成させてみましょう。
今回は、指定したディレクトリ内のファイル構成をスキャンし、技術スタックを特定してREADME.mdを自動生成するツールを作ります。

まず、空のプロジェクトディレクトリでCursorを開き、`main.py`を作成します。

```python
# main.py
import os
import sys

def analyze_directory(path):
    """
    指定されたディレクトリの構造を解析し、主要なファイルをリストアップする
    """
    summary = []
    for root, dirs, files in os.walk(path):
        # .gitなどは除外
        dirs[:] = [d for d in dirs if not d.startswith('.')]
        level = root.replace(path, '').count(os.sep)
        indent = ' ' * 4 * (level)
        summary.append(f"{indent}{os.path.basename(root)}/")
        sub_indent = ' ' * 4 * (level + 1)
        for f in files:
            summary.append(f"{sub_indent}{f}")
    return "\n".join(summary)

if __name__ == "__main__":
    target_path = sys.argv[1] if len(sys.argv) > 1 else "."
    print(analyze_directory(target_path))
```

このファイルを保存したら、ターミナルで`claude`を起動します。

```bash
claude
```

Claude Codeのプロンプトが表示されたら、こう入力してください。
「現在あるmain.pyを解析して、ユニットテストコードを`tests/test_main.py`に作成して。作成後、実際にテストを実行して結果を教えて」

### 期待される出力

Claude Codeは自律的に以下のステップを踏みます。
1. `main.py`の内容を読み取る。
2. `tests`ディレクトリを作成する。
3. `pytest`（または標準の`unittest`）を用いたテストコードを書き出す。
4. ターミナルで`pytest`コマンドを実行する。
5. 「1 passed」のような結果を報告する。

もしここでテストが失敗すれば、Claude Codeは勝手に原因を推論し、`main.py`のバグを修正して再度テストを実行してくれます。
この「放置していてもゴールまで進む」感覚こそが、Cursor単体では味わえない体験です。

## Step 4: 実用レベルにする

単なる動作確認で終わらせず、実務で使えるレベルに引き上げます。
次は、このツールに「Claude APIを使ってREADMEを自動生成する機能」を追加させます。
ここでのポイントは、Cursorで「設計図」を書き、Claude Codeに「肉付けと動作確認」をさせる分業体制です。

Cursorのチャット（Cmd + L）で以下のように指示します。
「`main.py`に、解析結果をClaude APIに投げてREADME.mdを生成する機能を追加したい。必要なライブラリのインポートと、`generate_readme`関数のスケルトンを作って」

Cursorがコードの骨組みを作ったら、すかさずターミナルのClaude Codeにバトンタッチします。
「Cursorが作ったスケルトンに、実際のAPIコール処理を実装して。環境変数`ANTHROPIC_API_KEY`を使うようにして、エラーハンドリングもしっかり入れて。完成したら、自分自身のプロジェクトを解析してREADME.mdを出力してみて」

```python
# 実用的な追加コードの例（Claude Codeが生成するイメージ）
import anthropic

def generate_readme(analysis_text):
    client = anthropic.Anthropic(api_key=os.environ.get("ANTHROPIC_API_KEY"))
    prompt = f"以下のディレクトリ構造を解析し、適切なREADME.mdを作成してください:\n\n{analysis_text}"

    # 実際に応答を取得する処理
    message = client.messages.create(
        model="claude-3-5-sonnet-20241022",
        max_tokens=2000,
        messages=[{"role": "user", "content": prompt}]
    )
    return message.content[0].text
```

このように、**「人間がCursorで意思決定し、Claude Codeが現場仕事（実装・テスト・実行）を完遂する」**という流れを作ります。
自分でコードを書く時間は激減し、あなたは「AIの書いたコードが要件を満たしているか」を確認する監督官になります。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `claude: command not found` | npmのパスが通っていない | `export PATH=$PATH:$(npm prefix -g)/bin` をシェル設定に追加 |
| `Permission denied` | Claude Codeがファイル操作を拒否された | `claude` 起動時の権限プロンプトで `y` を選択し、必要なら `sudo` は避けて権限設定を見直す |
| APIのQuota超過 | 短時間にリクエストを送りすぎた | Claude Codeの `--verbose` フラグでトークン消費量を確認し、不要なファイルは `.gitignore` で読み込み対象から外す |

## 次のステップ

この「Cursor × Claude Code」の連携に慣れてきたら、次は「MCP (Model Context Protocol)」の導入に挑戦してください。
MCPを使えば、Claude CodeからGoogle検索を行わせたり、データベースの内容を直接読み取らせたりすることが可能になります。

例えば、「最新のライブラリの仕様を検索し、それに基づいてプロジェクト全体をアップデートする」といった、より高度な自動化が視野に入ります。
AIコーディングは「1つのツールを使いこなす」フェーズから、「複数のエージェントをどう指揮するか」というオーケストレーションのフェーズに入りました。
まずは今日の環境で、面倒な「テストコード作成」と「ドキュメント整備」をすべてAIに投げるところから始めてみてください。
一度この快適さを知ると、手動でコードを書いていた時代にはもう戻れません。

## よくある質問

### Q1: Claude Codeを使うとAPI料金が跳ね上がりそうで怖いです。

無計画に使うと確かに高くなります。対策として、`.gitignore` を適切に設定し、AIに読み込ませる必要のないビルドファイルやログファイルを除外してください。また、`claude` のセッションをこまめに切り上げるのも有効です。

### Q2: CursorのComposer機能だけで十分ではないでしょうか？

小規模な修正ならCursorだけで十分です。しかし、複数ファイルにまたがるリファクタリングや、外部コマンド（linterやtest）の結果を何度も反映させる必要がある場面では、ターミナル直結のClaude Codeの方が圧倒的にスムーズです。

### Q3: 会社で使う場合、セキュリティが心配です。

AnthropicのAPIは、商用利用の場合、入力データがモデルの学習に使われないことが規約で定められています。ただし、プロンプトに機密情報を含めないよう、環境変数の扱いや入力内容には十分注意を払う必要があります。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">MacBook Pro M3 Max</strong>
<p style="color:#555;margin:8px 0;font-size:14px">複数のAIエージェントとIDEを並行稼働させるには32GB以上のメモリが快適</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%2520Max%252032GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%2520Max%252032GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=MacBook%20Pro%20M3%20Max%2032GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

---

## あわせて読みたい

- [Claude CodeとCursorを併用して爆速でWebアプリを開発する方法](/posts/2026-08-18-claude-code-cursor-hybrid-coding-guide/)
- [Claude CodeとCursorを併用！爆速AIコーディング環境構築ガイド](/posts/2026-07-11-claude-code-cursor-hybrid-workflow-guide/)
- [Claude CodeとCursorを併用する最強のAIコーディング環境構築ガイド](/posts/2026-10-26-claude-code-cursor-hybrid-workflow-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Claude Codeを使うとAPI料金が跳ね上がりそうで怖いです。",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "無計画に使うと確かに高くなります。対策として、.gitignore を適切に設定し、AIに読み込ませる必要のないビルドファイルやログファイルを除外してください。また、claude のセッションをこまめに切り上げるのも有効です。"
      }
    },
    {
      "@type": "Question",
      "name": "CursorのComposer機能だけで十分ではないでしょうか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "小規模な修正ならCursorだけで十分です。しかし、複数ファイルにまたがるリファクタリングや、外部コマンド（linterやtest）の結果を何度も反映させる必要がある場面では、ターミナル直結のClaude Codeの方が圧倒的にスムーズです。"
      }
    },
    {
      "@type": "Question",
      "name": "会社で使う場合、セキュリティが心配です。",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "AnthropicのAPIは、商用利用の場合、入力データがモデルの学習に使われないことが規約で定められています。ただし、プロンプトに機密情報を含めないよう、環境変数の扱いや入力内容には十分注意を払う必要があります。 {{< rawhtml >}} <div style=\"border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa\"> <p style=\"margin:0 0 4px;font-size:13px;color:#888\">📦 この記事に関連する商品（楽天メインで価格確認）</p> <strong style=\"font-size:16px\">MacBook Pro M3 Max</strong> <p style=\"color:#555;margin:8px 0;font-size:14px\">複数のAIエージェントとIDEを並行稼働させるには32GB以上のメモリが快適</p> <div style=\"display:flex;gap:8px;flex-wrap:wrap\"> <a href=\"https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%2520Max%252032GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%2520Max%252032GB%2F\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold\">楽天で価格を見る</a> <a href=\"https://www.amazon.co.jp/s?k=MacBook%20Pro%20M3%20Max%2032GB&tag=negi3939-22\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold\">Amazonでも確認</a> </div> <p style=\"margin:8px 0 0;font-size:11px;color:#aaa\">※アフィリエイトリンクを含みます</p> </div> {{< /rawhtml >}} ---"
      }
    }
  ]
}
</script>

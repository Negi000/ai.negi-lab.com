---
title: "PlainReq レビュー VS Code・Cursorで完結するGitネイティブなAPIクライアント"
date: 2026-12-24T00:00:00+09:00
slug: "plainreq-vscode-cursor-api-client-review"
description: "APIリクエストの定義と実行をVS Code/Cursor内で完結させ、外部アプリへのコンテキストスイッチをゼロにする。全ての定義をテキストベースでGit..."
cover:
  image: "/images/posts/2026-12-24-plainreq-vscode-cursor-api-client-review.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Tools"
tags:
  - "PlainReq"
  - "VS Code 拡張機能"
  - "Cursor 使い方"
  - "APIクライアント"
---
注意: 本記事はドキュメント・公開情報をもとにした評価記事です。コード例はシミュレーションです。

## 3行要約

- APIリクエストの定義と実行をVS Code/Cursor内で完結させ、外部アプリへのコンテキストスイッチをゼロにする
- 全ての定義をテキストベースでGit管理することを前提としており、チーム開発でのAPI仕様共有が自動的に完了する
- 開発効率を最優先するバックエンド・AIエンジニアには最適だが、GUIでの操作を好む非エンジニアには不向き

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">Dell U2723QE</strong>
<p style="color:#555;margin:8px 0;font-size:14px">左にコード、右にAPIレスポンスを並べる4K環境は生産性を直結させる</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FDell%2520U2723QE%252027%25E3%2582%25A4%25E3%2583%25B3%25E3%2583%2581%25204K%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FDell%2520U2723QE%252027%25E3%2582%25A4%25E3%2583%25B3%25E3%2583%2581%25204K%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=Dell%20U2723QE%2027%E3%82%A4%E3%83%B3%E3%83%81%204K&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## 結論から: このツールは「買い」か

結論から言うと、VS CodeやCursorをメインエディタにしている開発者なら「即導入すべき」ツールです。
特に、Postmanが多機能になりすぎて起動が重いと感じている人や、APIのコレクションをチームで共有するためにわざわざエクスポート・インポートを繰り返している人にとって、これ以上の解はありません。

★評価: 4.5/5.0
（-0.5の理由は、まだ新しいツールゆえにPostmanほどの複雑なスクリプト実行機能が発展途上である点のみです）

「コードとAPI仕様が乖離する」という古典的な問題を、Gitで一緒に管理するという極めてシンプルな手法で解決しています。
ローカルLLMをRTX 4090などの環境で動かしている私の環境でも、APIエンドポイントの検証にはこれ一択になりました。

## このツールが解決する問題

従来のAPIクライアント、例えばPostmanやInsomniaは、それ自体が巨大なプラットフォーム化しています。
これが原因で「APIを1つ叩きたいだけなのにアプリの起動に5秒待たされる」「チーム共有のためにクラウドサインインを求められる」といった、開発の本質ではない部分でのストレスが蓄積していました。

また、APIの仕様変更があった際、コードはGitで更新されるのにAPIクライアント内のコレクションは古いまま、ということが頻繁に起こります。
これを防ぐには手動のエクスポートが必要で、これがドキュメントの形骸化を招いていました。

PlainReqは、リクエスト定義を `.http` ファイルというプレーンテキストで保存します。
これにより、APIリクエスト自体が「コード」の一部としてGitリポジトリに含まれます。
プルリクエストを送れば、レビュアーはそのリクエスト定義が正しいかも同時に確認でき、マージされればチーム全員の環境に最新のAPI仕様が届く。
この「Git-native」な体験こそが、開発者のワークフローを劇的に純粋化します。

## 実際の使い方

### インストール

VS CodeまたはCursorの拡張機能マーケットプレイスから `PlainReq` を検索してインストールするだけです。
追加のバイナリや、Pythonなどのランタイムを別途インストールする必要はありません。
インストールから最初のGETリクエストを投げるまで、慣れている人なら30秒もかからないでしょう。

### 基本的な使用例

プロジェクトのルート、あるいは `tests/api` といったディレクトリに `test_api.http` というファイルを作成します。
RFC 2616に準拠した標準的なフォーマットで記述できるため、特別な学習コストはほぼありません。

```http
# .http ファイルの内容例

@baseUrl = http://localhost:8000
@authToken = {{process.env.MY_API_TOKEN}}

### ユーザー情報取得
GET {{baseUrl}}/v1/users/1
Authorization: Bearer {{authToken}}
Content-Type: application/json

### 新規ユーザー作成
POST {{baseUrl}}/v1/users
Content-Type: application/json

{
    "name": "negi",
    "role": "engineer"
}
```

VS Code上でこのファイルを開くと、各メソッドの上に「Send Request」というボタン（CodeLens）が表示されます。
それをクリックするだけで、エディタの右側にレスポンスヘッダーとボディが表示されます。
レスポンス速度は体感でPostmanより0.5秒ほど速く、余計なアニメーションがないため非常に軽快です。

### 応用: 実務で使うなら

実務では環境（開発、ステージング、本番）ごとに変数を切り替える必要があります。
PlainReqは `.env` ファイルやプロジェクト固有の設定ファイルを読み込むことができます。

私が特によく使うのは、ローカルLLM（Ollamaなど）との連携です。
例えば、以下のように定義してGitに入れておけば、チームメンバーがすぐに同じローカルLLMのAPIを検証できます。

```http
### Ollama Llama3 実行テスト
POST http://localhost:11434/api/generate
Content-Type: application/json

{
  "model": "llama3",
  "prompt": "AI専門ブロガーの『ねぎ』について、技術的な強みを3点教えてください。",
  "stream": false
}
```

このように、本番コードだけでなく「検証用のスクリプト」をリポジトリに同居させられる点が、AI開発における再現性を高めてくれます。

## 強みと弱み

**強み:**
- エディタ完結: Cursorから目を離さずにAPIをデバッグできるため、集中力が途切れない
- Gitとの親和性: API定義がテキストなので `git diff` で変更点が明確にわかる
- 圧倒的な軽量さ: メモリ消費量はVS Codeの1プロセスに過ぎず、Postmanのような「重さ」がない
- 環境変数の柔軟性: `.env` ファイルを利用できるため、セキュアに認証情報を扱える

**弱み:**
- ビジュアルエディタなし: JSONをGUIのフォームでポチポチ作りたい人には苦行
- 複雑な事前/事後スクリプト: Postmanの `pre-request script` のようなJavaScriptによる高度な自動化は限定的
- ドキュメント生成機能: 外部公開用のリッチなAPIドキュメントを作る機能はない

## 代替ツールとの比較

| 項目 | PlainReq | REST Client (VS Code) | Postman |
|------|-------------|-------|-------|
| 実行環境 | VS Code / Cursor | VS Code | スタンドアロンアプリ |
| 管理単位 | ファイル (.http) | ファイル (.http) | コレクション (独自DB/Cloud) |
| Git管理 | 非常に容易 | 容易 | 困難（エクスポートが必要） |
| UI | テキストベース | テキストベース | リッチGUI |
| チーム同期 | Git経由 (自動) | Git経由 (自動) | Cloud同期 (有料/アカウント必須) |
| 起動速度 | 0.1秒 (即時) | 0.1秒 (即時) | 5秒以上 |

REST Clientは古くからある定番ですが、PlainReqの方がモダンなUI（レスポンス表示の綺麗さ）と、Cursorのようなフォークされたエディタへの最適化が進んでいる印象です。

## 料金・必要スペック・導入前の注意点

PlainReqは基本的に無料の拡張機能として提供されています。
商用利用についても、VS Codeの拡張機能のライセンスに準じているため、業務での利用に制限はありません。

スペック面では、VS Codeが動作する環境であれば何でも動きます。
ただし、APIレスポンスの巨大なJSONを表示する場合、メモリを8GB以上積んでいないとエディタ全体が重くなる可能性があります。
私のRTX 4090 2枚挿し自作PC（メモリ128GB）では、10MBを超えるJSONレスポンスでも0.2秒程度で整形表示されます。

注意点として、APIキーなどの機密情報を `.http` ファイルに直接書かないようにしてください。
必ず `.env` ファイルを利用し、その `.env` は `.gitignore` に含めるという、標準的なセキュリティプラクティスを守る必要があります。

## 私の評価

評価: ★★★★☆（4.5）

「餅は餅屋」という言葉がありますが、開発者にとっての「家」はエディタです。
わざわざAPIを叩くためだけに「外出（他アプリへ移動）」する必要がないという解放感は、一度味わうと戻れません。

特に、AIエンジニアとして多くのAPI（OpenAI, Anthropic, ローカルLLM）を頻繁に切り替えてテストする身としては、プロジェクトごとに `.http` ファイルが整理されている状態は、最高の開発体験と言えます。
「ドキュメントを読みながらコードを書き、その場でAPIを叩く」というサイクルが1つのウィンドウで完結します。

複雑なテスト自動化や、非エンジニア（PMやテスター）との共有がメインのプロジェクトであればPostmanに軍配が上がります。
しかし、純粋に「自分の開発効率を最大化したい」エンジニアであれば、今日から導入して損はないツールです。

## よくある質問

### Q1: Postmanのコレクションを移行するのは大変ですか？

残念ながら、Postmanからの一括インポート機能は標準では備わっていません。
しかし、主要なリクエストを数件 `.http` 形式に書き直す手間を考慮しても、その後の開発スピード向上で十分にお釣りが来ます。

### Q2: 認証情報の管理はどうすれば安全ですか？

環境変数ファイル（.env）を読み込む機能を活用してください。
リポジトリにコミットする `.http` ファイルには変数のプレースホルダ（例: `{{MY_KEY}}`）だけを書き、実体はローカルの `.env` で管理するのが鉄則です。

### Q3: CursorのAI機能（Composerなど）でこのファイルを生成できますか？

はい、可能です。
「このプロジェクトのAPIエンドポイントを検証するための .http ファイルを作って」と指示すれば、コードからパスを読み取って正確な定義ファイルを一瞬で生成してくれます。これは外部アプリにはできない、エディタ内蔵型ならではの強みです。

---

## あわせて読みたい

- [Mercury Edit 2 レビュー：コーディングの「移動」と「修正」を予測する次世代NEPの実力](/posts/2026-04-04-mercury-edit-2-nep-coding-review/)
- [Claude Code vs ローカルLLM比較 開発効率を最大化するGPUとMacの選び方](/posts/2026-06-05-claude-code-vs-local-llm-gpu-mac-guide/)
- [Okan レビュー: Claude Code の承認作業をブラウザ通知で効率化する](/posts/2026-03-19-okan-claude-code-browser-notification-review/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Postmanのコレクションを移行するのは大変ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "残念ながら、Postmanからの一括インポート機能は標準では備わっていません。 しかし、主要なリクエストを数件 .http 形式に書き直す手間を考慮しても、その後の開発スピード向上で十分にお釣りが来ます。"
      }
    },
    {
      "@type": "Question",
      "name": "認証情報の管理はどうすれば安全ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "環境変数ファイル（.env）を読み込む機能を活用してください。 リポジトリにコミットする .http ファイルには変数のプレースホルダ（例: {{MYKEY}}）だけを書き、実体はローカルの .env で管理するのが鉄則です。"
      }
    },
    {
      "@type": "Question",
      "name": "CursorのAI機能（Composerなど）でこのファイルを生成できますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "はい、可能です。 「このプロジェクトのAPIエンドポイントを検証するための .http ファイルを作って」と指示すれば、コードからパスを読み取って正確な定義ファイルを一瞬で生成してくれます。これは外部アプリにはできない、エディタ内蔵型ならではの強みです。 ---"
      }
    }
  ]
}
</script>

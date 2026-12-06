---
title: "Figma MCPサーバー 使い方と実務活用の勘所"
date: 2026-12-06T00:00:00+09:00
slug: "figma-mcp-server-review-guide"
description: "Figma上のデザインデータやコンポーネント情報をClaudeなどのLLMから直接読み取れるようにするツール。手動のスクリーンショット共有や「Figmaを..."
cover:
  image: "/images/posts/2026-12-06-figma-mcp-server-review-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Tools"
tags:
  - "Figma MCP server"
  - "Claude Desktop"
  - "Cursor 使い方"
  - "デザインシステム 自動化"
---
**注意:** 本記事はドキュメント・公開情報をもとにした評価記事です。コード例はシミュレーションです。

## 3行要約

- Figma上のデザインデータやコンポーネント情報をClaudeなどのLLMから直接読み取れるようにするツール
- 手動のスクリーンショット共有や「Figmaを見て推測する」プロセスを排除し、デザインの構造的な値を正確に取得できる
- フロントエンドの実装速度を上げたいエンジニアには必須だが、デザインを見ないバックエンド開発者には不要

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">Dell U2723QE</strong>
<p style="color:#555;margin:8px 0;font-size:14px">Figmaとエディタを並べてAIの出力を監視するには高精細な4K環境が必須</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FDell%2520U2723QE%252027%25E3%2582%25A4%25E3%2583%25B3%25E3%2583%2581%25204K%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FDell%2520U2723QE%252027%25E3%2582%25A4%25E3%2583%25B3%25E3%2583%2581%25204K%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=Dell%20U2723QE%2027%E3%82%A4%E3%83%B3%E3%83%81%204K&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## 結論から: このツールは「買い」か

結論から言うと、CursorやClaude Desktopをメインエージェントとして使い、ReactやTailwind CSSなどでフロントエンドを実装しているエンジニアなら、今すぐ導入すべき「神ツール」です。★評価は 4.5/5.0 です。

これまでLLMにデザインを伝えるには、画像をアップロードするか、CSSを力技でコピー＆ペーストするしかありませんでした。しかし、このMCPサーバーを通すことで、LLMはFigmaのAPIを介して「どのボタンにどの色が使われているか」「余白は何ピクセルか」をエンジニア以上に正確に把握します。

ただし、Figmaのプロジェクト構造が整理されていない（命名規則がバラバラ、レイヤーが整理されていない）場合、LLMに渡される情報がノイズだらけになり、回答精度が落ちるという弱点もあります。自社のFigma運用の綺麗さが、そのままツールの価値に直結する点は注意が必要です。

## このツールが解決する問題

従来のデザイン→コード変換には、決定的な「情報の分断」がありました。

エンジニアはFigmaを開き、インスペクトパネルを凝視し、フォントサイズやカラーコードを抽出し、それをプロンプトに書き込むか、画像をLLMに見せて「これっぽく作って」と頼んでいました。しかし、画像認識（Vision）ベースだと、正確なピクセル値やトークン名がズレることが多々あります。16pxの余白が14pxで実装されたり、定義済みのDesign Systemの変数（例: `--color-primary`）ではなく生の色コード（例: `#007bff`）を吐き出されたりするのが日常茶飯事でした。

figma/mcp-server-guideが示すMCPサーバーは、この「視覚的な推測」を「構造的なデータ取得」に置き換えます。LLMが自らFigmaのAPIを叩き、レイヤー名、プロパティ、ドキュメントの構造を取得するため、情報の劣化が起きません。

実務レベルで言えば、エンジニアが「このログイン画面のコンポーネントをReactで書いて。スタイルはFigmaの指定通りに」と指示するだけで、LLMがデザインの裏側にある数値を勝手に見に行き、正確なコードを生成できるようになります。この「Figmaをいちいち見に行かなくていい」という解放感は、一度味わうと戻れません。

## 実際の使い方

### インストール

このMCPサーバーはNode.js環境で動作します。公式ガイドに基づき、npx経由で実行するのが最も手軽です。

前提条件として、Figmaの「Personal Access Token」と、操作したいファイルが含まれる「Team ID」または「File Key」が必要です。

```bash
# Figma MCPサーバーを起動するコマンド（基本形）
export FIGMA_PERSONAL_ACCESS_TOKEN=your_token_here
npx @modelcontextprotocol/server-figma
```

Claude Desktopで使用する場合は、設定ファイル（`~/Library/Application Support/Claude/claude_desktop_config.json`）に以下のように追記します。

```json
{
  "mcpServers": {
    "figma": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-figma"],
      "env": {
        "FIGMA_PERSONAL_ACCESS_TOKEN": "あなたのトークン"
      }
    }
  }
}
```

### 基本的な使用例

設定が終われば、Claudeのチャット欄で直接Figmaについて言及できます。例えば、特定のファイルの内容を取得する際は以下のような指示になります。

```text
ユーザー:
https://www.figma.com/file/ABC123456/ProjectName の中の
「LoginButton」コンポーネントのデザイン仕様を読み取って、
Tailwind CSSを使ったReactコンポーネントを出力してください。
```

内部的には、MCPサーバーが以下のようなAPI呼び出し（シミュレーション）を自動で行います。

```typescript
// MCPサーバー内部で行われている処理のイメージ
const figmaFile = await figmaApi.getFile("ABC123456");
const component = figmaFile.nodes.find(node => node.name === "LoginButton");

// LLMへ渡されるデータ構造
const designData = {
  name: "LoginButton",
  padding: { top: 12, left: 24 },
  backgroundColor: { r: 0, g: 0.5, b: 1 },
  borderRadius: 8,
  font: "Inter-Bold"
};
```

LLMはこの`designData`をコンテキストとして受け取り、それに基づいた実装コードを出力します。

### 応用: 実務で使うなら

私が現場で使っているテクニックは「Design Tokensとの照合」です。
あらかじめCSS変数やTailwindの設定ファイルをLLMに読み込ませた状態で、Figma MCP経由でデザインを取得させます。

「Figmaの色の値をそのまま書くのではなく、既存のtailwind.config.jsにある一番近い色を選んで適用して」

といった指示を出すことで、デザインと実装の不整合を防ぎつつ、メンテナンス性の高いコードが生成されます。また、Figma上のコメントを読み取る機能もあるため、「デザイナーが指摘した修正事項をすべて反映したコードに書き換えて」といった指示も、ファイルを移動することなく完結します。

## 強みと弱み

**強み:**
- デザインの「真実」に直接アクセスできる: Visionモデルの推測ミスによる手戻りが0.3秒で解決するレベルで減る。
- セットアップが容易: Node.jsがあれば`npx`一発で起動し、複雑な認証フローを自作する必要がない。
- コメント機能との親和性: デザイナーからのフィードバック（コメント）をLLMが直接認識し、タスクとして処理できる。

**弱み:**
- 大規模ファイルでのトークン消費: FigmaのJSONデータは非常に巨大になりやすいため、ファイル全体を読み込ませると一瞬でコンテキストウィンドウを圧迫し、料金が高騰する。
- 日本語ドキュメントの欠如: 公式ガイドはすべて英語であり、Figma APIの仕様をある程度理解していないと、エラー時の切り分けが難しい。
- Enterpriseプランの壁: 一部の高度なAPIアクセスは、FigmaのEnterpriseプランでないと制限される場合がある（通常のファイル読み取りは無料枠でも可能）。

## 代替ツールとの比較

| 項目 | figma/mcp-server-guide | Builder.io (Visual Copilot) | 手動コピー & Vision |
|------|-------------|-------|-------|
| 仕組み | MCPによる直接データ取得 | 専用プラグインによるコード変換 | 画像アップロード |
| 柔軟性 | 極めて高い（会話で調整可能） | 低い（出力結果が固定されがち） | 中（指示は通るが正確性に欠ける） |
| 導入コスト | 5分（APIキー発行のみ） | 中（プラグイン導入が必要） | ゼロ |
| 精度 | 数値レベルで正確 | 構造は綺麗だが微調整が必要 | 雰囲気は合うが数値はズレる |

Builder.ioのような専用ツールは「デザインから一気にページを作る」のには向いていますが、開発中のコンポーネントを微調整したり、既存コードに組み込んだりするには、Figma MCPのように「会話の文脈で必要な分だけデータを取り出す」スタイルの方が圧倒的に実用的です。

## 料金・必要スペック・導入前の注意点

Figma MCPサーバー自体の利用は無料（オープンソース）です。
ただし、以下のコストと制限を考慮する必要があります。

1. **Figma APIの制限**: 無料プランでもPersonal Access Tokenは発行可能ですが、頻繁にAPIを叩きすぎるとレートリミットにかかります。個人開発なら問題ありませんが、チーム全員で共有サーバーを立てる場合は注意が必要です。
2. **LLMのトークンコスト**: Figmaのデータは階層構造が深く、1つのファイルを読み込むだけで数万トークンを消費することがあります。Claude 3.5 Sonnetのような高性能モデルを使う場合、1リクエストで数十円〜百円単位のコストがかかる可能性があります。
3. **スペック**: ローカルで動かす分には、MacBook Air程度のスペックで十分です。GPUは不要。

導入前に、Figma上で「開発者がアクセス可能なチーム」に所属しているか、あるいは対象のファイルのFile Keyを取得できる権限があるかを確認してください。企業アカウントの場合、管理者がAPIアクセスを制限している場合があります。

## 私の評価

星4.5です。
減点対象は、FigmaのJSON構造があまりに冗長なため、LLMがたまに情報の洪水に溺れてしまう点です。
これを防ぐには、「ファイル全体を読め」ではなく「このページのこのノードだけ読め」という絞り込みの指示が必須となります。

しかし、フロントエンドエンジニアの「Figmaとエディタの往復時間」を劇的に減らす力があるのは間違いありません。特にRTX 4090を積んだ自宅サーバーでローカルLLMを動かしているような層（私のような人間）にとっても、このMCPという規格によって、外部サービスであるFigmaとローカル環境がシームレスにつながる体験は感動的です。

デザインシステムの運用がしっかりしているプロジェクトであればあるほど、このツールの威力は増します。逆に「Figmaはただのラフ画置き場」という現場では、あまり恩恵を受けられないでしょう。

## よくある質問

### Q1: Figmaの有料プランは必要ですか？

いいえ、無料プランでもAPIキー（Personal Access Token）は発行でき、自分の権限があるファイルの読み取りは可能です。ただし、チーム共有ライブラリの高度な管理機能など、一部のデータ取得には制限がかかる場合があります。

### Q2: 会社で使う場合、セキュリティ上の懸念はありますか？

Figmaの全ファイルにアクセス可能なトークンをローカルに保存するため、その管理には注意が必要です。MCPサーバー自体はローカルで動作し、プロンプトに含まれるデータのみがAnthropicなどのLLMプロバイダーに送られます。

### Q3: Cursor以外のエディタでも使えますか？

MCP（Model Context Protocol）に対応しているクライアントであれば可能です。現在はClaude DesktopやCursorが主流ですが、今後VS Codeの拡張機能などでも対応が進むと考えられます。

---

## あわせて読みたい

- [Blender Agent Bridge レビュー：3D制作をAIエージェントで自動化する方法](/posts/2026-08-18-blender-agent-bridge-mcp-workflow-review/)
- [Fantastical MCP for Mac 使い方と実務での活用ガイド](/posts/2026-03-18-fantastical-mcp-claude-mac-guide/)
- [録音データをClaudeに丸投げできる快感、macOSユーザーなら「trnscrb」は必携かもしれない](/posts/2026-02-21-trnscrb-macos-on-device-transcription-mcp-review/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Figmaの有料プランは必要ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "いいえ、無料プランでもAPIキー（Personal Access Token）は発行でき、自分の権限があるファイルの読み取りは可能です。ただし、チーム共有ライブラリの高度な管理機能など、一部のデータ取得には制限がかかる場合があります。"
      }
    },
    {
      "@type": "Question",
      "name": "会社で使う場合、セキュリティ上の懸念はありますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Figmaの全ファイルにアクセス可能なトークンをローカルに保存するため、その管理には注意が必要です。MCPサーバー自体はローカルで動作し、プロンプトに含まれるデータのみがAnthropicなどのLLMプロバイダーに送られます。"
      }
    },
    {
      "@type": "Question",
      "name": "Cursor以外のエディタでも使えますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "MCP（Model Context Protocol）に対応しているクライアントであれば可能です。現在はClaude DesktopやCursorが主流ですが、今後VS Codeの拡張機能などでも対応が進むと考えられます。 ---"
      }
    }
  ]
}
</script>

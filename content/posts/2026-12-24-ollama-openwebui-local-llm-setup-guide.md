---
title: "OllamaとOpen WebUIでプライバシー重視のローカルLLM環境を構築する方法"
date: 2026-12-24T00:00:00+09:00
slug: "ollama-openwebui-local-llm-setup-guide"
cover:
  image: "/images/posts/2026-12-24-ollama-openwebui-local-llm-setup-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Ollama 使い方"
  - "Open WebUI 環境構築"
  - "Llama 3.1 日本語"
  - "ローカルLLM RAG"
---
**所要時間:** 約30分 | **難易度:** ★★☆☆☆

## この記事で作るもの

- 外部APIにデータを一切送らず、完全にオフラインで動作するChatGPTライクな対話環境を構築します。
- Ollamaをバックエンドに、Open WebUIをフロントエンドに採用し、ブラウザから快適に最新のLLM（Llama 3.1やGemma 2など）を操作できるようにします。
- 自分のPC内に保存したPDFやテキストファイルを読み込ませて回答させる「ローカルRAG」の土台までを完成させます。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">NVIDIA RTX 4060 Ti 16GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">VRAM 16GBでこの価格はローカルLLM入門において最もコスパが良い選択肢</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

前提知識として、ターミナル（コマンドプロンプト）での簡単なコマンド入力と、Dockerの基本的な使い方がわかればスムーズに進められます。

## 先に確認するスペック・料金

ローカルLLMを動かす上で、最も重要なのは「VRAM（ビデオメモリ）」の容量です。
結論から言うと、8GBあればLlama 3.1 8Bクラスが快適に動き、12GBあれば実用レベル、16GB以上あれば複数のモデルを切り替えてもストレスがありません。
私がメインで使っているRTX 4090 24GBであれば、70Bクラスの巨大なモデルも量子化（圧縮）版なら実用的な速度で動作します。

逆にCPUだけで動かそうとすると、1秒間に1文字出るかどうかの「紙芝居」状態になり、実務には耐えません。
Apple Silicon搭載のMac（M1/M2/M3/M4）の場合は、メインメモリがVRAMとして共有されるため、16GB以上のメモリを積んでいることが最低条件です。

料金に関しては、ハードウェアさえあれば完全に無料です。
API料金（トークン課金）を気にせず、10万文字の文書を100回要約させても電気代以外はかかりません。
この「心理的コストの低さ」こそが、ローカルLLM最大の実務的メリットだと私は確信しています。

## なぜこの方法を選ぶのか

ローカルLLMを動かすツールは、LM StudioやGPT4Allなど他にも多く存在します。
それでも私がOllamaとOpen WebUIの組み合わせを勧める理由は、拡張性と「チーム共有」のしやすさにあります。

Ollamaは非常に軽量なバイナリで動作し、バックエンドとしてAPIを自動で立ててくれるため、他のアプリ（CursorやDifyなど）との連携が極めて容易です。
そこにOpen WebUIを組み合わせることで、ChatGPTと遜色ない洗練されたインターフェースが得られます。

Open WebUIは単なるチャット画面ではなく、RAG（ドキュメント読み込み）、画像生成、マルチユーザー管理、さらにはWeb検索連携まで標準で備えています。
一度Dockerで立ててしまえば、社内の共有サーバーや自宅のNASで動かし、家族やチームで一つのGPUを使い回すといった運用も可能になります。
これほど多機能で、なおかつセットアップが簡単な構成は他にありません。

## Step 1: 環境を整える

まずはバックエンドとなるOllamaをインストールします。

```bash
# macOS / Linux の場合
curl -fsSL https://ollama.com/install.sh | sh

# Windows の場合
# 公式サイト (https://ollama.com/) からインストーラーをダウンロードして実行
```

インストールが完了したら、正常に動作するかターミナルで以下のコマンドを叩いてください。

```bash
ollama --version
```

バージョンが表示されれば成功です。
次に、世界で最も使われているオープンモデルの一つである「Llama 3.1」をダウンロードしてみましょう。

```bash
ollama pull llama3.1
```

Ollamaはモデルの重みを自動的に管理し、最適な量子化（4-bitなど）を施した状態で取得してくれます。
Llama 3.1 8Bモデルであれば約4.7GBのディスク容量を消費します。
なぜこのモデルを推奨するかというと、日本語の理解力と推論能力のバランスが現在最も優れているからです。

⚠️ **落とし穴:**
Windows環境で、OllamaがGPUを認識してくれないことがあります。
タスクマネージャーの「パフォーマンス」タブでGPUの「専用ビデオメモリ」が使われているか確認してください。
認識されない場合は、NVIDIAのドライバーを最新にするか、WSL2（Windows Subsystem for Linux）上で実行することを検討してください。

## Step 2: Open WebUIの導入

次に、ブラウザから操作するためのUI「Open WebUI」をDockerで起動します。
Dockerを使う理由は、Pythonのライブラリ競合や複雑な依存関係を一切気にせず、コマンド一発でクリーンな環境を作れるからです。

以下のコマンドをターミナルに貼り付けて実行してください。

```bash
docker run -d -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  --name open-webui \
  ghcr.io/open-webui/open-webui:main
```

各オプションの意味は以下の通りです。
- `-d`: バックグラウンドで実行します。
- `-p 3000:8080`: PCの3000番ポートでアクセスできるようにします。
- `--add-host=host.docker.internal:host-gateway`: Dockerコンテナの中から、ホストPCで動いているOllamaを見つけられるようにします。
- `-v open-webui:/app/backend/data`: チャット履歴や設定をPC内に保存し、コンテナを消しても消えないようにします。

起動には少し時間がかかります。1分ほど待ってからブラウザで `http://localhost:3000` を開いてください。

## Step 3: 動かしてみる

ブラウザでアクセスすると、最初のユーザー登録画面が表示されます。
ここで登録したメールアドレスとパスワードは、あなたのローカル環境内にのみ保存されます。
「外部に送信されるのでは？」と心配する必要はありません。

ログイン後、画面上部の「モデルを選択」をクリックし、先ほどダウンロードした `llama3.1:latest` を選びます。
テストとして、以下のプロンプトを入力してみましょう。

```text
これからローカルLLMを使って、社内の機密情報を安全に要約するプロジェクトを始めます。
まず、あなたがどのようなタスクを得意としているか教えてください。
```

### 期待される出力

```text
承知いたしました。社内機密を扱うプロジェクトにおいて、ローカルLLMは非常に有力な選択肢ですね。
私は主に以下のタスクを得意としています：
1. 大規模な文書の要約（外部に漏らせない議事録や契約書など）
2. コードの生成およびデバッグ
3. 日本語を含む多言語の翻訳と添削
...
```

レスポンスが返ってくれば成功です。
レスポンス速度はどうでしょうか？
私の4090環境では毎秒約120トークン（一瞬で全文が表示されるレベル）ですが、M2 MacBook Air（メモリ16GB）でも毎秒20〜30トークン程度は出ているはずです。

結果の読み方のポイントは「GPUが使われているか」です。
回答中にPCのファンが激しく回ったり、タスクマネージャーでGPU使用率が跳ね上がっていれば、正しくハードウェア支援が効いています。

## Step 4: 実用レベルにする

ただチャットをするだけならChatGPTで十分です。
ローカルLLMを「仕事で使える」レベルに引き上げるための設定を2つ紹介します。

### 1. システムプロンプト（Modelfile）の活用

Open WebUIでは、自分専用の「専門家モデル」を簡単に作れます。
左側の「ワークスペース」→「モデル」から新しいモデルを作成し、ベースモデルに `llama3.1` を指定。
システムプロンプト欄に以下を入力してみてください。

```text
あなたは凄腕のPythonエンジニアです。
回答は常に実行可能なコードを先に提示し、解説は最小限に留めてください。
また、Python 3.12以降の機能を積極的に活用してください。
```

これで「コード生成に特化した自分専用モデル」が出来上がります。
なぜこれが必要かというと、汎用モデルは説明が冗長になりがちで、実務ではノイズになることが多いからです。

### 2. ローカルRAG（文書読み込み）機能

Open WebUIのメッセージ入力欄にファイルをドラッグ＆ドロップしてみてください。
その後、プロンプトで「このファイルの内容を箇条書きで要約して」と指示します。
すると、Open WebUIが裏側でドキュメントをベクトル化し、Ollamaに必要な情報を渡して回答を生成します。

これを実現するために特別な設定は不要ですが、設定の「Documents」タブから「Embedding Engine」を `Ollama` に変更し、モデルに `mxbai-embed-large` などを指定すると、より精度の高い文書検索が可能になります。

```bash
# RAG用の埋め込みモデルをダウンロードしておく
ollama pull mxbai-embed-large
```

この設定を行うことで、100ページを超えるPDFであっても、必要な箇所だけを瞬時に見つけて回答する「自前のナレッジベース」が完成します。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| WebUIにモデルが表示されない | Ollamaとの通信失敗 | 設定の「接続」で `http://host.docker.internal:11434` を確認 |
| 回答が極端に遅い | CPU実行になっている | VRAM不足。より小さいモデル（4BやGemma 2 2B）を試す |
| 接続拒否 (Connection Refused) | Ollamaが起動していない | ターミナルで `ollama serve` を手動実行してみる |
| Dockerが動かない | 仮想化設定が無効 | BIOSでIntel VT-x/AMD-Vを有効にする |

## 次のステップ

ここまでで、自分だけの強力なローカルLLM環境が手に入りました。
次に挑戦すべきことは「API連携」と「エージェント化」です。

1. **Cursorとの連携:**
AIエディタのCursorの設定画面で、OpenAI APIのURLを `http://localhost:11434/v1` に書き換えてみてください。
すると、自分が今書いているコードを、ローカルで動くLlama 3.1が無料でレビューしてくれるようになります。

2. **Difyでのワークフロー構築:**
ノーコードツールのDifyをDockerで立ち上げ、モデルプロバイダーとしてOllamaを登録します。
これにより、「特定のメールを受信したらローカルLLMが要約し、Slackに通知する」といった複雑な自動化を、一切のクラウドAPIを使わずに構築できます。

3. **マルチモーダルへの挑戦:**
`ollama pull llava` で画像認識モデルを導入してみてください。
Open WebUIに画像を貼り付けて「この画像の中に何が写っている？」と聞くことができます。
防犯カメラの映像解析や、手書きメモのデジタル化など、応用範囲は無限に広がります。

ローカルLLMの世界は、日々新しいモデルが登場するエキサイティングな分野です。
ぜひ、この自分だけの「実験室」で、最新のAI技術を心ゆくまで使い倒してください。

## よくある質問

### Q1: 会社で使いたいのですが、本当にデータは漏れませんか？

はい、この構成であればインターネットを切断した状態でも動作します。
DockerコンテナとOllamaの通信はすべてPC内のループバックアドレスで行われるため、外部サーバーにプロンプトが送信されることは構造上ありません。

### Q2: 4bit量子化（Q4_K_M）とは何ですか？精度は落ちませんか？

モデルの重みを16bitから4bitに圧縮する技術です。
ファイルサイズを1/4に、必要なVRAMも1/4に抑えられます。
ベンチマーク上は数％の精度低下が見られますが、実用上の日本語回答ではほとんど差を感じないレベルにまで最適化されています。

### Q3: 日本語に強いおすすめのモデルはどれですか？

汎用なら Llama 3.1 8B です。
より論理的な推論や数学的な問題なら Google の Gemma 2 9B、スピード重視なら Alibaba の Qwen 2.5 7B が驚くほど優秀です。
すべて `ollama pull` で簡単に試せるので、用途に合わせて使い分けるのが正解です。

---

## あわせて読みたい

- [OllamaとOpen WebUIでプライベートなローカルLLM環境を構築する方法](/posts/2026-12-13-ollama-open-webui-local-llm-tutorial/)
- [OllamaとOpen WebUIで自分専用のローカルChatGPT環境を構築する方法](/posts/2026-09-26-ollama-openwebui-local-llm-tutorial/)
- [OllamaとOpen WebUIで最強のローカルLLM環境を構築する方法](/posts/2026-08-29-ollama-open-webui-local-llm-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "会社で使いたいのですが、本当にデータは漏れませんか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "はい、この構成であればインターネットを切断した状態でも動作します。 DockerコンテナとOllamaの通信はすべてPC内のループバックアドレスで行われるため、外部サーバーにプロンプトが送信されることは構造上ありません。"
      }
    },
    {
      "@type": "Question",
      "name": "4bit量子化（Q4_K_M）とは何ですか？精度は落ちませんか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "モデルの重みを16bitから4bitに圧縮する技術です。 ファイルサイズを1/4に、必要なVRAMも1/4に抑えられます。 ベンチマーク上は数％の精度低下が見られますが、実用上の日本語回答ではほとんど差を感じないレベルにまで最適化されています。"
      }
    },
    {
      "@type": "Question",
      "name": "日本語に強いおすすめのモデルはどれですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "汎用なら Llama 3.1 8B です。 より論理的な推論や数学的な問題なら Google の Gemma 2 9B、スピード重視なら Alibaba の Qwen 2.5 7B が驚くほど優秀です。 すべて ollama pull で簡単に試せるので、用途に合わせて使い分けるのが正解です。 ---"
      }
    }
  ]
}
</script>

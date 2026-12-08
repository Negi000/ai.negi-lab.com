---
title: "OllamaとOpen WebUIでプライバシーを完全に保護した自分専用のローカルLLM環境を構築します。"
date: 2026-12-08T00:00:00+09:00
slug: "ollama-openwebui-local-llm-setup-guide"
draft: true
cover:
  image: "/images/posts/2026-12-08-ollama-openwebui-local-llm-setup-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Ollama 使い方"
  - "Open WebUI 入門"
  - "Llama 3 ローカル"
  - "Docker LLM 環境構築"
---
**所要時間:** 約40分 | **難易度:** ★★☆☆☆

## この記事で作るもの

- MacやWindowsのローカル環境で動作し、ブラウザからChatGPTと同等の操作感でLLM（大規模言語モデル）を利用できるチャット基盤。
- インターネット接続不要で、機密文書やソースコードを読み込ませても外部にデータが漏れないセキュアな検証環境。
- 前提知識：ターミナル（コマンドプロンプト）でコマンドをコピペできる、Dockerの基本的な起動ができる。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">RTX 4060 Ti 16GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">VRAM 16GBでローカルLLM入門に最も現実的。消費電力も低く扱いやすい。</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## 先に確認するスペック・料金

ローカルLLMを動かす上で、最も重要なのは「VRAM（ビデオメモリ）」の容量です。
結論から言うと、パラメーター数が7B〜8B（Llama 3やGemma 2など）のモデルを快適に動かすなら、最低でも8GBのVRAM、あるいは16GB以上のユニファイドメモリを搭載したMacが必要です。
Windowsユーザーなら、RTX 3060（12GB版）やRTX 4060 Ti（16GB版）がコストパフォーマンスに優れており、私がメインで使っているRTX 4090であれば、30Bクラスのモデルも実用的な速度で動作します。

逆に、CPUだけで動かそうとすると、1秒間に数文字しか生成されない「苦行」になるため、仕事で使うならGPUへの投資は不可避です。
費用面では、一度ハードウェアを揃えてしまえば、API利用料のような従量課金は発生しません。
電気代はRTX 4090をフル稼働させても1時間あたり数十円程度なので、月額$20のサブスクを払うより、24時間使い倒すエンジニアにとっては安上がりになる計算です。

## なぜこの方法を選ぶのか

ローカルLLMを動かす手段は、LM StudioやGPT4Allなど他にもあります。
しかし、私は実務で使うなら「Ollama + Open WebUI」の組み合わせ一択だと考えています。
理由は3つあります。

第一に、役割分担の明確さです。推論エンジンとして軽量かつ高速な「Ollama」と、ChatGPTに匹敵する多機能なUIを持つ「Open WebUI」を分けることで、将来的なアップデートやモデルの入れ替えが非常にスムーズになります。
第二に、RAG（検索拡張生成）機能の強力さです。Open WebUIにはPDFやテキストファイルをアップロードして解析する機能が標準搭載されており、外部ツールを組まずに「自分専用のドキュメントに答えてくれるAI」が即座に作れます。
第三に、マルチユーザー対応です。家族やチーム内で一つのサーバーを共有する設定が容易で、認証機能もしっかりしているため、単なる「動かしてみた」レベルを超えた運用が可能です。

## Step 1: 環境を整える

まずは推論エンジンとなるOllamaをインストールします。

```bash
# Macの場合（Homebrewを使うのが最も管理しやすいです）
brew install ollama

# インストール後、バックグラウンドでデーモンを起動
ollama serve
```

Windowsの場合は、公式サイトからインストーラーをダウンロードして実行してください。
インストールが終わったら、ターミナルで以下のコマンドを叩き、モデルをダウンロードします。

```bash
# Llama 3の8Bモデルをダウンロードして起動
ollama run llama3
```

**なぜこのコマンドを打つのか:**
`ollama run`は、モデルのダウンロード、ロード、チャットインターフェースの起動を一度に行います。
最初は「Llama 3」がおすすめです。Metaが開発したこのモデルは、8Bという軽量サイズながら、日本語の追従性も高く、RTX 3060クラスでも1秒間に100トークン以上の爆速で返ってきます。

⚠️ **落とし穴:**
WindowsでWSL2を使っている場合、GPUが正しく認識されないことがあります。
`nvidia-smi`コマンドを叩いてGPUが見えるか確認してください。
認識されていない状態でOllamaを動かすと、CPUモードで起動してしまい、ファンが爆音で回るだけで一向に回答が返ってこない事態に陥ります。

## Step 2: 基本の設定

次に、GUI部分となるOpen WebUIをDockerで構築します。
「なぜDockerなのか？」と思うかもしれませんが、Open WebUIは依存関係が多く、直接インストールすると環境を汚すため、コンテナで動かすのが正解です。

以下の`docker-compose.yml`を作成して起動するのが、最も管理しやすく再現性が高い方法です。

```yaml
version: '3.8'

services:
  ollama:
    image: ollama/ollama:latest
    container_name: ollama
    volumes:
      - ./ollama:/root/.ollama
    ports:
      - "11434:11434"
    # GPUを使用するための設定
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]

  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    depends_on:
      - ollama
    ports:
      - "3000:8080"
    environment:
      - 'OLLAMA_BASE_URL=http://ollama:11434'
    volumes:
      - ./open-webui:/app/backend/data
    restart: always
```

このファイルがあるディレクトリで、以下のコマンドを実行します。

```bash
docker compose up -d
```

**設定の意図:**
`OLLAMA_BASE_URL`に`http://ollama:11434`を指定しているのは、Dockerの内部ネットワークで通信させるためです。
これにより、ホストマシンのIPアドレスが変わっても、フロントエンドとバックエンドの接続が切れる心配がなくなります。

## Step 3: 動かしてみる

ブラウザで `http://localhost:3000` にアクセスしてください。
最初のサインアップ画面が出ますが、これはローカルのDBに保存されるだけなので、好きなメールアドレスとパスワードで登録して大丈夫です。

ログイン後、画面上部の「モデルを選択」から、先ほどダウンロードした `llama3` を選びます。

### 期待される出力

チャット欄に「こんにちは、自己紹介してください」と入力して、以下のような反応が返ってくれば成功です。

```text
こんにちは！私はLlama 3という大規模言語モデルです。
Meta（旧Facebook）によってトレーニングされました。
あなたの質問に答えたり、文章を作成したり、プログラミングの助けをしたりすることができます。
何かお手伝いできることはありますか？
```

**結果の読み方:**
レスポンスが返ってくるまでの「体感速度」に注目してください。
ChatGPT（GPT-4）よりも明らかに速く、文字が流れるように表示されるはずです。
これがローカル環境で動かす最大の醍醐味です。
もし、一文字ずつポツポツとしか出てこない場合は、GPUが使われずCPU推論になっている可能性が高いので、Dockerのログを確認しましょう。

## Step 4: 実用レベルにする

単にチャットするだけならChatGPTで十分です。
ここからは「仕事で使う」ためのカスタマイズを施します。

### 1. 日本語能力を強化する「Modelfile」の作成

Llama 3はデフォルトでは英語寄りの思考をします。
これを「常に日本語で考え、エンジニアらしい論理的な回答をする」ように矯正します。
Open WebUIの「Workspace」→「Models」→「Create a model」から、以下の設定を流し込みます。

```text
FROM llama3
SYSTEM """
あなたは非常に優秀なシニアソフトウェアエンジニアです。
回答はすべて日本語で行ってください。
技術的な概念を説明する際は、まず結論を述べ、その後に具体的なコード例を提示してください。
"""
PARAMETER temperature 0.7
PARAMETER num_ctx 8192
```

**なぜこの設定にするのか:**
`temperature 0.7`は、回答の創造性と正確性のバランスが最も取れる数値です。
また、`num_ctx 8192`（コンテキストウィンドウ）を広げることで、長いソースコードを貼り付けても文脈を忘れにくくしています。

### 2. RAG（ドキュメント解析）機能の活用

画面左下の「＋」ボタン、あるいはドキュメントアイコンからPDFファイルをアップロードしてください。
例えば、社内の技術標準書や、公開されたばかりの新しいライブラリのドキュメントを読み込ませます。
その後、チャットで `#` に続けてファイル名を選択して質問すると、その資料に基づいた回答が生成されます。
これが月額料金なし、かつ情報漏洩の心配なしで使えるのは、プロの現場では非常に大きなアドバンテージです。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| Connection Error | Open WebUIがOllamaを見つけられていない | 環境変数 `OLLAMA_BASE_URL` が正しいか、Dockerのネットワークが同一か確認 |
| 回答が極端に遅い | GPUメモリが足りず、スワップが発生している | 小さいモデル（Gemma-2bなど）に変更するか、VRAM容量の大きいGPUを導入する |
| 日本語が不自然 | モデルの学習データが英語に偏っている | 日本語特化モデル（Llama-3-Elyzaなど）を `ollama run` で取得して使用する |

## 次のステップ

ここまでで、自分だけの「AI研究所」が手に入りました。
次に挑戦してほしいのは、API経由での連携です。
OllamaはOpenAI互換のAPIエンドポイント（`http://localhost:11434/v1`）を自動で生やしてくれます。

例えば、VS Codeの拡張機能である「Continue」や「Cline」の接続先をローカルのOllamaに向ければ、GitHub Copilotに月額料金を払わなくても、ローカルLLMによるコーディング補完が実現します。
ソースコードという究極の機密情報を外部に送信することなく、AIの恩恵を受けられる安心感は、一度味わうと戻れません。

また、余裕があれば「GGUF」という形式のモデルファイルを自作したり、Hugging Faceから最新のモデルを拾ってきて、自分好みにチューニングした「Modelfile」を量産してみてください。
モデルごとに「翻訳が得意」「論理パズルが得意」といった個性が違うことに気づくはずです。

## よくある質問

### Q1: 会社のPCでも動かせますか？

Dockerが許可されている環境なら技術的には可能ですが、GPUが搭載されていないビジネスPC（Let's noteなど）では動作が極めて低速です。その場合は、性能の良い自宅サーバーを立てて、TailscaleなどのVPN経由でアクセスする構成をおすすめします。

### Q2: モデルのライセンスはどうなっていますか？

Llama 3やGemmaは「オープンウェイト」モデルであり、多くの場合、商用利用も可能です。ただし、MetaやGoogleの独自の利用規約があるため、成果物を外販するようなサービスに組み込む際は、各モデルのライセンス条項を一読してください。

### Q3: 複数のGPUを搭載している場合はどうなりますか？

Ollamaは自動的に複数のGPUを検出し、モデルを分割してロードしてくれます。例えば、8GBのカードが2枚あれば、合計16GBとして認識され、より巨大なモデル（Command Rなど）を動かすことが可能になります。

---

## あわせて読みたい

- [OllamaとOpen WebUIで自分専用のローカルAI環境を構築する方法](/posts/2026-07-25-ollama-open-webui-local-llm-setup-guide/)
- [OllamaとOpen WebUIで自分専用のローカルLLM環境を構築する方法](/posts/2026-11-03-ollama-open-webui-local-llm-setup-guide/)
- [OllamaとOpen WebUIで自分専用の機密情報漏洩ゼロなChatGPT環境を構築する方法](/posts/2026-08-10-ollama-open-webui-local-llm-tutorial/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "会社のPCでも動かせますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Dockerが許可されている環境なら技術的には可能ですが、GPUが搭載されていないビジネスPC（Let's noteなど）では動作が極めて低速です。その場合は、性能の良い自宅サーバーを立てて、TailscaleなどのVPN経由でアクセスする構成をおすすめします。"
      }
    },
    {
      "@type": "Question",
      "name": "モデルのライセンスはどうなっていますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Llama 3やGemmaは「オープンウェイト」モデルであり、多くの場合、商用利用も可能です。ただし、MetaやGoogleの独自の利用規約があるため、成果物を外販するようなサービスに組み込む際は、各モデルのライセンス条項を一読してください。"
      }
    },
    {
      "@type": "Question",
      "name": "複数のGPUを搭載している場合はどうなりますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Ollamaは自動的に複数のGPUを検出し、モデルを分割してロードしてくれます。例えば、8GBのカードが2枚あれば、合計16GBとして認識され、より巨大なモデル（Command Rなど）を動かすことが可能になります。 ---"
      }
    }
  ]
}
</script>

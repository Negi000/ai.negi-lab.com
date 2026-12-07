---
title: "OllamaとOpen WebUIでプライベートなChatGPT環境を構築する方法"
date: 2026-12-07T00:00:00+09:00
slug: "ollama-open-webui-local-llm-setup-guide"
cover:
  image: "/images/posts/2026-12-07-ollama-open-webui-local-llm-setup-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Ollama 使い方"
  - "Open WebUI 環境構築"
  - "ローカルLLM RAG"
  - "Docker AI"
---
**所要時間:** 約30分 | **難易度:** ★★☆☆☆

## この記事で作るもの

- ローカルで動くOllamaを使い、ブラウザでチャットできる画面を構築します
- 1枚のPDFをアップロードするだけで、その内容についてAIと対話できるRAG環境を整備します
- 必要なもの：Dockerが動くPC、ある程度のGPU（MacならMシリーズ）、そして少しのコマンド入力

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">RTX 4060 Ti 16GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">VRAM 16GBを安価に確保でき、ローカルLLM運用で最も失敗しない選択肢</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## 先に確認するスペック・料金

ローカルLLMを動かす上で、CPUよりも「VRAM（ビデオメモリ）」の容量がすべてを決めます。
最低でもVRAM 8GB、快適に動かすなら12GB以上が必須だと考えてください。
もしVRAMが足りない場合、モデルの動作が極端に遅くなり、1秒間に1文字しか出ないようなストレスフルな環境になります。

Windowsユーザーなら、RTX 3060 12GB版やRTX 4060 Ti 16GB版が、コストパフォーマンスの観点から「実務で使える最低ライン」です。
私が使っているRTX 4090 2枚挿しは理想ですが、まずは1枚のミドルレンジボードで十分です。
Macユーザーの場合は、メモリ（ユニファイドメモリ）を16GB以上積んでいることが条件になります。
8GBモデルでも動きますが、OSの動作が重くなりすぎて実用的ではありません。

ソフトウェアはすべて無料です。
API使用料もかかりません。
月額$20のChatGPT Plusを契約し続けるのと、5万円のGPUを買ってローカルで回し続けるのとでは、1年で元が取れる計算になります。

## なぜこの方法を選ぶのか

ローカルでLLMを動かす手段は、LM StudioやGPT4Allなど他にもあります。
しかし、私は実務で使うなら「Ollama + Open WebUI」の組み合わせ一択だと考えています。

理由は、Ollamaがモデルの管理とAPIサーバー化をバックグラウンドで完璧にこなしてくれるからです。
そして、Open WebUIは本家ChatGPTに限りなく近い操作感を提供しており、PDFやWebサイトを読み込ませる「RAG（検索拡張生成）」が標準機能として組み込まれています。
他のツールだと、RAGを実現するために別途Pythonスクリプトを書く必要がありますが、この組み合わせならボタン一つで完了します。
Dockerを利用することで、OSの環境を汚さずにインストール・削除ができる点も、プロの開発者としては譲れないポイントです。

## Step 1: Ollamaをインストールしてモデルを落とす

まずはバックエンドとなるOllamaを導入します。
OllamaはLLMを実行するための軽量なフレームワークで、これ単体でサーバーとして機能します。

公式サイト（ollama.com）からインストーラーをダウンロードして実行してください。
インストールが終わったら、ターミナル（WindowsならPowerShell）を開いて以下のコマンドを叩きます。

```bash
# Llama 3.1 8Bモデルをダウンロードして起動
ollama run llama3.1
```

このコマンドは、Metaが公開している最新の軽量モデル「Llama 3.1 8B」を取得し、即座に対話可能な状態にします。
初回は数GBのデータ転送が発生するため、回線速度によりますが数分待ちます。
文字入力待ちになったら「Hello」と打ってみてください。
レスポンスが返ってくれば、バックエンドの準備は完了です。

⚠️ **落とし穴:**
WindowsでWSL2を使っている場合、OllamaがGPUを認識しないことがあります。
`nvidia-smi`コマンドでGPUが見えているか確認してください。
もし認識されていない場合は、NVIDIA Container Toolkitのインストールが必要です。
基本的にはWindows版のインストーラーを使えば、このあたりの複雑な設定を自動で回避してくれるので、初心者にはWindowsネイティブ版を推奨します。

## Step 2: DockerでOpen WebUIを起動する

次に、ブラウザから操作するためのGUIである「Open WebUI」を立ち上げます。
これはDockerを使って動かすのが最も安全で確実です。
PCにDocker Desktopがインストールされていることを前提とします。

以下のコマンドをコピーして実行してください。
ここでは、Ollamaが同じPC内で動いていることを想定した設定にしています。

```bash
docker run -d -p 127.0.0.1:3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  --name open-webui \
  ghcr.io/open-webui/open-webui:main
```

各オプションの意味を解説します。
`-p 127.0.0.1:3000:8080` は、Web UIをホストPCのループバックに限定する設定です。IPを省略すると、Dockerは既定でホストの全アドレスに公開します。Docker Engine 28.0.0未満には同じネットワーク上の端末から届く場合があるため、最新版に更新してから使ってください。[Docker公式：ポート公開](https://docs.docker.com/engine/network/port-publishing/)
`--add-host=host.docker.internal:host-gateway` は重要です。
Dockerコンテナの中から、ホストPCで動いているOllamaのAPIを叩くために、この「橋渡し」の設定が必要になります。
これを忘れると、GUIは開くのにAIから返事が来ないという状態に陥ります。

## Step 3: Webブラウザから連携設定を行う

ホストPCのブラウザで `http://127.0.0.1:3000` を開いてください。新規インストールで最初に作成したアカウントは管理者になります。別端末からの利用を設定する前に、ホストPC上で自分の管理者アカウントを作り、他と使い回さないパスワードを設定してください。[Open WebUI公式：初回セットアップ](https://docs.openwebui.com/getting-started/quick-start/)

モデルを取得した後、ローカルのOllamaだけを使う構成では、チャット推論は手元で行われます。一方、モデルの取得、外部モデルAPI、Web検索、外部ツールを使うと通信が発生します。Open WebUIのオフライン設定も、設定済みの外部連携を遮断するものではありません。[Open WebUI公式：セキュリティ設定](https://docs.openwebui.com/getting-started/advanced-topics/hardening/)

ログイン後、左下の自分の名前をクリックし「Settings」→「Connections」を開きます。
ここでOllamaとの接続を確認します。

1. 「Ollama API URL」が `http://host.docker.internal:11434` になっていることを確認
2. 右側の更新アイコンをクリック
3. 「Verified」と表示されれば成功です

なぜ `localhost:11434` ではないのか。
それはDockerコンテナにとっての `localhost` は自分自身を指してしまうからです。
ホスト側を指す `host.docker.internal` を使うのがDocker運用の鉄則です。

### 期待される出力

チャット画面上部のモデル選択プルダウンに「llama3.1:latest」が表示されていれば成功です。
適当な日本語で質問を投げてみてください。
「今日の夕食の献立を3つ提案して」などと送り、レスポンスが1秒間に20トークン（文字）程度出ていれば、GPUが正しく仕事をしている証拠です。

## Step 4: 実用レベルの「RAG機能」を使いこなす

ここからが本番です。
Open WebUIが他のGUIツールより優れているのは、ドキュメントを「知識」としてAIに与えるRAG（Retrieval-Augmented Generation）が非常に簡単にできる点です。

まず、チャット入力欄の左側にある「＋」ボタンを押すか、ファイルをドラッグ＆ドロップしてPDFをアップロードしてください。
例えば、会社の就業規則や、新しい技術のドキュメントなどが最適です。

アップロード後、メッセージ入力欄に `#` （シャープ）を入力します。
すると、アップロードしたファイル名が表示されるので選択します。
その後に質問を書きます。

```text
#sample_doc.pdf このドキュメントの要点を3行でまとめてください。
```

内部では、Open WebUIがPDFを解析して小さな断片（チャンク）に分割し、ベクトルデータベースに保存しています。
質問を投げると、関連する箇所だけが自動で抽出され、AIに「この情報を元に答えて」と指示が飛びます。
これが「自分のデータを知っているAI」を作る最短ルートです。
PDFを端末外に出したくない場合は、推論と埋め込みの両方にローカルモデルを指定し、外部ツールとの連携を無効にしたうえで扱ってください。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `Connection Error` | DockerからOllamaに届いていない | `--add-host` 設定が正しいか再確認 |
| 回答が極端に遅い | GPUが使われずCPUで計算している | Ollamaの設定でGPU使用率を100%にする |
| 日本語が不自然 | モデルが日本語に最適化されていない | `elyza/elyza-llama-3-7b` などの和製モデルを `ollama pull` する |

## 次のステップ

ここまでで、自分専用のプライベートAI環境は完成しました。
しかし、Llama 3.1 8Bは汎用的なモデルです。
次は、特定の用途に特化したモデルを探してみてください。

例えば、プログラミング専用なら `deepseek-coder-v2` が非常に強力です。
また、もしVRAMが24GB以上あるなら、 `command-r` や `llama3.1:70b` の量子化版に挑戦してみてください。
モデルのサイズが大きくなればなるほど、推論の「厚み」が全く変わってきます。

さらに、Open WebUIには「Tools」や「Functions」という機能があり、Pythonスクリプトを実行させたり、特定のWebサイトをリアルタイムで検索させたりする拡張も可能です。
ローカルLLMは、ただのチャットボットではなく、あなたのPC上のあらゆる操作を自動化する「エージェント」の核になります。
まずは、毎日使う定型業務のPDFを読み込ませて、自分だけの専用アシスタントに調教することから始めてみてください。

## よくある質問

### Q1: 自宅サーバーとして外部からアクセスすることは可能ですか？

この記事の設定のままでは、別端末からはアクセスできません。スマホでも使いたい場合は、先にホストPC上で管理者アカウントを作り、認証を有効にしたまま、自分の端末だけを許可したプライベートネットワーク経由で接続してください。ルーターのポート転送でOpen WebUIやOllamaのAPIを直接インターネットに公開する方法は、この入門では扱いません。

### Q2: 複数のモデルを同時に動かすとメモリはどうなりますか？

Ollamaは賢いので、使っていないモデルは自動的にVRAMから追い出します。複数のモデルを切り替えて使う分には問題ありませんが、同時に推論させようとするとVRAM不足でエラーになるか、極端に遅くなります。

### Q3: データの学習（ファインチューニング）はできますか？

この構成は「推論」と「RAG」に特化しています。ファインチューニングには別のツール（Unslothなど）が必要ですが、実務の9割はRAGで解決します。まずはRAGを極めるのが、時間対効果で見て正解です。

---

## あわせて読みたい

- [OllamaとOpen WebUIでChatGPT風のローカルLLM環境を作る方法](/posts/2026-09-21-ollama-openwebui-local-llm-tutorial/)
- [OllamaとOpen WebUIで自分専用のローカルLLM環境を作る方法](/posts/2026-09-02-ollama-open-webui-local-llm-setup-guide/)
- [OllamaとOpen WebUIで自分専用のローカルLLM環境を作る方法](/posts/2026-06-16-ollama-open-webui-local-llm-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "自宅サーバーとして外部からアクセスすることは可能ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "この記事の設定のままでは、別端末からはアクセスできません。スマホでも使いたい場合は、先にホストPC上で管理者アカウントを作り、認証を有効にしたまま、自分の端末だけを許可したプライベートネットワーク経由で接続してください。ルーターのポート転送でOpen WebUIやOllamaのAPIを直接インターネットに公開する方法は、この入門では扱いません。"
      }
    },
    {
      "@type": "Question",
      "name": "複数のモデルを同時に動かすとメモリはどうなりますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Ollamaは賢いので、使っていないモデルは自動的にVRAMから追い出します。複数のモデルを切り替えて使う分には問題ありませんが、同時に推論させようとするとVRAM不足でエラーになるか、極端に遅くなります。"
      }
    },
    {
      "@type": "Question",
      "name": "データの学習（ファインチューニング）はできますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "この構成は「推論」と「RAG」に特化しています。ファインチューニングには別のツール（Unslothなど）が必要ですが、実務の9割はRAGで解決します。まずはRAGを極めるのが、時間対効果で見て正解です。 ---"
      }
    }
  ]
}
</script>

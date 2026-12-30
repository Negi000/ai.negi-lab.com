---
title: "OllamaとOpen WebUIで自分専用のChatGPTを構築する方法"
date: 2026-12-31T00:00:00+09:00
slug: "ollama-openwebui-local-llm-setup-guide"
cover:
  image: "/images/posts/2026-12-31-ollama-openwebui-local-llm-setup-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Ollama 使い方"
  - "Open WebUI 環境構築"
  - "Llama 3 ローカル"
  - "Docker AI環境"
---
**所要時間:** 約30分 | **難易度:** ★★☆☆☆

## この記事で作るもの

- 外部APIを一切使わず、完全にオフラインで動作する「プライベートChatGPT」環境を構築します
- Pythonや複雑なライブラリ管理を介さず、Dockerを使ってブラウザから操作できるGUI環境を完成させます
- 自分のPC内にあるPDFやテキストファイルを読み込ませて回答させる「RAG（検索拡張生成）」の基礎機能を実装します

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">RTX 4060 Ti 16GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">VRAM 16GBを安価に確保でき、ローカルLLM環境を最もコスパ良く構築できるため</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

前提知識：ターミナル（コマンドプロンプト）でコマンドをコピペできること。Dockerの基本的な概念を知っているとスムーズです。

## 先に確認するスペック・料金

ローカルLLMを動かす上で、CPU性能よりも圧倒的に重要なのが「GPUのVRAM（ビデオメモリ）」です。
ここを妥協すると、レスポンスが1文字ずつ数秒待たされる「実用不可能な環境」になります。

最低ラインはVRAM 8GBですが、ストレスなく動かすなら12GB以上を強く推奨します。
具体的には、NVIDIAのRTX 3060 (12GB版) や RTX 4060 Ti (16GB版) が、コストパフォーマンス面で「仕事で使える」最低ラインの投資です。
私のメイン機のようにRTX 4090を積めば、Llama 3の70Bモデルも（量子化すれば）動かせますが、まずは手持ちの機材で試すなら「8B」や「7B」といったパラメータ数の少ないモデルから始めましょう。

Macユーザーの場合、Apple Silicon（M1/M2/M3）であればメモリがVRAMを兼ねるため、メモリ16GB以上のモデルなら驚くほど快適に動作します。
料金は、PC代と電気代以外は「完全無料」です。API利用料を気にせず、1日中10万トークン投げつけても1円もかかりません。

## なぜこの方法を選ぶのか

ローカル環境でLLMを動かす手段は、LM StudioやGPT4Allなど他にもあります。
しかし、あえて「Ollama + Open WebUI」の組み合わせを推す理由は、この構成が「最もChatGPTに近い体験」を「最も高い拡張性」で提供してくれるからです。

Open WebUIは、見た目がChatGPTに酷似しているだけでなく、RAG機能（ドキュメント読み込み）や画像生成、Web検索との連携機能が標準で備わっています。
また、OllamaはバックグラウンドでAPIサーバーとして常駐するため、構築した環境を他のアプリや、自分で書いたPythonスクリプトから呼び出すのも簡単です。
「とりあえず動かす」だけで終わらず、将来的に自作エージェントなどへ発展させるための土台として、この構成がベストだと判断しました。

## Step 1: 環境を整える

まずはLLMの実行エンジンである「Ollama」をインストールします。
Ollamaは、複雑な環境構築が必要だったllama.cppをラップし、誰でも1コマンドでモデルを扱えるようにした革命的なツールです。

公式ページ（ollama.com）からインストーラーをダウンロードしても良いですが、エンジニアなら以下のコマンドで一発です。

```bash
# macOS / Linux の場合
curl -fsSL https://ollama.com/install.sh | sh
```

Windowsの場合は、公式サイトから.exeファイルをダウンロードして実行してください。
インストール後、ターミナルで以下のコマンドを叩き、バージョンが表示されれば成功です。

```bash
ollama --version
```

次に、Dockerがインストールされていることを確認してください。
Open WebUIは依存関係が多いため、直接インストールするよりもDockerで隔離された環境を作るのが「最もハマらない」正解です。

⚠️ **落とし穴:**
WindowsでWSL2を使っていない場合や、Docker Desktopの設定で「Resources > WSL Integration」がオフになっていると、GPUを認識しません。
GPUが認識されないと、推論がCPUで行われ、レスポンスが10倍以上遅くなります。必ずGPUパススルーが効いているか、後の工程で確認が必要です。

## Step 2: 基本の設定

Open WebUIを起動します。
ここでは、PCを再起動しても自動で立ち上がり、かつOllamaとシームレスに連携できる設定でコンテナを動かします。

以下のコマンドをターミナルに貼り付けて実行してください。

```bash
docker run -d -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  --name open-webui \
  ghcr.io/open-webui/open-webui:main
```

コマンドの意図を解説します。
- `-p 3000:8080`: ブラウザから `localhost:3000` でアクセスできるようにします。
- `--add-host=...`: コンテナの中から、ホストPC側で動いているOllama（11434ポート）を見つけられるようにするための設定です。これが無いと「Ollamaが見つからない」というエラーで詰まります。
- `-v open-webui:/app/backend/data`: チャット履歴や設定を保存する領域（ボリューム）を作ります。コンテナを消してもデータが消えないようにするためです。

起動には、イメージのダウンロードを含めて約1〜3分かかります。
完了したら、ブラウザで `http://localhost:3000` を開いてください。
最初にアカウント登録画面が出ますが、これはローカルに保存されるだけなので、好きなメールアドレスとパスワードで作成してログインしてください。

## Step 3: 動かしてみる

ログインできたら、まずは頭脳となる「モデル」をダウンロードします。
画面左下の設定、または上部のモデル選択メニューから、以下のモデル名を入力してダウンロード（プル）してください。

- `llama3:8b` (Meta製の高性能モデル)
- `gemma2:9b` (Google製の日本語に強いモデル)

### 期待される出力

ダウンロード完了後、チャット欄に「こんにちは、自己紹介してください」と入力してみます。

```text
こんにちは！私はLlama 3。Metaによってトレーニングされた大規模言語モデルです。
あなたのPC上で直接動作しているので、プライバシーは完全に守られています。
何かお手伝いできることはありますか？
```

レスポンスが毎秒30〜50トークン程度で流れてくれば、GPUが正しく使われています。
もし「1文字ずつ、忘れた頃に表示される」状態なら、OllamaがCPUモードで動いている証拠です。その場合は、タスクマネージャーのGPU使用率を確認してください。

## Step 4: 実用レベルにする

単にチャットするだけならChatGPTで十分です。
ローカルLLMを「仕事で使える」レベルに引き上げるために、PDFドキュメントを読み込ませるRAG環境を構築します。

1. Open WebUIのチャット欄にある「＋」アイコン、またはファイルを直接ドラッグ＆ドロップして、業務マニュアルや技術ドキュメント（PDF）をアップロードします。
2. ドキュメントが解析された後、チャットで `#` を入力すると、アップロードしたファイル名が候補に出ます。
3. そのファイルを選択した状態で「この資料の要点を3点にまとめて」と指示します。

内部的には、アップロードされたPDFをベクトル化し、質問に関連する箇所だけを抽出してLLMに渡しています。
外部サーバーにドキュメントをアップロードすることなく、社外秘の資料を解析できる。これが実務における最強のメリットです。

また、日本語の回答精度を高めるために「Modelfile」を編集することをお勧めします。
Ollamaの設定から、System Promptに以下の1行を加えるだけで、おかしな敬語が消えて自然な日本語になります。

```text
You are a helpful assistant. Respond in Japanese naturally and concisely.
```

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| Connection Error (Ollama) | コンテナからホストが見えていない | `--add-host` 設定を確認し、Ollamaが起動しているかチェック |
| 回答が極端に遅い | GPUが認識されずCPUで動作している | NVIDIA Container Toolkitをインストールし、Dockerを再起動 |
| WebUIにアクセスできない | ポート3000が既に使用されている | `-p 3001:8080` のように左側の数値を変更して実行 |

## 次のステップ

ここまでで、自分だけのオフラインAI環境が完成しました。
この環境を使いこなすために、次は以下の3点に挑戦してみてください。

1. **モデルの量子化を試す**:
   VRAMが足りない場合は、`llama3:8b-instruct-q4_K_M` のように、少し精度を落として軽量化したモデルを試してください。12GBのVRAMでも、驚くほどサクサク動きます。

2. **APIとして活用する**:
   `http://localhost:11434/api/generate` に対してPythonからリクエストを送ってみてください。CursorやVS Codeの拡張機能（Continueなど）と連携させれば、コード補完もローカルLLMで完結します。

3. **マルチモーダルを試す**:
   `llava` というモデルをダウンロードすれば、画像をアップロードして「この画像に写っているものを説明して」といった指示が可能になります。

ローカルLLMの世界は、一度環境を作ってしまえば、あとはモデルを入れ替えるだけで最新の技術をノーコストで試せる遊び場になります。

## よくある質問

### Q1: ネット接続は全く不要ですか？

モデルのダウンロード時と、Open WebUIのDockerイメージ取得時にはインターネットが必要です。一度ダウンロードしてしまえば、以降のチャットやドキュメント解析は物理的にLANケーブルを抜いた状態でも動作します。

### Q2: 家族やチームで共有して使えますか？

はい、同じLAN内にいれば可能です。ホストPCのIPアドレス（例: `http://192.168.1.5:3000`）に他のデバイスからアクセスすれば、1台の強力なPCを複数人で「共有AIサーバー」として利用できます。

### Q3: どのモデルが一番おすすめですか？

現時点では、汎用性なら `Llama 3`、日本語の自然さなら `Gemma 2`、長い文書の要約なら `Command R` が最強です。これらが1コマンドで切り替えられるのがOllamaの醍醐味です。

---
**1. X投稿用ツイート本文 (TWEET_TEXT)**
**2. アフィリエイト商品情報 (AFFILIATE_CONTEXT)**

**3. SNS拡散用ハッシュタグ (HASHTAGS)**
**4. SEOタグ (SEO_TAGS)**
**5. URLスラッグ (SLUG)**

---

## あわせて読みたい

- [OllamaとOpen WebUI 使い方ガイド！ローカルLLM構築](/posts/2026-06-30-ollama-openwebui-local-llm-guide/)
- [OllamaとOpen WebUIで自分専用のプライベートAI環境を構築する方法](/posts/2026-12-08-ollama-open-webui-local-llm-tutorial/)
- [OllamaとOpen WebUIの使い方！自分専用のローカルLLM環境を完全構築する方法](/posts/2026-06-26-ollama-open-webui-local-llm-setup-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "ネット接続は全く不要ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "モデルのダウンロード時と、Open WebUIのDockerイメージ取得時にはインターネットが必要です。一度ダウンロードしてしまえば、以降のチャットやドキュメント解析は物理的にLANケーブルを抜いた状態でも動作します。"
      }
    },
    {
      "@type": "Question",
      "name": "家族やチームで共有して使えますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "はい、同じLAN内にいれば可能です。ホストPCのIPアドレス（例: http://192.168.1.5:3000）に他のデバイスからアクセスすれば、1台の強力なPCを複数人で「共有AIサーバー」として利用できます。"
      }
    },
    {
      "@type": "Question",
      "name": "どのモデルが一番おすすめですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "現時点では、汎用性なら Llama 3、日本語の自然さなら Gemma 2、長い文書の要約なら Command R が最強です。これらが1コマンドで切り替えられるのがOllamaの醍醐味です。 --- 1. X投稿用ツイート本文 (TWEETTEXT) 2. アフィリエイト商品情報 (AFFILIATECONTEXT) 3. SNS拡散用ハッシュタグ (HASHTAGS) 4. SEOタグ (SEOTAGS) 5. URLスラッグ (SLUG) ---"
      }
    }
  ]
}
</script>

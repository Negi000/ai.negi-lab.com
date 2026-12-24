---
draft: true
title: "OllamaとOpen WebUIで自分専用のプライベートChatGPTを構築する方法"
date: 2026-12-18T00:00:00+09:00
slug: "ollama-open-webui-local-llm-guide"
cover:
  image: "/images/posts/2026-12-18-ollama-open-webui-local-llm-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Ollama 使い方"
  - "Open WebUI 環境構築"
  - "ローカルLLM おすすめスペック"
  - "Llama 3.1 日本語"
---
**所要時間:** 約30分 | **難易度:** ★★☆☆☆

## この記事で作るもの

- インターネット接続なしで動作し、機密情報を一切外に送らない「自分専用のChatGPT」環境を構築します。
- ブラウザからChatGPTと遜色ないUI（Open WebUI）を使い、Llama 3.1やGemma 2といった最新の高性能モデルを切り替えて利用できるシステムを作ります。
- 前提知識として、基本的なコマンド操作（ターミナルやPowerShell）への抵抗がないこと、Dockerという言葉を聞いたことがある程度の知識があれば十分です。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">NVIDIA RTX 4060 Ti 16GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">VRAM 16GB搭載で、8Bクラスのモデルを余裕を持って動かせる入門者の最適解</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## 先に確認するスペック・料金

ローカルLLMを動かす上で、もっとも重要なのは「VRAM（ビデオメモリ）」の容量です。
メインメモリ（RAM）ではなく、GPU（グラフィックボード）に載っているメモリが、モデルの推論速度を決定づけます。

**Windows / 自作PCユーザー向けの基準:**
- 快適ライン: NVIDIA RTX 3060 (12GB) 以上。VRAMが12GBあれば、8B（80億パラメータ）クラスのモデルが爆速で動きます。
- 妥協ライン: RTX 3060 (8GB) または RTX 4060 (8GB)。これでも動きますが、モデルの重さ（量子化サイズ）を落とす必要があります。
- 理想: RTX 4090 (24GB)。私が自宅サーバーで使っている構成ですが、70Bクラスの巨大なモデルも現実的な速度で動作します。

**Macユーザー向けの基準:**
- Apple Silicon（M1/M2/M3/M4）搭載機であることが必須です。
- メモリ（ユニファイドメモリ）は最低16GB、できれば32GB以上を推奨します。MacはメインメモリをVRAMとして共有できるため、実はローカルLLMと非常に相性が良いです。

**料金:**
- ソフトウェアはすべてオープンソース（無料）です。
- 電気代以外、月額費用は1円もかかりません。ChatGPT Plusに毎月$20払っているなら、2年で中堅グラボの元が取れる計算になります。

## なぜこの方法を選ぶのか

ローカルでLLMを動かすツールには「LM Studio」や「GPT4All」など、より簡単なGUIツールも存在します。
それらがある中で、なぜ「Ollama + Open WebUI」という構成を私が実務で選ぶのか。理由は3つあります。

1. **拡張性とチーム利用:** Open WebUIは複数アカウントを作成できます。一度構築すれば、社内LANや家庭内の他のPCからブラウザ越しにアクセスして、みんなで一つのGPUを共有できます。
2. **RAG（検索拡張生成）の標準搭載:** PDFやURLをアップロードして「この資料に基づいて答えて」と指示する機能が、追加設定なしで標準実装されています。
3. **APIサーバーとしての柔軟性:** OllamaはバックグラウンドでAPIサーバーとして動くため、後からCursor（エディタ）や自作のPythonスクリプトから呼び出すのが非常に簡単です。

「ただチャットできればいい」ではなく「仕事の基盤として使える環境」を目指すなら、この組み合わせが2024年現在の最適解だと断言します。

## Step 1: 環境を整える

まずはLLMを動かす心臓部となる「Ollama（オラマ）」をインストールします。

### Windowsの場合
公式サイト（ollama.com）からインストーラーをダウンロードして実行するだけです。

### Mac / Linuxの場合
ターミナルを開いて以下のコマンドを実行します。

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

インストールが完了したら、以下のコマンドを打ってバージョンが表示されるか確認してください。

```bash
ollama --version
```

このコマンドは、バックグラウンドで動く「モデル管理サーバー」が正常に起動しているかを確認するために実行します。Ollamaはこれだけで、GPUを自動検出し、最適な設定でモデルを動かす準備を整えてくれます。

⚠️ **落とし穴:** Windows環境でWSL2を使っている場合、GPUのパススルー設定がうまくいかないことがあります。最初はWSL2経由ではなく、Windowsネイティブ版のOllamaを使うのが、ハマりポイントを回避する近道です。

## Step 2: Dockerを準備する

次に、チャット画面となる「Open WebUI」を動かすための土台、Dockerを導入します。
なぜDockerを使うかというと、Open WebUIはPythonや多数のライブラリに依存しており、直接OSにインストールすると環境を汚したり、依存関係でエラーが出たりする確率が極めて高いからです。

1. **Docker Desktop**をインストールして起動しておきます。
2. 以下の内容で `docker-compose.yaml` という名前のファイルを、作業用のフォルダに作成してください。

```yaml
services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    # Ollamaが同じPCで動いている場合はhostネットワークを使用
    extra_hosts:
      - "host.docker.internal:host-gateway"
    ports:
      - "3000:8080"
    volumes:
      - open-webui:/app/backend/data
    restart: always

volumes:
  open-webui:
```

この設定のポイントは `extra_hosts` です。
Dockerコンテナの中から、外のWindows/Macで動いているOllama（host.docker.internal）を見に行けるようにする魔法の設定です。これを忘れると、画面は出るのに「モデルが見つかりません」というエラーに悩まされます。

## Step 3: Open WebUIを起動する

ターミナルまたはPowerShellで、先ほどのファイルがあるフォルダに移動し、以下のコマンドを実行します。

```bash
docker compose up -d
```

このコマンドは「バックグラウンドでコンテナを立ち上げろ」という意味です。
実行後、1〜2分待ってからブラウザで `http://localhost:3000` にアクセスしてください。

ログイン画面が表示されたら、最初のユーザー登録を行います。
「え、ローカルなのに登録？」と思うかもしれませんが、これはローカル環境内のデータベースに保存されるだけなので、メールアドレスなどは適当なもので構いません。最初に登録したユーザーが管理者権限を持ちます。

## Step 4: モデルをダウンロードして動かす

画面が表示されたら、まだ中身は空っぽです。脳みそとなるモデルをダウンロードしましょう。

1. 画面左下のユーザー名をクリックし、「設定」→「モデル」を開きます。
2. 「モデルをプルする」の欄に `llama3.1` と入力してダウンロードボタンを押します。
3. 同様に `gemma2` も入れておくと良いでしょう。

なぜこの2つなのか。
- **Llama 3.1 (8B):** Meta社製。現在のデファクトスタンダードで、日本語能力も高い。
- **Gemma 2 (9B):** Google製。論理的思考が強く、文章が自然。

ダウンロードが終わると、トップ画面の「モデルを選択」からこれらを選べるようになります。
適当に「こんにちは、あなたの得意なことは何ですか？」と投げてみてください。

### 期待される出力

```text
こんにちは！私はLlama 3.1というAIモデルです。
私は以下のようなタスクを得意としています：
1. プログラミングのコード生成やデバッグ
2. 長文の要約や翻訳
3. 複雑な概念の解説
...（以下略）
```

レスポンスが1秒間に10文字〜20文字程度出ていれば、GPUが正しく使われています。
もし1文字ずつゆっくり出てくる場合は、GPUではなくCPUで動いてしまっています。その場合は、Dockerの設定ではなくOllama側のログを確認してください。

## Step 5: 実用レベルにする（RAG機能の活用）

Open WebUIを単なるチャットツールで終わらせるのはもったいないです。
実務で一番使えるのが「ドキュメント機能（RAG）」です。

1. チャット入力欄の左側にある「＋」アイコン、あるいは「#」を打ち込みます。
2. PDFファイルをドラッグ＆ドロップします。
3. 「この資料に基づいて、重要なポイントを3つ要約して」と指示します。

このとき、裏側では「ファイルを解析→断片化→ベクトル化→関連箇所の検索→回答生成」という複雑な処理が行われていますが、ユーザーは何も意識する必要はありません。
外部のクラウドAIに機密PDFをアップロードするのは躊躇しますが、この環境ならPCの外にデータが出ることは物理的にありません。これが、私がこの構成を強く推す理由です。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `Connection Error` | DockerからOllamaが見えていない | `docker-compose.yaml` の `extra_hosts` 設定を再確認 |
| 回答が異常に遅い | GPUではなくCPUが使用されている | Ollamaの設定でGPUドライバーが最新か確認 |
| モデルのDLが途中で止まる | ストレージ容量不足または回線不安定 | モデルは1つ4〜5GBあります。空き容量を確保して再試行 |
| 画面が真っ白 | ブラウザのキャッシュ干渉 | シークレットウィンドウで試すか、Dockerを再起動 |

## 次のステップ

ここまでで、あなたの手元には「最強のプライベートAI」が完成しました。
次にやるべきことは、このAIを「あなたの仕事の相棒」に特化させることです。

1. **カスタムプロンプトの作成:** Open WebUIには「モデルファイル」という機能があり、特定の役割（例：Pythonコードレビュー担当、社内規約の専門家）を与えた自分専用モデルを保存できます。
2. **Web検索機能の連携:** 追加設定（SearXNGなど）を行えば、ローカルAIでありながら最新のネット情報を拾ってこさせることも可能です。
3. **Cursorとの連携:** コーディングをする方なら、OllamaのAPI URL（localhost:11434）をCursorの設定に入れるだけで、ローカルLLMによる自動補完環境が手に入ります。

ローカルLLMの世界は日進月歩ですが、この「Ollama + Open WebUI」という土台さえ作っておけば、新しいモデルが出るたびに `ollama pull` するだけで常に最新の恩恵を受けられます。

## よくある質問

### Q1: 社内の他のPCからも使いたいのですが可能ですか？

可能です。Dockerを動かしているPCのローカルIPアドレス（192.168.x.xなど）を確認し、他のPCのブラウザから `http://(IPアドレス):3000` にアクセスすればOKです。ただし、ファイアウォールの設定で3000番ポートを許可しておく必要があります。

### Q2: モデルの「4bit」とか「Q4_K_M」って何ですか？

量子化（Quantization）と呼ばれる圧縮形式のことです。パラメータを間引くことで、メモリ消費を抑えつつ速度を上げます。4bit量子化は精度と速度のバランスが最も良く、実務で使う分にはほとんど劣化を感じません。

### Q3: 13Bや70Bのモデルを動かすにはどうすればいいですか？

13BモデルならVRAM 12GB、70BモデルならVRAM 48GB（RTX 3090/4090の2枚挿し）が目安です。もしVRAMが足りない場合は、速度は極端に落ちますが、メインメモリを消費して動かすモードに自動で切り替わります。

---

## あわせて読みたい

- [OllamaとOpen WebUIでプライベートなローカルLLM環境を構築する方法](/posts/2026-12-13-ollama-open-webui-local-llm-tutorial/)
- [OllamaとOpen WebUIで自宅に専用ChatGPTを構築する方法](/posts/2026-09-05-ollama-openwebui-local-llm-setup-guide/)
- [OllamaとOpen WebUI：自分のPCだけで使うための設定確認](/posts/2026-11-06-ollama-open-webui-local-llm-setup-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "社内の他のPCからも使いたいのですが可能ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "可能です。Dockerを動かしているPCのローカルIPアドレス（192.168.x.xなど）を確認し、他のPCのブラウザから http://(IPアドレス):3000 にアクセスすればOKです。ただし、ファイアウォールの設定で3000番ポートを許可しておく必要があります。"
      }
    },
    {
      "@type": "Question",
      "name": "モデルの「4bit」とか「Q4_K_M」って何ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "量子化（Quantization）と呼ばれる圧縮形式のことです。パラメータを間引くことで、メモリ消費を抑えつつ速度を上げます。4bit量子化は精度と速度のバランスが最も良く、実務で使う分にはほとんど劣化を感じません。"
      }
    },
    {
      "@type": "Question",
      "name": "13Bや70Bのモデルを動かすにはどうすればいいですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "13BモデルならVRAM 12GB、70BモデルならVRAM 48GB（RTX 3090/4090の2枚挿し）が目安です。もしVRAMが足りない場合は、速度は極端に落ちますが、メインメモリを消費して動かすモードに自動で切り替わります。 ---"
      }
    }
  ]
}
</script>

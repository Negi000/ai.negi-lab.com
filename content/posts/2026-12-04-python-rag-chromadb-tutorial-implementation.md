---
title: "RAG入門 PythonとChromaDBで自社文書検索を作る方法"
date: 2026-12-04T00:00:00+09:00
slug: "python-rag-chromadb-tutorial-implementation"
cover:
  image: "/images/posts/2026-12-04-python-rag-chromadb-tutorial-implementation.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "RAG 入門"
  - "ChromaDB 使い方"
  - "Python ベクトル検索"
  - "OpenAI API 実装"
---
**所要時間:** 約45分 | **難易度:** ★★★☆☆

## この記事で作るもの

この記事では、手持ちのPDFやテキストファイルを読み込み、その内容に基づいてAIが回答する「RAG（検索拡張生成）システム」の最小構成をPythonで構築します。
単なる「動かしてみた」で終わらせず、実務で重要となるチャンク分割の戦略や、メタデータ管理を含む、カスタマイズ可能なパイプラインを1ファイルで完結させます。
OpenAIのAPIを使用し、ベクトルデータベースには軽量で使い勝手の良いChromaDBを組み合わせて、自分専用のナレッジベースを作成します。

### 前提知識
- Pythonの基本的な文法（変数、関数、パッケージのインストール）がわかること
- ターミナル（コマンドプロンプト）での基本操作ができること

### 必要なもの
- OpenAI APIキー（従量課金：100ページ程度のPDFなら数円〜十数円程度）
- Python 3.10以上
- インターネット接続環境

## 先に確認するスペック・料金

RAGを構築する上で、開発マシンのスペックよりも重要なのが「APIコスト」と「メモリ」のバランスです。
今回の構成ではOpenAIの`text-embedding-3-small`というモデルを使いますが、これは100万トークンあたり$0.02という破格の安さで、10MB程度のテキストデータなら数円で処理できます。
ただし、開発用PCのメモリは最低でも16GB、できれば32GB以上を推奨します。
なぜなら、ベクトルの検索処理自体は高速ですが、ライブラリのロードや大量のドキュメントをメモリ上でパースする際に、8GBだとスワップが発生して挙動が不安定になるからです。

もし将来的に「完全オフライン（ローカルLLM）」に移行したい場合は、VRAM 16GB以上のGPU（RTX 4060 Ti 16GBなど）がないと、レスポンスが10秒以上かかるようになり実用性が失われます。
まずはOpenAIのAPIで「RAGの構造」を理解し、その後に自社サーバーやRTX 4090などのハイエンド環境へ移行するのが、最も学習効率が良く無駄な出費を抑えられるルートです。

## なぜこの方法を選ぶのか

RAGを実装する際、LlamaIndexやLangChainといった有名なフレームワークを使うのが一般的ですが、私はあえて「ChromaDB + OpenAI + 自作の簡易ラッパー」という構成を推奨します。
SIer時代に経験したことですが、高機能なフレームワークは内部がブラックボックス化されており、いざ「検索精度を上げたい」となった時に、どの層で何が起きているか分からず詰まることが多いからです。

特に「チャンク分割（文書の切り出し）」や「メタデータのフィルタリング」は、業務要件によって調整が必要な部分です。
今回紹介する方法なら、データの流れを直接制御できるため、後から独自のロジックを組み込むのが容易になります。
軽量なChromaDBをチョイスしたのは、Dockerなどのインフラを立てずに「カレントディレクトリにDBファイルを作るだけ」で永続化でき、プロトタイプ開発においてこれ以上の選択肢はないと判断したためです。

## Step 1: 環境を整える

まずは必要なライブラリをインストールします。
Pythonの仮想環境（venv）を構築してから実行することをお勧めします。

```bash
# 仮想環境の作成と起動
python -m venv venv
source venv/bin/activate  # Windowsの場合は venv\Scripts\activate

# 必要なパッケージのインストール
pip install openai chromadb langchain-text-splitters pypdf python-dotenv
```

各パッケージの役割を整理します。
- `openai`: LLM（回答生成）とEmbedding（ベクトル化）に使用します。
- `chromadb`: ベクトルデータベース。抽出した情報を保存し、高速に検索するために使います。
- `langchain-text-splitters`: 長い文書を適切な長さに切るためのツールです。LangChain全体を使わなくても、ここだけ使うのが賢い選択です。
- `pypdf`: PDFファイルからテキストを抽出するために必須です。
- `python-dotenv`: APIキーをソースコードに直書きしないためのセキュリティ管理用です。

⚠️ **落とし穴:**
`chromadb`はインストール時にC++のビルドツールが必要になる場合があります。
Windowsユーザーでエラーが出る場合は、「Visual Studio Build Tools」をインストールし、「C++ によるデスクトップ開発」にチェックを入れて更新してください。
これがないとライブラリのコンパイルに失敗し、数時間溶かすことになります。

## Step 2: 基本の設定

プロジェクトのルートディレクトリに `.env` という名前のファイルを作成し、OpenAIのAPIキーを記述します。

```text
OPENAI_API_KEY=sk-xxxx...（あなたのAPIキー）
```

次に、Pythonスクリプトの初期設定を行います。
APIキーを環境変数から安全に読み込み、ChromaDBのクライアントを初期化します。

```python
import os
from dotenv import load_dotenv
import chromadb
from openai import OpenAI

# .envファイルを読み込む
load_dotenv()

# OpenAIクライアントの初期化
client = OpenAI(api_key=os.environ.get("OPENAI_API_KEY"))

# ChromaDBの設定
# './my_rag_db' というフォルダにデータが保存されるようにする（永続化）
chroma_client = chromadb.PersistentClient(path="./my_rag_db")

# コレクション（テーブルのようなもの）の作成
# 既に存在する場合は取得、なければ作成する
collection = chroma_client.get_or_create_collection(name="my_documents")

print("環境設定が完了しました。")
```

ここでは`PersistentClient`を使っているのがポイントです。
デフォルトの`Client`だと、プログラムを終了するたびにメモリ上のデータが消えてしまいますが、パスを指定することで次回起動時も前回のデータをそのまま使えます。
実務では「一度インデックスを作ったら、あとは検索するだけ」という運用が多いため、この永続化設定は必須です。

## Step 3: 動かしてみる（文書のベクトル化と登録）

いきなりPDFを扱う前に、まずは短いテキストをベクトル化して検索できるかテストします。
RAGの核心は「質問文と似た意味を持つ文書をベクトル空間上で見つける」ことにあります。

```python
def add_texts_to_db(texts):
    for i, text in enumerate(texts):
        # 1. テキストをベクトル（数値の配列）に変換する
        response = client.embeddings.create(
            input=text,
            model="text-embedding-3-small"
        )
        embedding = response.data[0].embedding

        # 2. DBに保存する
        collection.add(
            ids=[f"id_{i}"],
            embeddings=[embedding],
            documents=[text],
            metadatas=[{"source": "test_data"}]
        )

# テストデータの投入
sample_data = [
    "私の名前はねぎです。AI専門のブロガーをしています。",
    "趣味はRTX 4090を2枚使った自作PCでのローカルLLM検証です。",
    "昨日の晩御飯はカレーでした。"
]

add_texts_to_db(sample_data)
print("データの登録が完了しました。")
```

### 期待される出力
```
環境設定が完了しました。
データの登録が完了しました。
```

ここで「なぜ`text-embedding-3-small`を使うのか」について。
以前は`text-embedding-ada-002`が主流でしたが、新型の`small`は精度が向上しているだけでなく、次元数を減らしても性能が落ちにくいという特徴があります。
コストも安いため、現時点での最適解です。

## Step 4: 実用レベルにする（PDFの読み込みとRAGの実装）

それでは、実際のPDFファイルを読み込み、チャンク分割して検索、最終的な回答を生成するプロセスの全貌を実装します。
ここが一番「仕事で使えるか」の差が出る部分です。

```python
import os
from pypdf import PdfReader
from langchain_text_splitters import RecursiveCharacterTextSplitter

def process_pdf(file_path):
    # PDFからテキストを抽出
    reader = PdfReader(file_path)
    full_text = ""
    for page in reader.pages:
        full_text += page.extract_text()

    # チャンク分割（ここが重要！）
    # chunk_size=500: 1つの塊を500文字程度にする
    # chunk_overlap=50: 文脈が途切れないように前後を50文字重ねる
    text_splitter = RecursiveCharacterTextSplitter(
        chunk_size=500,
        chunk_overlap=50,
        length_function=len,
    )
    chunks = text_splitter.split_text(full_text)

    # DBへの登録
    for i, chunk in enumerate(chunks):
        embedding = client.embeddings.create(
            input=chunk, model="text-embedding-3-small"
        ).data[0].embedding

        collection.add(
            ids=[f"{os.path.basename(file_path)}_{i}"],
            embeddings=[embedding],
            documents=[chunk],
            metadatas=[{"source": file_path, "chunk_id": i}]
        )
    print(f"{len(chunks)}個のチャンクを登録しました。")

def ask_rag(question):
    # 1. 質問をベクトル化
    q_embedding = client.embeddings.create(
        input=question, model="text-embedding-3-small"
    ).data[0].embedding

    # 2. 似た内容をDBから上位2件検索
    results = collection.query(
        query_embeddings=[q_embedding],
        n_results=2
    )

    # 3. 検索結果をコンテキストとして結合
    context = "\n".join(results['documents'][0])

    # 4. LLMに回答を依頼（System Promptの設計）
    prompt = f"""以下の参考資料に基づいて、質問に答えてください。
資料に答えがない場合は「分かりません」と答えてください。

【参考資料】
{context}

【質問】
{question}
"""

    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": prompt}]
    )
    return response.choices[0].message.content

# 実行例（適当なPDFを用意してパスを指定してください）
# process_pdf("my_manual.pdf")
# print(ask_rag("このマニュアルにおける注意点は何ですか？"))
```

このコードの肝は、`RecursiveCharacterTextSplitter`による分割戦略です。
単純に文字数で切ると、文章の途中で意味が分断され、検索精度が著しく低下します。
このライブラリは「。 > \n > 空白」といった具合に、意味の区切りが良い場所を自動で見つけて切ってくれるため、RAGの実装では必須のテクニックです。

また、LLMのモデルに`gpt-4o-mini`を選択しているのは、RAGの最終回答生成において「高価なGPT-4oを使う必要がないケースが多い」からです。
コンテキストさえ適切に渡せていれば、miniでも十分正確な要約が可能です。
これでAPI代を1/10以下に抑えられます。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `RateLimitError` | OpenAIの無料枠超過、または短時間の呼び出しすぎ | クレジットをチャージするか、`time.sleep(1)`をループに入れる |
| `pypdf`でテキストが取れない | PDFが画像（スキャンデータ）になっている | `pytesseract`などのOCRライブラリを併用する必要がある |
| 検索結果が的外れ | チャンクサイズが不適切、またはEmbeddingモデルの不一致 | `chunk_size`を1000程度に広げる。登録時と検索時のモデル名を確認 |

## 次のステップ

この記事の内容をマスターしたら、次は「精度改善」の沼へ飛び込みましょう。
今回実装したのは「ナイーブRAG」と呼ばれる最もシンプルな形ですが、実務ではこれだけでは足りない場面が出てきます。

具体的には、以下の3点に挑戦してみてください。
1. **ハイブリッド検索の実装**: ベクトル検索だけでなく、キーワード検索（BM25）を組み合わせることで、専門用語や固有名詞への一致率を高められます。
2. **リランキング（再ランク付け）**: DBから多めに（例えば20件）取得し、その後`Cohere Rerank`などのモデルを使って、本当に重要な上位5件に絞り込む手法です。これだけで回答精度が劇的に上がります。
3. **ローカルLLMへの差し替え**: `Ollama`を使って、OpenAIを使わずに全てを自分のPC内で完結させる構成です。セキュリティが厳しい企業の案件では必須のスキルになります。

RAGは「作って終わり」ではなく、文書の質、分割の仕方、検索の戻し方の3つを地道にチューニングし続ける分野です。
まずは今回作成したスクリプトに、自分の日記や仕事のメモを100ファイルくらい突っ込んで、どこまで答えられるか遊んでみてください。
その「違和感」が、次の技術的成長の種になります。

## よくある質問

### Q1: 大量のPDF（数千枚）を処理する場合の注意点は？

APIのレートリミットに必ず当たります。`tenacity`などのライブラリを使ってリトライ処理を組み込むのと、PDFのパースを`multiprocessing`で並列化することを検討してください。また、DBの永続化先をSQLiteベースのChromaDBではなく、より堅牢なQdrantやPineconeへ移行するタイミングです。

### Q2: セキュリティ上、クラウドAPIが使えない場合はどうすれば？

埋め込みモデルを`HuggingFaceEmbeddings`（`intfloat/multilingual-e5-small`など）に、LLMを`Ollama`経由の`Llama 3`や`Gemma 2`に差し替えれば、完全にオフラインで動作可能です。今回のコードの`client.embeddings`と`client.chat.completions`の部分を書き換えるだけで対応できます。

### Q3: 検索精度がどうしても上がりません。何を見るべきですか？

まずは「DBから正しく関連文章が引けているか」を、LLMに渡す前の段階でプリントして確認してください。文章が引けていないならチャンク分割やEmbeddingの改善、文章は正しいのに回答がダメならプロンプトやLLMの性能（gpt-4o-miniからgpt-4oへ）を疑うという切り分けが鉄則です。

---
**1. X投稿用ツイート本文 (TWEET_TEXT)**
**2. アフィリエイト商品情報 (AFFILIATE_CONTEXT)**

**3. SNS拡散用ハッシュタグ (HASHTAGS)**
**4. SEOタグ (SEO_TAGS)**
**5. URLスラッグ (SLUG)**

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">RTX 4060 Ti 16GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">VRAM 16GBでローカルLLMへの拡張を検討する際の現実的なエントリーモデル</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

---

## あわせて読みたい

- [PythonとLlamaIndexで作るRAG入門：手元のPDFを即戦力AIにするやり方](/posts/2026-10-10-llamaindex-rag-tutorial-local-pdf-search/)
- [OllamaとOpen WebUIを連携させ、完全にオフラインで動作する「プライベートChatGPT環境」を構築します。](/posts/2026-07-20-ollama-open-webui-local-llm-tutorial/)
- [Qdrant 使い方 Python ベクトルデータベース入門](/posts/2026-09-19-python-qdrant-vector-database-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "大量のPDF（数千枚）を処理する場合の注意点は？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "APIのレートリミットに必ず当たります。tenacityなどのライブラリを使ってリトライ処理を組み込むのと、PDFのパースをmultiprocessingで並列化することを検討してください。また、DBの永続化先をSQLiteベースのChromaDBではなく、より堅牢なQdrantやPineconeへ移行するタイミングです。"
      }
    },
    {
      "@type": "Question",
      "name": "セキュリティ上、クラウドAPIが使えない場合はどうすれば？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "埋め込みモデルをHuggingFaceEmbeddings（intfloat/multilingual-e5-smallなど）に、LLMをOllama経由のLlama 3やGemma 2に差し替えれば、完全にオフラインで動作可能です。今回のコードのclient.embeddingsとclient.chat.completionsの部分を書き換えるだけで対応できます。"
      }
    },
    {
      "@type": "Question",
      "name": "検索精度がどうしても上がりません。何を見るべきですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "まずは「DBから正しく関連文章が引けているか」を、LLMに渡す前の段階でプリントして確認してください。文章が引けていないならチャンク分割やEmbeddingの改善、文章は正しいのに回答がダメならプロンプトやLLMの性能（gpt-4o-miniからgpt-4oへ）を疑うという切り分けが鉄則です。 --- 1. X投稿用ツイート本文 (TWEETTEXT) 2. アフィリエイト商品情報 (AFFILIATECONTEXT) 3. SNS拡散用ハッシュタグ (HASHTAGS) 4. SEOタグ (SEOTAGS) 5. URLスラッグ (SLUG) {{< rawhtml >}} <div style=\"border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa\"> <p style=\"margin:0 0 4px;font-size:13px;color:#888\">📦 この記事に関連する商品（楽天メインで価格確認）</p> <strong style=\"font-size:16px\">RTX 4060 Ti 16GB</strong> <p style=\"color:#555;margin:8px 0;font-size:14px\">VRAM 16GBでローカルLLMへの拡張を検討する際の現実的なエントリーモデル</p> <div style=\"display:flex;gap:8px;flex-wrap:wrap\"> <a href=\"https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold\">楽天で価格を見る</a> <a href=\"https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold\">Amazonでも確認</a> </div> <p style=\"margin:8px 0 0;font-size:11px;color:#aaa\">※アフィリエイトリンクを含みます</p> </div> {{< /rawhtml >}} ---"
      }
    }
  ]
}
</script>

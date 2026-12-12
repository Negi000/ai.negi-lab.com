---
title: "Pythonで作るRAG入門 自社ドキュメント検索の実装方法"
date: 2026-12-12T00:00:00+09:00
slug: "python-rag-tutorial-local-faiss-search"
cover:
  image: "/images/posts/2026-12-12-python-rag-tutorial-local-faiss-search.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "LangChain"
  - "FAISS"
  - "OpenAI API"
  - "ベクトルデータベース"
---
**所要時間:** 約45分 | **難易度:** ★★★☆☆

## この記事で作るもの

自分のPC内にある複数のPDFファイルを読み込み、その内容に基づいて質問に答える「ローカル検索型RAGシステム」をPythonで構築します。
OpenAIのAPIを最小限に使いつつ、検索基盤（ベクトルデータベース）は自分のPC内で完結させるため、ランニングコストを極限まで抑えた実用的な構成です。
Pythonの基本的な文法がわかれば、コピー＆ペーストと微調整だけで、業務で使えるレベルのプロトタイプが完成します。

## 先に確認するスペック・料金

今回の構成では、文章のベクトル化と検索にローカルPCのリソースを、回答の生成にOpenAIのAPI（GPT-4o mini）を使用します。

ハードウェアは、一般的なビジネスノートPC（Core i5 / メモリ8GB以上）があれば十分に動作します。
大量のドキュメント（数千ページ単位）を高速に処理したい場合は、VRAM 8GB以上のGPU（RTX 3060以上）があると、埋め込み処理が数倍速くなります。
私のようにRTX 4090を2枚挿ししている環境であれば、数万件のチャンク化も一瞬ですが、個人利用ならMacBook AirのM2/M3モデルなどでも、メモリが16GBあれば快適そのものです。

料金面では、OpenAIの「text-embedding-3-small」という埋め込みモデルを使います。
これは100万トークンあたり約$0.02という破格の安さで、一般的なPDF 100枚分を処理しても1円にも満たない金額です。
回答生成に使うGPT-4o miniも非常に安価なため、月額$20のサブスクに加入せずとも、従量課金で月数百円もあれば十分に運用できます。

## なぜこの方法を選ぶのか

RAG（検索拡張生成）を実現する方法は、PineconeやWeaviateといったクラウド型のベクトルデータベースを使う方法もあります。
しかし、私はあえて「FAISS（Facebook AI Similarity Search）」をローカルで動かす構成を推奨します。

最大の理由は「データのコントロール権」と「コスト」です。
クラウドDBは設定が楽ですが、無料枠を超えると月額数千円〜数万円の固定費が発生します。
また、社内の機密ドキュメントの「ベクトルデータ」を外部サーバーに預けることに抵抗がある現場も多いはずです。
FAISSなら、インデックスをローカルファイルとして保存できるため、バックアップも移行もフォルダをコピーするだけで済みます。
実務において、この「ブラックボックスを作らない」という判断は、後のデバッグ効率を大きく左右します。

## Step 1: 環境を整える

まずは必要なライブラリをインストールします。
Python 3.9以上がインストールされていることを前提とします。

```bash
pip install langchain langchain-openai langchain-community faiss-cpu pypdf tiktoken python-dotenv
```

各ライブラリの役割を説明します。
`langchain`はAIアプリを構築するためのフレームワーク、`langchain-openai`はOpenAI APIを使いやすくするためのアダプターです。
`faiss-cpu`が今回の肝となるベクトル検索エンジンで、GPU版もありますが、まずはセットアップが容易なCPU版を使います。
`pypdf`はPDFからテキストを抽出するために必要で、`tiktoken`はOpenAIのモデルが扱うトークン数を計算するために裏側で使用されます。

⚠️ **落とし穴:**
Windows環境で `faiss-cpu` をインストールする際、稀にMicrosoft Visual C++ Redistributableが不足していてエラーが出ることがあります。
その場合は、エラーメッセージに従ってランタイムをインストールするか、Anaconda環境を使用すると回避しやすいです。

## Step 2: 基本の設定

プロジェクトのルートディレクトリに `.env` ファイルを作成し、OpenAIのAPIキーを記述します。
コード内に直接キーを書き込むのは、セキュリティ上絶対に避けなければなりません。

```text
OPENAI_API_KEY=sk-xxxx...（あなたのAPIキー）
```

次に、Pythonスクリプトの初期設定を行います。

```python
import os
from dotenv import load_dotenv
from langchain_openai import OpenAIEmbeddings, ChatOpenAI

# .envファイルから環境変数を読み込む
load_dotenv()

# APIキーが正しく読み込まれているか確認
if not os.getenv("OPENAI_API_KEY"):
    raise ValueError("APIキーが設定されていません。.envファイルを確認してください。")

# モデルの初期化
# 回答生成用：コストパフォーマンス重視でgpt-4o-miniを選択
llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

# ベクトル化用：安価で高性能なtext-embedding-3-smallを選択
embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
```

`temperature=0` に設定しているのは、RAGにおいて「事実に基づいた回答」を求めるためです。
AIに創造性を発揮させる必要はないので、最も確実な回答を返す設定にします。

## Step 3: 動かしてみる

ここでは、PDFを読み込んでベクトルデータベースを構築し、検索を行う最小限のコードを実装します。
`./docs` というフォルダを作成し、適当なPDFファイルを1つ入れておいてください。

```python
from langchain_community.document_loaders import PyPDFLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_community.vectorstores import FAISS

# 1. ドキュメントの読み込み
loader = PyPDFLoader("./docs/your_document.pdf")
pages = loader.load()

# 2. テキストの分割（チャンク化）
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=100,
    separators=["\n\n", "\n", "。", "、", " ", ""]
)
docs = text_splitter.split_documents(pages)

# 3. ベクトルデータベースの構築と保存
vectorstore = FAISS.from_documents(docs, embeddings)
vectorstore.save_local("faiss_index")

print(f"{len(docs)} 個のチャンクに分割してインデックスを作成しました。")
```

### 期待される出力

```
15 個のチャンクに分割してインデックスを作成しました。
```

ここで重要なのは `chunk_size` の設定です。
私はSIer時代、この値を適当に決めて精度が出ず、数週間悩んだことがあります。
1000文字程度に設定し、`chunk_overlap`（重なり）を100文字程度持たせることで、文章の文脈が途切れるのを防ぐのがRAGの鉄則です。

## Step 4: 実用レベルにする

単に検索するだけでなく、検索結果をAIに渡して回答させる「Chain」を構築します。
これがRAGの完成形です。

```python
from langchain.chains import create_retrieval_chain
from langchain.chains.combine_documents import create_stuff_documents_chain
from langchain_core.prompts import ChatPromptTemplate

# 1. 保存したインデックスの読み込み
vectorstore = FAISS.load_local("faiss_index", embeddings, allow_dangerous_deserialization=True)

# 2. 検索の設定（上位3件を取得）
retriever = vectorstore.as_retriever(search_kwargs={"k": 3})

# 3. プロンプトの定義
system_prompt = (
    "あなたは誠実なアシスタントです。以下の提供されたコンテキストのみを使用して質問に答えてください。"
    "コンテキストに答えが含まれていない場合は『分かりません』と答えてください。"
    "推測で答えてはいけません。"
    "\n\n"
    "{context}"
)

prompt = ChatPromptTemplate.from_messages(
    [
        ("system", system_prompt),
        ("human", "{input}"),
    ]
)

# 4. チェーンの構築
question_answer_chain = create_stuff_documents_chain(llm, prompt)
rag_chain = create_retrieval_chain(retriever, question_answer_chain)

# 5. 質問の実行
query = "この資料に記載されているプロジェクトの期限はいつですか？"
response = rag_chain.invoke({"input": query})

print("--- 回答 ---")
print(response["answer"])
print("\n--- 参照元 ---")
for doc in response["context"]:
    print(f"Source: {doc.metadata['source']} (Page: {doc.metadata['page']})")
```

`allow_dangerous_deserialization=True` は、FAISSのインデックスを読み込む際に必要な設定です。
信頼できる自作ファイルのみを読み込む前提であれば、このフラグを立てる必要があります。

また、実務では `search_kwargs={"k": 3}` の値を調整することが多いです。
多すぎるとAIが混乱し、少なすぎると必要な情報が漏れます。
私の経験上、3〜5件が最もバランスが良いですね。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `ValidationError: 1 validation error for OpenAI` | APIキーが読み込めていない | `.env` のファイル名や記述内容を再確認。 |
| `ImportError: cannot import name 'FAISS'` | ライブラリの不足 | `pip install faiss-cpu` を実行。 |
| `IndexError: list index out of range` | PDFが空、または読み込めていない | `loader.load()` の戻り値が空でないか確認。パスが正しいかチェック。 |
| 回答が嘘をつく（ハルシネーション） | 検索結果に答えがない | プロンプトで「知らないことは答えない」と厳密に指示する。 |

## 次のステップ

ここまでで、ローカル検索型RAGの基礎は完成しました。
しかし、実務で運用するにはさらなる改善の余地があります。

1つ目は、**「ハイブリッド検索」の導入**です。
今回は「意味の近さ」で探すベクトル検索のみを使いましたが、製品番号や固有名詞などの「完全一致」が必要なケースでは、従来のキーワード検索（BM25など）を組み合わせる手法が効果的です。

2つ目は、**「評価」の自動化**です。
RAGの精度を上げるために、人間が毎回テストするのは限界があります。
Ragasなどのライブラリを使って、「生成された回答がどれくらい事実に基づいているか」を数値化することに挑戦してみてください。

3つ目は、**UIの実装**です。
Streamlitを使えば、今回書いたPythonコードをわずか20行程度の追加でブラウザから使えるチャットアプリに変換できます。
社内ツールとして公開するなら、そこがスタートラインになるでしょう。

## よくある質問

### Q1: PDF以外のファイル（WordやExcel）も読み込めますか？

はい、可能です。LangChainには `UnstructuredWordDocumentLoader` や `UnstructuredExcelLoader` などが用意されています。ただし、Excelは構造が複雑なため、一度CSVに変換してから読み込む方が検索精度は安定します。

### Q2: 会社で使う場合、データがOpenAIの学習に使われませんか？

API経由で送信されたデータは、デフォルトではモデルの学習には使用されないことがOpenAIの規約（API Data Usage Policy）で明記されています。ChatGPTの無料版とは扱いが異なるため、ビジネス利用でのハードルは低くなっています。

### Q3: ベクトルデータベースを再構築せずにドキュメントを追加できますか？

可能です。`vectorstore.add_documents([new_doc])` を使い、その後に `save_local` で上書き保存すれば、既存のインデックスに情報を追加できます。数万件規模になるまでは、毎回作り直すよりもこの方法が効率的です。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">RTX 4060 Ti 16GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">VRAM 16GBでローカルLLMや大規模な埋め込み処理も余裕を持って行えます</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

---

## あわせて読みたい

- [PythonとLangChainで自分専用のPDF検索AIチャットボットを作る方法](/posts/2026-06-28-local-rag-langchain-faiss-tutorial/)
- [PythonとFAISSで作るRAGパイプライン実装入門](/posts/2026-08-29-langchain-faiss-rag-tutorial-local-search/)
- [PythonとLangChainを使って、手元のPDFやテキストファイルを知識源として回答する「RAG（検索拡張生成）システム」をゼロから構築します。](/posts/2026-09-02-python-rag-local-implementation-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "PDF以外のファイル（WordやExcel）も読み込めますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "はい、可能です。LangChainには UnstructuredWordDocumentLoader や UnstructuredExcelLoader などが用意されています。ただし、Excelは構造が複雑なため、一度CSVに変換してから読み込む方が検索精度は安定します。"
      }
    },
    {
      "@type": "Question",
      "name": "会社で使う場合、データがOpenAIの学習に使われませんか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "API経由で送信されたデータは、デフォルトではモデルの学習には使用されないことがOpenAIの規約（API Data Usage Policy）で明記されています。ChatGPTの無料版とは扱いが異なるため、ビジネス利用でのハードルは低くなっています。"
      }
    },
    {
      "@type": "Question",
      "name": "ベクトルデータベースを再構築せずにドキュメントを追加できますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "可能です。vectorstore.adddocuments([newdoc]) を使い、その後に savelocal で上書き保存すれば、既存のインデックスに情報を追加できます。数万件規模になるまでは、毎回作り直すよりもこの方法が効率的です。 {{< rawhtml >}} <div style=\"border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa\"> <p style=\"margin:0 0 4px;font-size:13px;color:#888\">📦 この記事に関連する商品（楽天メインで価格確認）</p> <strong style=\"font-size:16px\">RTX 4060 Ti 16GB</strong> <p style=\"color:#555;margin:8px 0;font-size:14px\">VRAM 16GBでローカルLLMや大規模な埋め込み処理も余裕を持って行えます</p> <div style=\"display:flex;gap:8px;flex-wrap:wrap\"> <a href=\"https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold\">楽天で価格を見る</a> <a href=\"https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold\">Amazonでも確認</a> </div> <p style=\"margin:8px 0 0;font-size:11px;color:#aaa\">※アフィリエイトリンクを含みます</p> </div> {{< /rawhtml >}} ---"
      }
    }
  ]
}
</script>

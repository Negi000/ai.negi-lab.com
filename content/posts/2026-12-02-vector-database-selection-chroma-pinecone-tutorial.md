---
title: "ChromaとPineconeで始めるベクトルデータベース選定と実装入門"
date: 2026-12-02T00:00:00+09:00
slug: "vector-database-selection-chroma-pinecone-tutorial"
cover:
  image: "/images/og-default.png"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Pinecone 使い方"
  - "Chroma 使い方"
  - "Python RAG 実装"
  - "ベクトルデータベース 選定"
---
**所要時間:** 約40分 | **難易度:** ★★☆☆☆

## この記事で作るもの

- ローカル環境（Chroma）とクラウド環境（Pinecone）の両方で動作する、セマンティック検索可能なPythonスクリプト
- データのベクトル化から保存、類似度検索までを一気通貫で行うプロトタイプ
- 候補をカテゴリで絞るメタデータフィルタリング

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">Mac mini 32GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">メモリを多く使う別の開発用途での候補です。この記事の少量データの検証に、32GB RAMや専用GPUは必要ありません。</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMac%2520mini%252032GB%2520Apple%2520Silicon%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMac%2520mini%252032GB%2520Apple%2520Silicon%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=Mac%20mini%2032GB%20Apple%20Silicon&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

前提知識として、Pythonの基本的な文法と、OpenAIなどのAPIを叩いた経験があることを想定しています。

## 保存先と料金を先に確認する

| 構成 | 保存する場所 | 外に送るもの |
| --- | --- | --- |
| Chroma ＋ OpenAI | 原文とベクトルをローカルのディスクに保存 | 原文と検索文を OpenAI Embeddings API に送信 |
| Pinecone ＋ OpenAI | ベクトルとカテゴリを Pinecone に保存 | 原文と検索文を OpenAI に送信。ベクトルとカテゴリは Pinecone に送信 |

Chroma 自体にクラウド利用料はかかりませんが、**このサンプルの埋め込みは外部APIであり、オフラインでは使えず、利用量に応じて料金がかかります**。検証には架空のテキストを使い、機密文書や個人情報は送らないでください。完全ローカルにするには、埋め込みもローカルモデルに差し替え、同じモデルで文書と検索文をベクトル化し直します。

Pinecone は 2026年12月2日の公式料金で、Starter が無料（保存容量2GB、最大5インデックス、月間読み書き上限あり）、Builder が月額20米ドル、Standard が月額最低50米ドルです。Pinecone と OpenAI の課金は別です。[Pinecone 公式料金](https://www.pinecone.io/pricing/)・[OpenAI Embeddings ガイド](https://developers.openai.com/api/docs/guides/embeddings)

## Step 1: 環境を整える

Python 3.11 の仮想環境を作り、有効化してから実行します。IDE を使う場合は、作成した仮想環境をインタープリターに指定します。

~~~bash
python -m venv .venv
python -m pip install chromadb openai python-dotenv
# Pinecone も試す場合だけ
python -m pip install "pinecone>=10,<11"
~~~

Pinecone のパッケージ名は [公式SDK](https://docs.pinecone.io/reference/sdks/python/overview) の通り `pinecone` です。Pinecone を使わない場合はインストールもキーの取得も不要です。

## Step 2: APIキーを設定する

プロジェクトの `.env` に `OPENAI_API_KEY=...` を設定し、`.env` を Git の管理対象外にしてください。

Pinecone を試す場合のみ、管理画面で検証専用の Dense インデックスを作成し、次元は **1536**、類似度は **cosine** を選びます。インデックスが利用可能になったら、`.env` に `PINECONE_API_KEY=...` と `PINECONE_INDEX_HOST=...`（管理画面のインデックスホスト）も追加します。既存の本番インデックスは使わないでください。

## Step 3: 2件の架空データで検索する

次のコードを `vector_search.py` に保存します。検索例は2件の疎通確認であり、実データでの検索精度を保証するものではありません。

~~~python
import argparse
import os
import time

from dotenv import load_dotenv
from openai import OpenAI

MODEL = "text-embedding-3-small"
RECORDS = [
    ("garden-01", "苗には朝の涼しい時間帯に水を与えます。", "garden"),
    ("books-01", "図書館の返却ボックスは正面入口の横にあります。", "library"),
]
QUERY = "植物への水やりはいつがいい？"


def embeddings(client, texts):
    response = client.embeddings.create(model=MODEL, input=texts)
    return [item.embedding for item in sorted(response.data, key=lambda item: item.index)]


def search_chroma(rows, vectors, query_vector):
    import chromadb

    collection = chromadb.PersistentClient(path="./chroma_db").get_or_create_collection(
        name="vector-guide-openai-small",
        configuration={"hnsw": {"space": "cosine"}},
        embedding_function=None,
    )
    collection.upsert(
        ids=[row[0] for row in rows],
        embeddings=vectors,
        documents=[row[1] for row in rows],
        metadatas=[{"category": row[2]} for row in rows],
    )
    nearest = collection.query(query_embeddings=[query_vector], n_results=1)
    filtered = collection.query(
        query_embeddings=[query_vector], n_results=1, where={"category": "garden"}
    )
    print("最近傍:", nearest["documents"][0])
    print("カテゴリ garden:", filtered["documents"][0])


def search_pinecone(rows, vectors, query_vector):
    from pinecone import Pinecone

    client = Pinecone(api_key=os.environ["PINECONE_API_KEY"])
    index = client.index(host=os.environ["PINECONE_INDEX_HOST"])
    namespace = "vector-guide-demo"
    index.upsert(
        namespace=namespace,
        vectors=[
            {"id": row[0], "values": vector, "metadata": {"category": row[2]}}
            for row, vector in zip(rows, vectors)
        ],
    )
    matches = []
    for attempt in range(5):
        if attempt:
            time.sleep(2)
        matches = index.query(
            namespace=namespace,
            vector=query_vector,
            top_k=1,
            filter={"category": {"$eq": "garden"}},
            include_metadata=True,
        ).matches
        if matches:
            break
    texts_by_id = {row[0]: row[1] for row in rows}
    if not matches:
        print("制限時間内に検索結果を取得できませんでした。")
        return
    for match in matches:
        print(match.id, texts_by_id.get(match.id, "サンプル原文なし"))


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--backend", choices=["chroma", "pinecone"], default="chroma")
    args = parser.parse_args()
    load_dotenv()
    required = ["OPENAI_API_KEY"]
    if args.backend == "pinecone":
        required += ["PINECONE_API_KEY", "PINECONE_INDEX_HOST"]
    missing = [key for key in required if not os.environ.get(key)]
    if missing:
        parser.error("未設定: " + ", ".join(missing))

    vectors = embeddings(OpenAI(), [row[1] for row in RECORDS] + [QUERY])
    search = search_chroma if args.backend == "chroma" else search_pinecone
    search(RECORDS, vectors[:-1], vectors[-1])


if __name__ == "__main__":
    main()
~~~

~~~bash
python vector_search.py
# クラウド側も試す場合のみ
python vector_search.py --backend pinecone
~~~

Chroma のカテゴリ付き検索では `garden-01` の原文が表示されます。Chroma の [upsert](https://docs.trychroma.com/docs/collections/update-data) は同じIDを更新するので、サンプルを繰り返しても同じIDの古い本文が残りません。検索モデルを変えるときは、別コレクションで文書と検索文を同じモデルにそろえてください。OpenAI の `text-embedding-3-small` のデフォルト出力は **1536次元**です。

## Step 4: クラウドで使うときの注意点

- この例は Pinecone に原文を保存せず、返却IDからローカルの原文を引いています。実運用でも、アクセス制御された文書ストアからIDで取得する方法があります。原文をメタデータに含めるなら、その原文も Pinecone に送信されます。
- Pinecone では、書き込み直後の検索に更新が反映されないことがあります。サンプルは検索だけを最大5回試しますが、既存IDが返っても最新の書き込みが反映された証拠にはなりません。更新直後の結果を保証する必要がある場合は、[データ反映の確認方法](https://docs.pinecone.io/guides/data/check-data-freshness)を使って反映を確認してください。
- カテゴリフィルターは候補を絞るための機能です。これだけを利用者間のアクセス制御に使わないでください。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `Dimension mismatch` | モデルの出力次元数とDBの設定が異なる | この例は1536。モデルや出力設定を変えた場合は次元数を確認 |
| `未設定` | 必要な環境変数が見つからない | `.env` の変数名と保存場所を確認 |
| `Pinecone 401 Unauthorized` | APIキーが無効または対象プロジェクトが違う | キーとインデックスホストが同じプロジェクトのものか確認 |

## 次のステップ

ここまでで、ベクトルデータベースの基本的な操作と選定基準はマスターしました。
次に挑戦すべきは「ハイブリッド検索」の実装です。
ベクトル検索は「意味」を捉えるのは得意ですが、固有名詞や製品型番（例：「RTX 4090」）の完全一致検索には意外と弱いです。

これを補うために、従来のキーワード検索（BM25）とベクトル検索を組み合わせる手法が、現在のRAG（検索拡張生成）の主流です。
Pineconeはこのハイブリッド検索をサポートしています。
また、LangChainやLlamaIndexといったフレームワークを使い、この記事で書いた低レイヤーな処理をどう抽象化できるかを試してみてください。
自分で一度「生」のクライアントを叩いた経験があれば、フレームワークの中で何が起きているか手に取るようにわかるはずです。

## よくある質問

### Q1: Chromaで保存したデータが、スクリプトを終了すると消えてしまいます。

`chromadb.Client()`を使っていませんか？これはインメモリ動作なので終了時に消えます。本文のコードのように`PersistentClient(path="./path")`を使うことで、指定したディレクトリにデータが永続化されます。

### Q2: 検索精度が思ったより上がりません。どうすればいいですか？

原因の多くはDBではなく、データの「区切り方（チャンキング）」にあります。1つのデータが長すぎると意味が分散してしまいます。1つのベクトルには、1つの意味のまとまり（300〜500文字程度）を込めるように分割してみてください。

### Q3: Pineconeは無料枠で十分ですか？それとも課金すべきですか？

小規模な検証では Starter から始め、2GB の保存上限、最大5インデックス、月間読み書き上限を確認してください。2026年12月2日時点で Builder は月額20米ドル、Standard は月額最低50米ドルです。OpenAI の埋め込みAPI利用料は別です。

---

## あわせて読みたい

- [PineconeとPythonで作る実用的なベクトル検索基盤の構築手順](/posts/2026-10-22-pinecone-vector-db-python-guide/)
- [Pythonで自社文書を即座に検索できるRAGパイプラインをローカル実装する方法](/posts/2026-10-13-python-rag-local-chromadb-tutorial/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Chromaで保存したデータが、スクリプトを終了すると消えてしまいます。",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "chromadb.Client()を使っていませんか？これはインメモリ動作なので終了時に消えます。本文のコードのようにPersistentClient(path=\"./path\")を使うことで、指定したディレクトリにデータが永続化されます。"
      }
    },
    {
      "@type": "Question",
      "name": "検索精度が思ったより上がりません。どうすればいいですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "原因の多くはDBではなく、データの「区切り方（チャンキング）」にあります。1つのデータが長すぎると意味が分散してしまいます。1つのベクトルには、1つの意味のまとまり（300〜500文字程度）を込めるように分割してみてください。"
      }
    },
    {
      "@type": "Question",
      "name": "Pineconeは無料枠で十分ですか？それとも課金すべきですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "小規模な検証では Starter から始め、2GB の保存上限、最大5インデックス、月間読み書き上限を確認してください。2026年12月2日時点で Builder は月額20米ドル、Standard は月額最低50米ドルです。OpenAI の埋め込みAPI利用料は別です。"
      }
    }
  ]
}
</script>

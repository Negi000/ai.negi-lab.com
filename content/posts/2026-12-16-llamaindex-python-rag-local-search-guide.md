---
title: "LlamaIndex入門：ダミー文書で試すクラウド利用のRAG"
date: 2026-12-16T00:00:00+09:00
slug: "llamaindex-python-rag-local-search-guide"
description: "検索用インデックスの保存先と、文書がAPIに送られる場所を分けて理解します。"
cover:
  image: "/images/posts/2026-12-16-llamaindex-python-rag-local-search-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "LlamaIndex 使い方"
  - "RAG Python 入門"
  - "ローカル検索 実装"
  - "OpenAI API 連携"
---
**この例は完全ローカルではありません。** インデックスをPCに保存しても、下の設定では文書や質問の一部がOpenAI APIへ送られます。社内文書、履歴書、個人情報は入力せず、この例の架空データだけでお試しください。

## どこで何を処理するか

| 工程 | この例での処理 |
| --- | --- |
| 読み込み・検索用インデックス | Pythonで文書を用意し、インデックスはPCのメモリ内に作成 |
| 埋め込み（文章のベクトル化） | 文書の断片と検索時の質問をOpenAI APIへ送信 |
| 回答生成 | 質問と検索で選ばれた文書の断片をOpenAI APIへ送信 |

LlamaIndexでは埋め込みを指定しない場合も、標準設定でOpenAIの埋め込みが使われます。送信先を見落とさないよう、この例では埋め込みモデルと回答モデルの両方を明示します。[LlamaIndex公式：埋め込み](https://developers.llamaindex.ai/python/framework/module_guides/models/embeddings/)

## 架空の文書で試す

Pythonの仮想環境で次のライブラリをインストールします。OpenAI APIを利用できるアカウントが必要で、利用量に応じて料金が発生し得ます。APIキーはコードに書かず、実行環境の `OPENAI_API_KEY` に設定してください。

```bash
python -m pip install llama-index-core llama-index-embeddings-openai llama-index-llms-openai
```

以下を `app.py` として保存し、`python app.py` で実行します。PC内のファイルを勝手に読み込まないよう、文書はサンプルの1件だけに限定しています。

```python
from llama_index.core import Document, Settings, VectorStoreIndex
from llama_index.embeddings.openai import OpenAIEmbedding
from llama_index.llms.openai import OpenAI

Settings.embed_model = OpenAIEmbedding(model="text-embedding-3-small")
Settings.llm = OpenAI(model="gpt-4o-mini")

sample = Document(text="架空の青空文庫店は、金曜日だけ19時に閉店します。")
index = VectorStoreIndex.from_documents([sample])
response = index.as_query_engine().query("金曜日は何時に閉店しますか？")
print(response)
```

期待する答えは「19時」です。生成された答えが正しいかは元の文書と照らしてください。このコードはインデックスをディスクに保存しません。後からローカル保存を追加しても、APIへの送信経路は変わりません。

## 文書を外部に出さない構成にするには

埋め込みと回答生成の**両方**をローカルモデルに切り替え、外部の文書解析・再ランキング・ログ送信も使っていないことを確認します。まずはダミー文書を使い、実行時に外部へ送信しない構成かを確かめてから、取り扱いが許可された文書に進んでください。[LlamaIndex公式：ローカルモデルで始める](https://developers.llamaindex.ai/python/framework/getting_started/starter_example_local/)

*訂正：旧版は「ローカルRAG」としながら機密文書を例に挙げていました。本例ではOpenAI APIへテキストが送られるため、説明と例を差し替えました。*

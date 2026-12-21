---
title: "LlamaIndexとChromaのRAGはローカル？ 文書がAPIに送られる条件"
date: 2026-12-21T00:00:00+09:00
slug: "llamaindex-local-rag-tutorial-chromadb"
cover:
  image: "/images/posts/2026-12-21-llamaindex-local-rag-tutorial-chromadb.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "LlamaIndex 使い方"
  - "RAG ローカル実装"
  - "ChromaDB Python"
  - "ベクトルデータベース 入門"
---

**訂正（2026年12月21日）：** 初版では、文書のベクトル化がローカルで完結するかのように説明し、社内文書を入力例に挙げていました。掲載した構成では、文書の断片をOpenAIの埋め込みAPIに送ります。お詫びして訂正します。試すときは、機密情報や個人情報を含まないダミー文書だけを使ってください。

## ローカルなのはどこまで？

RAGは、文書を検索して見つけた箇所を回答モデルに渡す仕組みです。モデルに文書を追加学習させるわけではありません。初版の構成では、Chromaの保存とベクトル検索はPC上で行いますが、次の処理は外部APIを使います。

| 処理 | APIに送る内容 |
| --- | --- |
| 文書の登録（`OpenAIEmbedding`） | 文書を分割したテキスト |
| 質問の検索（`OpenAIEmbedding`） | ベクトル化する質問文 |
| 回答の生成（OpenAIの回答モデル） | 質問文と、回答の根拠に使う検索結果の本文 |

Chromaをローカルに置いても、このAPI送信は止まりません。また、構成によってはChromaの保存先にベクトルだけでなく文書の断片やメタデータも残ります。

## ダミー文書で試すには

実際の手順は、[LlamaIndex入門：ダミー文書で試すクラウド利用のRAG](/posts/llamaindex-python-rag-local-search-guide/)を参照してください。たとえば「架空の文具店は水曜定休」という短いファイルを作り、「定休日は何曜日？」と質問すれば、実在のデータを使わずに流れを確認できます。

## 外部に送らない構成にするには

回答モデルだけをOllamaやllama.cppに替えても、`OpenAIEmbedding`が残っていれば文書の断片と質問文はAPIへ送られます。外部送信を避けるには、埋め込みモデルと回答モデルの両方をローカルで実行し、ローカルの埋め込みモデルで索引を作り直してください。文書の解析や再ランキング、ログ・トレースの送信先も確認し、ダミー文書を使って外向き通信がないことを確かめるまでは、機密文書を入れないでください。

参考：[LlamaIndex公式ドキュメント：Privacy and Security](https://developers.llamaindex.ai/python/framework/understanding/privacy/)

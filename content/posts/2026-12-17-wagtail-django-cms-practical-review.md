---
title: "Wagtail CMS入門：StreamFieldと複数サイト運用の違い"
date: 2026-12-17T00:00:00+09:00
slug: "wagtail-django-cms-practical-review"
description: "DjangoベースのWagtailで編集画面とページ構造を設計する方法、複数サイトの共有と顧客ごとの分離の違いを公式資料から整理します。"
cover:
  image: "/images/posts/2026-12-17-wagtail-django-cms-practical-review.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Tools"
tags:
  - "Wagtail CMS 使い方"
  - "Django CMS 比較"
  - "Python CMS おすすめ"
  - "StreamField 解説"
---

WagtailはDjangoベースのCMSです。ページの構造を開発者がコードで決め、編集者は管理画面で文章や画像を組み合わせます。**同じ編集チームで複数のサイトを管理することと、顧客ごとにデータを隔離することは別です。** この記事は公式資料に基づく導入判断の整理で、移行や性能の実測はしていません。

## StreamFieldで編集の自由度を決める

[StreamField](https://docs.wagtail.org/en/stable/topics/streamfield.html)では、見出し・本文・画像などを型付きブロックとして定義できます。たとえば製品ページなら、見出し、画像、仕様表を許可し、各ブロックの表示はテンプレートで管理します。編集者は許可されたブロックを並べ替えられますが、ページ全体の設計を自由に変える仕組みではありません。既存コンテンツを移すなら、代表的なページを1つ選び、下書き、プレビュー、公開、既存URLの扱いまで試してから移行範囲を決めると判断しやすくなります。

## 複数サイトと顧客ごとの分離は別

| 目的 | 検討する構成 |
| --- | --- |
| 一つの組織で複数ドメインを運用し、編集基盤や素材を共有する | Wagtail標準のマルチサイト |
| 顧客ごとに利用者・記事・画像・バックアップの境界が必要 | 設定、DB、メディアとそのアクセス権、実行プロセスを分けた複数インスタンス |

標準のマルチサイトでは、ホスト名とポートをページツリーのルートに対応させます。管理画面、DB、メディア基盤は共有されます。グループで編集範囲の一部を制御できますが、ユーザー管理やワークフローなどはすべてがサイト単位に分離されるわけではありません。Wagtailは単一インスタンスでの完全なマルチテナンシーを標準提供していません。[Wagtail公式の構成比較](https://docs.wagtail.org/en/stable/advanced_topics/multi_site_multi_instance_multi_tenancy.html)

顧客ごとに分けるなら、設定ファイルだけで判断せず、権限・ファイルの配信先・バックアップや復元の範囲まで確認します。別々に運用する分、更新や監視の手間は増えます。

## 公開通知と下書き保存を区別する

`page_published` はページのリビジョンが**公開されたとき**のシグナルです。下書き保存の通知としては使えません。[Wagtailのシグナル一覧](https://docs.wagtail.org/en/stable/reference/signals.html)を参照してください。また、公開や保存をきっかけに未公開の本文を外部AIへ自動転送する構成は前提にしません。

ヘッドレス構成を試す場合、[API v2](https://docs.wagtail.org/en/stable/advanced_topics/api/v2/usage.html)は設定して使う公開向けの読み取りAPIです。公開する項目を明示し、編集用APIや顧客間のアクセス制御の代わりにはしないでください。

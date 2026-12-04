---
title: "QA.techのモバイルテスト：iOS・Androidの準備と料金"
date: 2026-12-04T00:00:00+09:00
slug: "ai-mobile-testing-qa-tech-comprehensive-review"
description: "QA.techの入力形式、iOS Simulator用ビルドとAndroid APKの準備、料金と試用時に確認したい点を公式資料から整理します。"
cover:
  image: "/images/posts/2026-12-04-ai-mobile-testing-qa-tech-comprehensive-review.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Tools"
tags:
  - "AI Mobile Testing"
  - "QA Tech"
  - "回帰テスト"
  - "モバイルアプリ テスト 自動化"
---

この記事は公開ドキュメントをもとにした導入ガイドです。実機比較、動作速度、失敗率、工数削減は測定していません。料金・仕様は2026年12月4日に確認しました。

## 何ができる？

QA.techは、テストの目的を自然言語で書き、Webやモバイルアプリの操作を検証するクラウドサービスです。モバイルではビルドをAPIやCIからアップロードでき、どのビルドを試したかが結果に記録されます。[公式モバイル機能](https://qa.tech/product/mobile-testing)

既存のAppiumやXCUITestを一気に置き換えるより、画面の文言や配置が変わりやすい一連の流れを追加で確認する用途から試すのがおすすめです。細かな画像差分、正確な数値、毎回同じ手順で再現したい不具合は、決定的なテストも残します。

## iOS・Androidで用意するビルド

| 対象 | シミュレーター・エミュレーターで使うファイル | そのまま使えない形式 |
|---|---|---|
| iOS | iOS Simulator向けにビルドした `.app` を圧縮（`.zip` または `.tar.gz`） | 実機配布向けの `.ipa`、TestFlight |
| Android | `.apk` | Google Play配布向けの `.aab` |

iOSはXcodeでSimulatorをビルド先に選びます。ローカルのMacでもmacOSのCIでも構いません。Androidは、例えばGradleでテスト対象のAPKを生成します。ストア配布版と同じコミットからテスト版を作り、結果とコミットを対応づけておくと、古いビルドでの誤判定を防げます。[公式ビルドガイド](https://qa.tech/blog/mobile-build-for-automated-testing)

## 最初の1本を試す

1. ステージング用ビルドを用意し、公式手順に沿ってアップロードする。
2. まず1環境で、操作と合格条件を分けて記述する。例：「テストアカウントでログインし、商品を検索してカートに1個追加する。合格条件は、カートにその商品が1個あり、購入は確定していないこと」。
3. 同じビルドで数回試し、成功率だけでなく、失敗理由を追えるか、再試行に何クレジットかかるかを確認する。その後にCI連携を検討する。

本番の認証情報や顧客データは入れず、テストアカウントと非本番の接続先を使ってください。アップロードするビルドや画面に何が含まれるか、保存期間や削除条件も確認します。

## 料金と必要な機材

公式の[料金表](https://qa.tech/pricing)では、無料トライアルは10クレジット、Starterは月額89米ドルで月50クレジット。GrowthとEnterpriseは個別見積もりです。クレジット数をそのまま実行回数とはみなせません。現行ページではモバイルの対象プランについて料金表とFAQの記述が一致しないため、契約前に利用したい実行環境とプランを確認してください。料金表ではStarterにモバイル実機は含まれません。

モバイルテスト自体はクラウドで実行します。iOS用ビルドを現在のmacOS環境やCIで作れるなら、テストのために新しいMacやGPUを買う必要はありません。

## よくある質問

### Q1：iOSのIPAやTestFlightをそのまま使えますか？

このシミュレーター経路では使えません。iOS Simulator向けにビルドした.appを圧縮してアップロードします。AndroidはAPKを使います。

### Q2：QA.techのためにMacを購入する必要はありますか？

テストの実行はクラウドです。iOS用の成果物をXcodeで作る工程にはmacOSが必要ですが、既存のMacやmacOSのCIでビルドできるなら、購入は前提ではありません。

### Q3：無料で試せますか？

公式料金表には10クレジットの無料トライアルがあります。クレジットは実行回数と同義ではないので、実際の消費量と対象プランの条件を確認してください。

---

## あわせて読みたい

- [IonRouter 使い方とレビュー：複数LLMのコストと速度を自動最適化するAIゲートウェイの実力](/posts/2026-03-11-ionrouter-review-llm-gateway-optimization/)
- [Refgrow 2.0 使い方とレビュー 開発工数を削減してリファラル機能を実装する方法](/posts/2026-03-16-refgrow-2-referral-system-review-api-guide/)
- [API Pick 使い方とレビュー：AIエージェントの外部知識アクセスを一本化する統合データAPIの真価](/posts/2026-02-26-api-pick-review-ai-agent-data-integration/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "iOSのIPAやTestFlightをそのまま使えますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "このシミュレーター経路では使えません。iOS Simulator向けにビルドした.appを圧縮してアップロードします。AndroidはAPKを使います。"
      }
    },
    {
      "@type": "Question",
      "name": "QA.techのためにMacを購入する必要はありますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "テストの実行はクラウドです。iOS用の成果物をXcodeで作る工程にはmacOSが必要ですが、既存のMacやmacOSのCIでビルドできるなら、購入は前提ではありません。"
      }
    },
    {
      "@type": "Question",
      "name": "無料で試せますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "公式料金表には10クレジットの無料トライアルがあります。クレジットは実行回数と同義ではないので、実際の消費量と対象プランの条件を確認してください。"
      }
    }
  ]
}
</script>

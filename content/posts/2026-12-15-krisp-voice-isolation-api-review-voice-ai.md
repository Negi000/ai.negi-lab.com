---
title: "Krisp Voice Isolation APIの使い方：クラウドAPIとSDKの違い"
date: 2026-12-15T00:00:00+09:00
slug: "krisp-voice-isolation-api-review-voice-ai"
description: "Krispのクラウド音声分離APIと自社環境で動くVIVA SDKの違い、APIキーをサーバーに置いたまま試す方法を解説します。"
cover:
  image: "/images/posts/2026-12-15-krisp-voice-isolation-api-review-voice-ai.jpg"
  alt: "Krispの音声分離を紹介するイメージ"
  relative: false
categories:
  - "AI Tools"
tags:
  - "Krisp"
  - "音声認識"
  - "Voice AI Agent"
---

Krisp Voice Isolation APIは、マイク音声から背景の騒音や別の人の声を抑えるための**クラウドAPI**です。音声はWebSocketでKrispに送られます。音声を自社環境から出せない場合は、同じAPIではなく、自社サーバーのCPUで処理できるVIVA SDKを検討してください。[Krisp公式：Voice Isolationの概要](https://developers-docs.krisp.ai/docs/voice-isolation-overview)

## APIとSDKの選び方

| 選択肢 | 処理する場所 | 向いている用途 |
| --- | --- | --- |
| Voice Isolation API | Krispのクラウド | 自前で音声分離モデルを運用せず、WebSocketで既存の音声処理に加えたい |
| VIVA SDK | 自社サーバー | 音声分離を自社環境で処理したい |
| RTC向けブラウザJS SDK | ブラウザの音声処理 | Web通話の音声にノイズフィルターを組み込みたい |

ブラウザJS SDKは別の製品経路です。公式手順ではDeveloper Portalからライブラリを取得し、`createNoiseFilter` でWeb Audioの処理に組み込みます。クラウドAPIをブラウザに移すためのSDKではありません。[Krisp公式：ブラウザJS SDKの導入](https://developers-docs.krisp.ai/docs/getting-started-js)

## まずは短いWAVで比較する

1. 実際の会話ではなく、外部サービスに送ってよいテスト音声を16 kHz・モノラル・16ビットPCMのWAVにします。
2. **長期のAPIキーはサーバー側だけ**に置き、WebSocket接続には短時間だけ使えるセッショントークンを発行します。ブラウザやモバイルアプリに渡すのはこのトークンだけです。[Krisp公式：認証](https://developers-docs.krisp.ai/docs/authentication)
3. [公式Pythonクイックスタート](https://developers-docs.krisp.ai/docs/quickstart-realtime-api)で変換前後を聴き比べます。音声認識に組み込むなら、同じ日本語音声を同じ認識モデルに通し、背景音による誤認識だけでなく、語頭や小声が欠けないかも比べます。

音声エージェントでは、音声分離を発話検出（VAD）や文字起こしの前に置く構成が候補です。採用はノイズの減り方だけでなく、日本から使う場合も含め、通信と認識を通した応答時間で判断します。音声がクラウドに出る条件や保持要件は導入前に確認してください。音声分離は、入力された発言の内容を検証したり、プロンプトインジェクションを防いだりする仕組みではありません。

## よくある質問

**Voice Isolation APIはオフラインで使えますか？**  
使えません。クラウド接続が必要です。外部へ音声を送れない場合は、自社運用向けVIVA SDKの動作・ライセンス条件を確認してください。

**日本語の文字起こしは必ず改善しますか？**  
保証はありません。静かな音声と雑音のある音声で、同じ認識モデルの出力を比較してください。

この記事は公式ドキュメントをもとにした導入ガイドです。実機での性能測定は行っていません。

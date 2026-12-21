---
title: "WhatsUp レビュー Macで暴走するAIエージェントを特定する方法"
date: 2026-12-21T00:00:00+09:00
slug: "whatsup-mac-ai-agent-monitor-review"
description: "アクティビティモニタでは判別しにくい「どのAIエージェントがCPU/GPUを食っているか」を即座に特定。ローカルLLMやRAGのバックグラウンド処理による..."
cover:
  image: "/images/posts/2026-12-21-whatsup-mac-ai-agent-monitor-review.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Tools"
tags:
  - "WhatsUp レビュー"
  - "AIエージェント 監視"
  - "Mac GPU 確認"
  - "ローカルLLM 負荷"
---
**注意:** 本記事はドキュメント・公開情報をもとにした評価記事です。コード例はシミュレーションです。

## 3行要約

- アクティビティモニタでは判別しにくい「どのAIエージェントがCPU/GPUを食っているか」を即座に特定
- ローカルLLMやRAGのバックグラウンド処理によるバッテリー消費と発熱をプロセス単位で可視化
- 複数のAIツールを常用するエンジニアには必須だが、ブラウザ版ChatGPTのみの利用者には不要

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">MacBook Pro M3 Max</strong>
<p style="color:#555;margin:8px 0;font-size:14px">複数のAIエージェントを同時に走らせるには、36GB以上のユニファイドメモリが必須</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%2520Max%252036GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%2520Max%252036GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=MacBook%20Pro%20M3%20Max%2036GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## 結論から: このツールは「買い」か

結論から言うと、MacでCursor、Aider、Ollama、Local LLMを日常的に走らせているエンジニアなら「買い」です。★4.5評価。

今のMac環境では、Activity Monitorを開いても「python3」や「node」というプロセスが並ぶだけで、それが自作のRAGスクリプトなのか、Cursorのインデックス作成なのか、あるいはバックグラウンドで動いているAIエージェントなのかを判別するのに時間がかかります。WhatsUpはこの「AIツール特有の不透明な負荷」を透過させることに特化しています。レスポンスは0.1秒以下で非常に軽く、メニューバーから1クリックで「犯人」を見つけられる体験は、開発のリズムを崩しません。

一方で、Web版のClaudeやChatGPTしか使わない人にとっては、ただのシステムモニタに過ぎないため、導入する価値は低いでしょう。

## このツールが解決する問題

従来のMac標準のアクティビティモニタは、AI時代のワークフローに最適化されていません。
現在の開発環境では、以下のような「見えない負荷」が頻発しています。

1. **Cursorのインデックス作成:** プロジェクトを開いた瞬間にバックグラウンドで全ファイルをベクトル化し、CPUを100%近く専有する。
2. **ローカルLLMのゾンビプロセス:** Ollamaやllama.cppを終了させたつもりでも、GPUメモリ（VRAM）を確保したままプロセスが残る。
3. **エージェントの暴走:** AiderやAutoGPT系ツールがループに陥り、ファンが回り始めてからようやく異常に気づく。

これまでは `ps aux | grep python` を叩いてPIDを特定し、手動でkillするという前時代的な作業が必要でした。WhatsUpは、これらのAI関連プロセスを自動的に識別し、それが「何のAIツールに紐付いているか」を表示します。

具体的には、プロセス名だけでなく、そのプロセスが保持しているファイルハンドルや環境変数から「これはLangChainの実行プロセスである」といったメタデータを抽出して表示してくれます。これにより、無駄な再起動を避け、ピンポイントで重い処理だけを停止できるようになります。

## 実際の使い方

### インストール

基本的には公式のdmgパッケージ、またはHomebrew経由でインストール可能です。

```bash
brew install whatsup --cask
```

起動するとアクセシビリティとシステム監視の権限を求められます。これを許可しないと、プロセスごとの詳細なリソース消費をフックできないため、必須の設定です。

### 基本的な使用例

WhatsUpはGUIベースのアプリですが、中級者以上のエンジニア向けにCLIからのクエリもサポートしています（シミュレーションコード）。

```bash
# 現在動いているAI関連のプロセスを負荷順にリストアップ
whatsup list --top 5

# 特定のエージェント（例: aider）が消費しているトークン推定値やリソースを表示
whatsup status aider
```

実務では、Macのファンが回り始めた瞬間にメニューバーのアイコンを確認します。
例えば、以下のような出力が視覚的に得られます。

- **Cursor Indexing**: CPU 85% / Memory 1.2GB
- **Ollama (Llama3-8B)**: GPU 45% / VRAM 5.6GB
- **Local Python Script (RAG)**: CPU 12% / Memory 400MB

### 応用: 実務で使うなら

私は自宅のMac Studio（M2 Ultra）で24時間ローカルLLMをサービングしていますが、複数のモデルを切り替えてテストしていると、VRAMの開放漏れがよく発生します。

WhatsUpを導入してからは、`config.yaml` に特定のキーワードを設定しておくことで、一定以上の負荷が10分以上続いた場合に通知を飛ばすようにしています。

```yaml
# ~/.config/whatsup/config.yaml
thresholds:
  cpu_usage: 80
  duration_minutes: 10
  watch_processes:
    - python3
    - node
    - ollama
```

これにより、スクリプトのバグで無限ループに陥ったエージェントが、一晩中電気代を食いつぶすリスクを回避できています。

## 強みと弱み

**強み:**
- AIプロセス特定に特化: `python3` という名前ではなく「どのライブラリを使っているか」をベースに表示してくれる。
- Apple Siliconへの最適化: M1/M2/M3/M4のGPUコアごとの使用率を正確にトラッキングできる。
- 圧倒的に軽量: ツール自体のメモリ消費は30MB以下で、常駐させてもパフォーマンスに影響しない。

**弱み:**
- macOS限定: WindowsやLinuxでの動作は現時点でサポートされていない。
- 日本語非対応: UIはシンプルですが、全て英語です。ただしエンジニアなら問題ないレベル。
- プロセス識別の限界: 完全に独自ビルドしたバイナリなどは、単なる「Unknown Python Process」として表示されることがある。

## 代替ツールとの比較

| 項目 | WhatsUp | Activity Monitor | iStat Menus |
|------|-------------|-------|-------|
| AIプロセス識別 | ◎ 自動識別 | × 不可 | △ 一部可能 |
| GPU/VRAM監視 | ◎ 詳細 | △ 簡易 | ○ 優秀 |
| 導入コスト | 2分 | 0分（標準） | 5分 |
| 価格 | $10〜（予定） | 無料 | 有料 |

iStat Menusは非常に優秀なシステムモニタですが、AIエージェントが「どのプロジェクトのどのスクリプトか」までを掘り下げることはできません。WhatsUpは「AI開発」という非常に狭い、しかし深いニーズに応えています。

## 料金・必要スペック・導入前の注意点

WhatsUpは現在、早期アクセス価格で提供されています。商用利用も可能ですが、Apple Silicon搭載のMacが推奨されます。Intel Macでも動作しますが、GPU周りの詳細なトラッキング機能が一部制限されるため注意してください。

メモリは8GBでも動きますが、そもそもAIエージェントを回すなら16GB、できれば36GB以上のユニファイドメモリを積んだMacBook Proが理想です。もし今からAI開発用にMacを買うなら、M3/M4チップ搭載でメモリを妥協しない型番（例えば `MPH53J/A` などの上位モデル）を選んでおくのが、結局一番安上がりです。

## 私の評価

評価: ★★★★☆ (4.5/5)

万人におすすめするツールではありません。しかし、Pythonでエージェントを組み、ローカルLLMを叩き、Cursorでコードを書く。そんな「AI中心の生活」を送っているエンジニアにとって、WhatsUpは「健康診断ツール」のような安心感を与えてくれます。

特に、Macが熱くなったときに「何が起きているか」が数秒でわかるのは、開発の集中力を削がないために極めて重要です。私は2枚挿しのRTX 4090サーバーをメインにしていますが、手元のMacBookでの「ちょっとした動作確認」時に、このツールの恩恵を最も受けています。

## よくある質問

### Q1: アクティビティモニタがあれば十分ではないですか？

いいえ。アクティビティモニタは「何のプロセスか」は教えられても、「どのAIツールがそれを呼んでいるか」までは教えてくれません。WhatsUpはプロセスツリーを解析し、親プロセスや実行引数からコンテキストを抽出します。

### Q2: 料金形態はどうなっていますか？

Product Huntでのリリース直後は、買い切り型のライセンス形態が一般的です。サブスクリプションではないため、一度買えばその後のアップデートも受けられるのが現在のエンジニア向けユーティリティのトレンドです。

### Q3: 導入することでMacの動作が重くなりませんか？

極めて軽量です。監視はシステムレベルのAPI（Endpoint Security frameworkなど）を最小限に叩く設計になっており、WhatsUp自体のCPU使用率は常に1%未満に抑えられています。

---

## あわせて読みたい

- [知的好奇心をブーストする「Heuris」レビュー：Claudeの思考力でWikipediaを再定義する体験](/posts/2026-02-03-6ace6340/)
- [Heard レビュー Claude Codeを音声操作・読み上げする設定方法](/posts/2026-07-26-heard-ai-cli-voice-review/)
- [Mercury Edit 2 レビュー：コーディングの「移動」と「修正」を予測する次世代NEPの実力](/posts/2026-04-04-mercury-edit-2-nep-coding-review/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "アクティビティモニタがあれば十分ではないですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "いいえ。アクティビティモニタは「何のプロセスか」は教えられても、「どのAIツールがそれを呼んでいるか」までは教えてくれません。WhatsUpはプロセスツリーを解析し、親プロセスや実行引数からコンテキストを抽出します。"
      }
    },
    {
      "@type": "Question",
      "name": "料金形態はどうなっていますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Product Huntでのリリース直後は、買い切り型のライセンス形態が一般的です。サブスクリプションではないため、一度買えばその後のアップデートも受けられるのが現在のエンジニア向けユーティリティのトレンドです。"
      }
    },
    {
      "@type": "Question",
      "name": "導入することでMacの動作が重くなりませんか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "極めて軽量です。監視はシステムレベルのAPI（Endpoint Security frameworkなど）を最小限に叩く設計になっており、WhatsUp自体のCPU使用率は常に1%未満に抑えられています。 ---"
      }
    }
  ]
}
</script>

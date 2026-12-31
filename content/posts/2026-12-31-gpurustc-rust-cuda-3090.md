---
title: "gpurustc v1.0：CUDAでRustをコンパイルし、RTX 3090でrustc -O3比786倍という実測"
date: 2026-12-31
status: stock
source: https://x.com/pipecpriam1/status/2138255425598550212
entry: Grok自動収集
summary: "CUDA上のRustコンパイル経路を公開した投稿。計測はRTX 3090で41.6M LOC/s（90万行を21.6ms）、rustc -O3比786倍、ruff 883K行を8.2msで628関数オフロード。Win64とLinux対応。リポジトリはgithub.com/danusha2345/gpurustc。中身はRUSTC_WRAPPERで、未対応関数はrustcに戻す構成。ライセンス名は投稿本文に無い。"
type: proto
---

- 元の情報: @pipecpriam1 の2026-12-30（日本時間21:46）のX投稿。リポジトリは https://github.com/danusha2345/gpurustc 。ライセンス名は投稿本文に無い。Grok経由で取得して確認した。速度は投稿側の自己申告で、こちらでは再実行していない。
- 面白いところ: 未対応関数はrustcに戻すRUSTC_WRAPPER構成で、全部をGPUに載せなくても速い部分だけ拾う形。手持ちのRTX 3090 24GBを推論ではなくビルド側に使う点も、普段の使い方と違う。
- 作れそうなもの: 小さいRustクレート1つをRUSTC_WRAPPER経由でビルドし、通常のrustcとの時間差と、オフロードできた関数の割合を数える。生成物が通常ビルドと一致するかも見る。
- 入口: Grok自動収集（Grok経由で取得）

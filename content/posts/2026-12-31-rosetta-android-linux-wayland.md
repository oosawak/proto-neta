---
title: "Rosetta（Android Subsystem for Linux）：非RootのAndroidアプリで未改変Waylandデスクトップ、GPUは原生の99%台という実測"
date: 2026-12-31
status: stock
source: https://x.com/_iryssss/status/2138229126805020858
entry: Grok自動収集
summary: "非RootのAndroidアプリにDocker、gVisor、単層Rustの動的バイナリ翻訳を載せ、未改変のWaylandデスクトップを動かすという案内。Redmi 22101317C（Snapdragon 695、Android 14）でGFXBench Aztec Ruinsが原生の99.3%、vkmark 800×600が99.0%、x86_64 CoreMarkがBox64の1.34倍。AGPL-3.0（閉源NPU/GPUランタイム向けの§7例外）。投稿本文にリポジトリの完全URLは無い。"
type: proto
---

- 元の情報: @_iryssss の2026-12-30（日本時間20:02）のX投稿。AGPL-3.0で、閉源NPU/GPUランタイム向けの§7例外があると投稿にある。リポジトリの完全URLは投稿本文に無く、同内容の案内はV2EXにあるという。Grok経由で取得して確認した。速度は投稿側の自己申告で、こちらでは再実行していない。
- 面白いところ: prootではなくgVisor＋Rustの動的バイナリ翻訳で、GPUを原生の99%台まで持っていくという主張。AndroidでLinuxとWaylandとGPUの橋をどう組むかは、箱のAndroid版と直に重なる。数字が本当なら、橋の作り方の比較材料になる。
- 作れそうなもの: まず案内先から入手経路とライセンス条件を確認し、手持ちのAndroid機でvkmark相当の小さな描画を1本動かして、SDLブリッジ方式との速度差を同じ条件で測る。
- 入口: Grok自動収集（Grok経由で取得）

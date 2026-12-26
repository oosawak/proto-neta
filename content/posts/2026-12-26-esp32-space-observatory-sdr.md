---
title: "ESP32 Space Observatory：受信専用SDRでStarlinkや5Gの信号を空の3D表示にする"
date: 2026-12-26
status: stock
source: https://x.com/keven_ink/status/2136602086695452794
entry: Grok自動収集
summary: "受信専用のESP32観測スタック（GPL-3.0）の投稿。ESPARGOS/esp-sdrの生I/Qを土台に、Starlink Direct to Cell（SIB1）、5G NR、LTE、SiriusXMのCデコーダ、ブラインドドップラー測位、3Dの空ダッシュボード、任意の複数局コレクタがある。ハードウェアなしのデモモードがあり、リポジトリは https://github.com/Keven-Crick/esp32-space-observatory 。"
type: proto
---

- 元の情報: @keven_ink の2026-12-25のX投稿。リポジトリは https://github.com/Keven-Crick/esp32-space-observatory 、解説は https://kevencrick.com/p/esp32-space-observatory/ 、ライセンスはGPL-3.0と投稿にある。Grok経由で取得して確認した。
- 面白いところ: 送信せず受信と可視化だけで、衛星や基地局の信号から空の様子を描く変な工作。ハードウェアなしのデモモードがあるので、機材を揃える前に中身を確かめられる。GPL-3.0なので取り込み方は別プロセス前提で見る。
- 作れそうなもの: デモモードの空UIを起動し、録音済みI/Qを1種類だけ通して点を1つ描く最小の確認。
- 入口: Grok自動収集（Grok経由で取得）

---
title: "RTX 3090 24GBでMuse Glimmer 1.5とSwift-Qwen4を比べる実測（投機デコードのn-max調整）"
date: 2026-12-22
status: stock
source: https://x.com/aizvo/status/2135149897514914095
entry: Grok自動収集
summary: "24 GBのRTX 3090級でSwift-Qwen4-35B-A3B-ATXとMuse Glimmer 1.5 30Bを比較。SwiftはATX／MTPで約230〜256 tok/s。Glimmerは512Kコンテキスト、`--spec-draft-n-max 15` で中央値113.75 tok/s、既定のn-max 3は94.58 tok/sで約20.3%速い一方、ドラフト採用率は63.4%から24.4%に低下。VRAMは23,747／24,576 MB、空き378 MB、カードは250 Wにアンダークロック。リポジトリとライセンスは本文に無い。"
type: proto
---

- 元の情報: @aizvo の2026-12-21（UTC）のX投稿。Swiftのコンテキスト上限は導入環境で256K、Glimmerは512K（1M以上も対応）とある。リポジトリとライセンスは本文に無い。Grok経由で取得して確認した。
- 面白いところ: tok/sの差だけでなく、投機デコードのn-maxを上げた時の採用率の落ち方と空きVRAMまで並んでいる。自宅のRTX 3090でGlimmerを比べる時に、そのまま測る項目になる。
- 作れそうなもの: 3090で同じプロンプト長のtok/s・空きVRAM・ドラフト採用率だけを残す、2モデル用の計測メモ。n-maxは3と15の2点で比べる。
- 入口: Grok自動収集（Grok経由で取得）

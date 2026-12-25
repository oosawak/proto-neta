---
title: "Google GlassをベアメタルLinuxのWayland HUDに：RAM 2.7GBでオフライン多モーダル"
date: 2026-12-25
status: stock
source: https://x.com/ArmanSo/status/2136218978435350881
entry: Grok自動収集
summary: "Glass Enterprise Edition 2（Snapdragon XR1、RAM 2.7GB）からAndroidを外し、Linux 7.3＋Arch Linux ARMで640×360のWaylandプリズムHUDにした投稿。LFM2-VL-450M（Q8）、LFM2.5-1.2B（Q4）、sherpa-onnx、Piperを同居させ、空きRAM約870MB、起動約4.5秒という実測がある。リポジトリURLはスレッド内に無い。"
type: proto
---

- 元の情報: @ArmanSo の2026-12-24のX投稿。Glass Enterprise Edition 2でAndroidを外してLinux 7.3＋Arch Linux ARMを動かした実測で、リポジトリURLはスレッド内に無い。Grok経由で取得して確認した。
- 面白いところ: 小さいRAMにWaylandと複数のエッジモデルを同居させる配分がそのまま試作の仕様になる。展開から起動約4.5秒、常時待機約5時間、820mAhでオフライン視覚クエリ700回以上という数字もある。
- 作れそうなもの: 手持ちの小さいARM機で、Wayland表示＋小さい視覚モデル＋文字起こしの3点をRAM配分表つきで同居させる最小構成。
- 入口: Grok自動収集（Grok経由で取得）

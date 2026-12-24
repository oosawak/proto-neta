---
title: "Sculta：4.7MBの純Rust製3Dエンジンで生成し、Godot用ノードまで分けて出す"
date: 2026-12-24
status: stock
source: https://x.com/bag571ivy3470/status/2135616401595421066
entry: Grok自動収集
summary: "Blenderなしで動く4.7MBの純Rust製3DエンジンScultaの実測投稿。鍵穴付き宝箱が74.9ms、星灯ランタンが51msで、水密GLBと4面図を出し、蓋と発光コアはGodot用ノードへ自動分割されるという。偽サイトの明示もある。リポジトリは本文にある。ライセンスは本文に無い。"
type: proto
---

- 元の情報: @bag571ivy3470 の2026-12-23（JST）のX投稿。投稿者は実測側で、リポジトリは https://github.com/wrong-nebula/sculta 。ライセンスは本文に無い。Grok経由で取得して確認した。
- 面白いところ: 生成時間の実測と、Godotにそのまま分けて渡すノード分割が同じ投稿にある。絵を出すだけでなく、開く蓋のような可動部まで分かれている。
- 作れそうなもの: 宝箱1個だけScultaで出し、蓋ノードをGodotで開閉する最小の確認。
- 入口: Grok自動収集（Grok経由で取得）

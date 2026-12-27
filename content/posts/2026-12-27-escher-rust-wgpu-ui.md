---
title: "Escher：JS／WebViewなしでHTML/CSSをWGPU描画するRust製UI（Blitzフォーク）"
date: 2026-12-27
status: stock
source: https://x.com/Turbolet/status/2136899336105836872
entry: Grok自動収集
summary: "本人のRust製ソフトで使っているUIフレームワークで、Blitzを足し算したフォーク。JSとWebViewを使わずHTML/CSSをWGPUで描き、ヘッドレスの検証ハーネスを本体に持っているという。リポジトリは https://github.com/Turbolet85/escher 。"
type: proto
---

- 元の情報: @Turbolet の2026-12-27のX投稿。リポジトリは https://github.com/Turbolet85/escher 。Grok経由で取得して確認した。
- 面白いところ: Webの書き方（HTML/CSS）は借りつつ、JSもWebViewも載せずRustとWGPUで描く側。ヘッドレスの検証ハーネスが本体にあるので、画面なしでUIを確かめる回し方が最初から入っている。
- 作れそうなもの: 箱のランチャー画面をHTML/CSSで書き、Escherで描いて起動時間とメモリを測る小さな試作。Rust製で揃えたいデスクトップ部品の候補になるかを見る。
- 入口: Grok自動収集（Grok経由で取得）

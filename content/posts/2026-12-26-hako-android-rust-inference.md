---
title: "Hako（@varien）：Android向け純Rust推論、APK 3.17MBでllama.cpp不使用・完全オフライン"
date: 2026-12-26
status: stock
source: https://x.com/varien/status/2136540666251321786
entry: Grok自動収集
summary: "スマホ向けの純Rust推論エンジン兼Androidアプリ Hako（MIT、完全オフライン、llama.cpp不使用、APK 3.17MB）の投稿。Pixel 10 Pro XLとQwen3-4B-Q4_K_Mで、ロード428ms、プライベートdirty RAM 174MB、デコード8.9 tok/sと著者が比較している。読み取り専用のゼロコピーmmap、Q8_0 KV、デスクトップTUIもあるという。うちのhako@linuxとは無関係の同名。"
type: proto
---

- 元の情報: @varien の2026-12-25のX投稿。ライセンスはMITと投稿にあるが、このスレッドにリポジトリURLは無い。Grok経由で取得して確認した。
- 面白いところ: llama.cppを載せず純Rustで、読み取り専用mmapのゼロコピー読み込みによりdirty RAM 174MBに収めている点。Androidの箱の中でローカルモデルを動かす時の、メモリの持ち方の実例になる。同名のHakoであることも含めて目に留まる。
- 作れそうなもの: 同じGGUFをmmapした場合とヒープにコピーした場合で、起動時間とdirty RAMだけを測る小さなベンチ。まずリポジトリの所在を投稿の続きで確かめる。
- 入口: Grok自動収集（Grok経由で取得）

---
title: "VROOOM：RustとCraneliftで作るCPU向けVulkan 1.4ドライバ（Mesaとは別物）"
date: 2026-12-23
status: stock
source: https://x.com/sysxplore/status/2135480521526325464
entry: Grok自動収集
summary: "Googleが公開したという、CPU上のVulkan 1.4ドライバでRust製。Mesaとは別物で、テストはLavapipeと並べて走らせられる。シェーダとサンプラはCraneliftのJIT。対象はLinux（WaylandとX11）とAndroid 18。KhronosへドライバID登録のPRが出ている一方、適合テストスイートは未通過と投稿にある。リポジトリとライセンスは本文に無い。"
type: proto
---

- 元の情報: @sysxplore の2026-12-22（UTC）のX投稿。VROOOMはVulkan Rust Out-of-Order Machineの略。リポジトリとライセンスは本文に無い。Grok経由で取得して確認した。
- 面白いところ: Mesaの外に、RustとCraneliftだけでVulkan 1.4のCPUドライバを置いている。箱の中でGPUが使えない場面の受け皿として、Lavapipeとの対照になる。
- 作れそうなもの: Craneliftで短いシェーダを1本JITし、CPU上の1ピクセルを塗るだけの実験。適合の話は後回しで、JITの入口だけ先に試す。
- 入口: Grok自動収集（Grok経由で取得）

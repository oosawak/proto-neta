---
title: "Linux 7.4のDMA-BUF：GPUメモリとNVMeをシステムRAMを通さず直結する経路"
date: 2026-12-23
status: stock
source: https://x.com/HandleDeck/status/2135352155686982135
entry: Grok自動収集
summary: "Linux 7.4が正式版という投稿。GPUメモリとNVMeの間を、システムRAMを通さず io_uring と DMA-BUF で直接移せる。ほかにAMDGPUのHDMI 2.1 FRLがデフォルト有効で4K 120Hz・VRR/FreeSync・ALLM、IOMMU PerfOpt、Zen 6対応の拡張、Google Tensor G5の初期サポートなど。リポジトリとライセンスは本文に無い。"
type: proto
---

- 元の情報: @HandleDeck の2026-12-22（UTC）のX投稿。リポジトリとライセンスは本文に無い。Grok経由で取得して確認した。
- 面白いところ: カーネル本体が、GPUメモリとNVMeのゼロコピー経路を公式機能として持った。箱側でコピーを減らす話の、カーネル側の受け口になる。
- 作れそうなもの: 7.4上でDMA-BUFを1枚だけ作り、io_uringでNVMeへ書いて戻す時間を測る小さい計測。RAM経由との差だけを残す。
- 入口: Grok自動収集（Grok経由で取得）

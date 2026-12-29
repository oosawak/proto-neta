---
title: "Moonphaser SoC：FPGA上の自作RISC-V＋GPU（Vulkan 1.3）でWaylandデスクトップが起動"
date: 2026-12-29
status: stock
source: https://x.com/awe_morris/status/2137384757969535100
entry: Grok自動収集
summary: "FPGA上でMoonphaser SoCが動き、zedBSDのWaylandデスクトップが起動したという投稿。CPUはSukuna RISC（RISC-V 64、RG64G、2コア）、GPUはLumiere（Vulkan 1.3／OpenCL 3.0）。リポジトリは https://github.com/awemorris/moonphaser-soc 。クロック、FPGA型番、ライセンスは本文に無い。"
type: proto
---

- 元の情報: @awe_morris の2026-12-28のX投稿。リポジトリは https://github.com/awemorris/moonphaser-soc 。クロック、FPGA型番、ライセンスは本文に無い。Grok経由で取得して確認した。
- 面白いところ: 自作SoCの上で、コンポジタまで含めたWaylandデスクトップが点いている点。CPUだけでなくVulkan 1.3／OpenCL 3.0のGPUまで自作側にあり、土台を下から作る話の対照になる。
- 作れそうなもの: 公開リポジトリのブロック図を読み、フレームバッファに単色を出すところまでをシミュレータで再現する最小の確認。まず対象FPGAとライセンスをリポジトリ側で確かめる。
- 入口: Grok自動収集（Grok経由で取得）

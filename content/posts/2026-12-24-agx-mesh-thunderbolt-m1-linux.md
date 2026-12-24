---
title: "agx-mesh：Thunderbolt 4でM1 Mac 2台をLinuxからつなぎ、LLMを約2倍にする"
date: 2026-12-24
status: stock
source: https://x.com/ZachColem/status/2135499724849594447
entry: Grok自動収集
summary: "M1 MacBook Pro 2台でLLMをThunderbolt 4経由で分担する構成。macOS側の機種制限を避けるためLinux用ドライバを自作し、TCPを迂回して遅延を8倍下げ、Vulkanを迂回するGPUバックエンドと改変llama.cppで19.2から39.6 tok/sになったと投稿にある。Linuxを1GB未満まで縮めると各32GB機で約29GB、合計約58.7GBをモデルに使えるという。リポジトリはスレッド内にある。ライセンスは本文に無い。"
type: proto
---

- 元の情報: @ZachColem の2026-12-23（JST）のX投稿。リポジトリはスレッド内の https://github.com/zachcolem/agx-mesh 。ライセンスは本文に無い。Grok経由で取得して確認した。
- 面白いところ: 機種のRDMA制限を、OSをLinuxに変えてドライバ側で避けている。MacでLinuxを動かすことが、GPUとメモリの橋そのものになっている。
- 作れそうなもの: 手持ちのThunderbolt機器2台で、TCPと自前リンクの往復遅延だけを先に測る小さいベンチ。LLMの分担はその後。
- 入口: Grok自動収集（Grok経由で取得）

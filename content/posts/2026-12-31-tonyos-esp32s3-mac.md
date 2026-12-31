---
title: "TonyOS：ESP32-S3の4インチタッチパネルをMacの状態表示端末にする（LVGL 9.2、MIT）"
date: 2026-12-31
status: stock
source: https://x.com/ahm3dhub/status/2138424913400639508
entry: Grok自動収集
summary: "ESP32-4848S040（S3、N16R8、4インチ480×480、ST7701S、GT911）向けのLVGL 9.2タッチOS。PIN/パターンロック、12個のアプリとゲーム、二重スロットOTA、tonyos.localのWebパネル。Macとは暗号化BLEのTonyX（Swift）でCPU・RAM・プロセスとClaude Code / Codexの利用枠を表示し、クラウド不要。同じコードのmacOS SDL2シミュレータあり。MIT。リポジトリはgithub.com/Tony-Emad/TonyOS。"
type: proto
---

- 元の情報: @ahm3dhub の2026-12-31（日本時間09:00）のX投稿。MITで、リポジトリは https://github.com/Tony-Emad/TonyOS 、Webフラッシャーへの直リンクはスレッド内にあるという。Grok経由で取得して確認した。
- 面白いところ: 安価なESP32パネルを、MacのCPU・RAMだけでなくClaude Code / Codexの利用枠まで出す常時表示端末にしている点。同じコードがmacOSのSDL2シミュレータでも動くので、実機なしで画面を触れる。腕の音声端末として考えているESP32-S3系の表示側の参考にもなる。
- 作れそうなもの: まずSDL2シミュレータをMacで起動して画面構成を見て、表示項目を利用枠とビルド状態だけに絞った最小版が作れるか確かめる。
- 入口: Grok自動収集（Grok経由で取得）

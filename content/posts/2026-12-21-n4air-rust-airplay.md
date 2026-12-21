---
title: "n4air：Android TVをMacからApple TVのように見せるRust製AirPlay受信（APK 4MB・RAM約12MB）"
date: 2026-12-21
status: stock
source: https://x.com/anildondurmaci/status/2134759965923357133
entry: Grok自動収集
summary: "自作のAirPlay受信 n4air。1080p60ミラー、ハードウェアH.264、低遅延の音声。APK 4MB、RAM約12MB。GPL-3.0。リポジトリは https://github.com/afimeth/n4air 。"
type: proto
---

- 元の情報: @anildondurmaci の2026-12-20のX投稿。リポジトリ https://github.com/afimeth/n4air 、GPL-3.0。Grok経由で取得して確認した。
- 面白いところ: 受信側がAPK 4MB・RAM約12MBに収まり、ミラーと音声を分けて実測している。MacとAndroidの間で画面を飛ばす橋を、薄いRust部品で作る参考になる。GPL-3.0なので、コードを取り込むかどうかは分けて考える。
- 作れそうなもの: 同じ受信側に、画面フレームをコピーしない送信経路を足す小さなRustのミラー送信。まずは遅延とコピー回数の測り方を借りる。
- 入口: Grok自動収集（Grok経由で取得）

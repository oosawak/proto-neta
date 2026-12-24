---
title: "esp32sim：基板なしでESP32ファームを起動するRust製エミュレータ"
date: 2026-12-24
status: stock
source: https://x.com/jevlorde/status/2135744742721745335
entry: Grok自動収集
summary: "オープンソースでRust製、MIT。基板不要で、Mask ROMからブートローダ、ESP-IDF、MicroPythonまで起動し、Wi-Fiと周辺機器を模擬するという。ESP32-S3は実チップの約30倍というプロジェクト側の数字が投稿にある。リポジトリは本文にある。"
type: proto
---

- 元の情報: @jevlorde の2026-12-23（JST）のX投稿。リポジトリは https://github.com/mikroverk/esp32sim 。Grok経由で取得して確認した。
- 面白いところ: 実機に焼く前に、起動経路ごとファームを回す前提で作られている。既存の「ESP32-S3でX68000を動かす」話とは逆向きで、こちらはESP32自体の模擬。
- 作れそうなもの: LED点滅のESP-IDFバイナリを、実機の前にこのエミュレータだけで起動確認する。
- 入口: Grok自動収集（Grok経由で取得）

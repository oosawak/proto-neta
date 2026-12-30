---
title: "RavCom：ESP32-S3×2とDebianのOrange Piで組む3帯LoRaメッシュノード"
date: 2026-12-30
status: stock
source: https://x.com/ahm3dhub/status/2137991198941860253
entry: Grok自動収集
summary: "自作マルチバンドLoRaメッシュRavComの投稿。Semtech LR2021が2個で868MHz、433MHz、2.4GHz、各LR2021にESP32-S3、本体はDebianのOrange Pi Zero 2W。GPS、自作キャリア基板、SMA 4本、Qwiic、1Wフロントエンド、差せるSAWフィルタ。868MHzでMeshtastic、433MHzの自作手順で文字・画像・ファイル・Codec2音声、大きいファイルは2.4GHzへ切り替えられるとする。ライセンスとリポジトリURLは投稿にない。"
type: proto
---

- 元の情報: @ahm3dhub の2026-12-29（GMT）のX投稿。約6週間の趣味の試作で、試験はほぼ自分のノードと投稿にある。LoRa APRSとMeshCoreの監視、ノード上のWeb UI、オフライン地図、他ノードを指すコンパスもある。ライセンスとリポジトリURLは投稿にない。Grok経由で取得して確認した。
- 面白いところ: 帯域ごとに役割を分け、スマホがなくても中継と蓄積を続ける点。文字だけでなく画像・音声・ファイルまで同じノードで扱い、大きいものは速い帯へ逃がす。オフライン地図とコンパスまで付くので、防災側の通信ノードとして読める。
- 作れそうなもの: 日本で使う周波数帯への置き換えを前提に、まず電波を出さず、ESP32-S3側とDebian側で短い文字を蓄積して転送する役割分担だけを有線で再現する。
- 入口: Grok自動収集（Grok経由で取得）

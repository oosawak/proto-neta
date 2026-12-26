---
title: "Matsynth：手続き生成でどこまでも拡大できるPBR材質を出すRustライブラリ（92プリセット）"
date: 2026-12-26
status: stock
source: https://x.com/andreasxirtus/status/2136524711190282720
entry: Grok自動収集
summary: "写真テクスチャは拡大するとぼけるのに対し、手続き生成でUV上のPBRも生成され、どこまでも拡大できるという投稿。リポジトリは https://github.com/xirtus/Matsynth で、MPL-2.0、樹皮・岩・地面など92プリセット、CPU生成、RustライブラリとUV不要のWGSLとある。Comfy Tatamiの学習データ名MatSynthとは別物。"
type: proto
---

- 元の情報: @andreasxirtus の2026-12-25のX投稿。リポジトリは https://github.com/xirtus/Matsynth 、ライセンスはMPL-2.0と投稿にある。Grok経由で取得して確認した。
- 面白いところ: 画像生成で材質を作るのではなく、手続き生成で寄ってもぼけないPBRを出す側。CPU生成のRustライブラリとWGSLの両方があるので、ビルド時に焼く形とシェーダで出す形を比べられる。
- 作れそうなもの: Godotの地面にシードを変えた岩と樹皮を1枚ずつ貼り、カメラを寄せて写真テクスチャと見比べるシーン。ボクセルや城の地面・壁の素材作りの部品になるかを見る。
- 入口: Grok自動収集（Grok経由で取得）

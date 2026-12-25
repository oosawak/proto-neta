---
title: "GameAsset-Tex-4B：既存メッシュへ2Kテクスチャを塗る4Bモデル（Apache-2.0）"
date: 2026-12-25
status: stock
source: https://x.com/AIVideoGaming/status/2136239246243512556
entry: Grok自動収集
summary: "手元のメッシュに2Kテクスチャを塗る4Bモデルの投稿。Apache-2.0、ComfyUIとブラウザデモがあり、リポジトリは https://github.com/studie-tech/GameAsset-Tex-4B 。形は別ツールで作り、質感だけをRTX 3090に載るサイズのモデルに任せられる。"
type: proto
---

- 元の情報: @AIVideoGaming の2026-12-24のX投稿。リポジトリは https://github.com/studie-tech/GameAsset-Tex-4B 、ライセンスはApache-2.0と投稿にある。Grok経由で取得して確認した。
- 面白いところ: 形の生成と質感付けが分かれているので、Scultaやtrellis.cppで出したメッシュの後段にそのまま刺さる。4BならRTX 3090 24GBに載る側の大きさ。
- 作れそうなもの: 手元のGLB1個に2Kテクスチャを塗り、Godotで見た目とVRAM・時間を測る最小の確認。
- 入口: Grok自動収集（Grok経由で取得）

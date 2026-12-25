---
title: "taper：エージェント向けのRust製パラメトリック固体CAD（STEP／GLB／STL出力）"
date: 2026-12-25
status: stock
source: https://x.com/hsianghui/status/2136227767238996336
entry: Grok自動収集
summary: "Rustのパラメトリック固体モデラー taper v0.7.0（GPL-3.0）の投稿。寸法関係をスクリプトで書き、STEP／GLB／STL／OBJを出す。エージェント用スキル、WebAssembly、npm CLI付きで、リポジトリは https://github.com/kaitoi-labs/taper 。"
type: proto
---

- 元の情報: @hsianghui の2026-12-24のX投稿。リポジトリは https://github.com/kaitoi-labs/taper 、ライセンスはGPL-3.0と投稿にある。Grok経由で取得して確認した。
- 面白いところ: 3Dプリントや機構部品を、対話エージェントから寸法拘束つきで出す土台になる。生成メッシュではなく寸法関係が正本なのが、部品作りでは効く。
- 作れそうなもの: 既存の治具やケース1個をtaperのスクリプトで書き直し、STLを出して寸法変更が効くか確かめる最小の確認。GPL-3.0なので取り込み方は別プロセス前提で見る。
- 入口: Grok自動収集（Grok経由で取得）

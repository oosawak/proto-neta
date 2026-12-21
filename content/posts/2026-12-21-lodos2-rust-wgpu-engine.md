---
title: "Lodos 2：wgpuとFirefoxのCSSエンジン（Stylo）を載せたRust製ゲームエンジン"
date: 2026-12-21
status: stock
source: https://x.com/CRTkafa/status/2134447119448912362
entry: Grok自動収集
summary: "自作エンジン Lodos 2。描画はwgpuと自前フレームグラフ、物理はRapier、UIは自前ウィジェットにTaffy、CSSはFirefoxのStylo、文字はcosmic-text。68クレート、テスト約4900。シミュレーションは決定的な数値でCPUとOSが違っても同じビットになるという。ネットはquinnのQUICとGGRS。リポジトリとライセンスは投稿本文に無い。"
type: proto
---

- 元の情報: @CRTkafa の2026-12-20のX投稿。普段の制作はGodotで、このエンジンは約1割とも書いている。リポジトリとライセンスは本文に無い。Grok経由で取得して確認した。
- 面白いところ: ゲームエンジンの中でCSSレイアウトを使い、決定性（CPUとOSが違っても同じビット）をテスト約4900本と一緒に宣言している。自前エンジンでUIと文字をどう持つかの対照になる。
- 作れそうなもの: Styloを外し、Taffyとcosmic-textだけをGodotのUIに渡す小さいレイアウト実験。決定性の測り方も合わせて拾う。
- 入口: Grok自動収集（Grok経由で取得）

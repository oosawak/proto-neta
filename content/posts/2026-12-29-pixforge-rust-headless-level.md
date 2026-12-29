---
title: "pixforge：Rustバイナリ1.5MBでピクセルアート／レベルをヘッドレス検査し、Godotへ書き出す"
date: 2026-12-29
status: stock
source: https://x.com/tokiyis/status/2137699922929406259
entry: Grok自動収集
summary: "ヘッドレスなピクセルアート／レベルエンジンpixforgeの投稿。Rustバイナリ1.5MB、WASM 0.9MB、レベル検査は16ms、メモリ5MB。AsepriteもGPUも使わず、Aseprite／Tiled／LDtk／Godotへ書き出し、CLIとMCPがある。MITで、リポジトリは https://github.com/GamerDubz/pixforge 。投稿者名とリポジトリ所有者名は一致しない。"
type: proto
---

- 元の情報: @tokiyis の2026-12-29のX投稿。リポジトリは https://github.com/GamerDubz/pixforge 、ライセンスはMITと投稿にある。投稿者名とリポジトリ所有者名は一致しない。Grok経由で取得して確認した。
- 面白いところ: エディタを起動せず、レベルが正しいかを16msで見る切り口。CLIとMCPがあるので、人が画面で直す道具ではなく、AIが読み書きして検査する道具として置かれている。Godotへの書き出しまで同じ道具に入っている。
- 作れそうなもの: 16×16の1画面を読み、はみ出しとタイルIDだけを検査してGodotのタイルマップ1枚を書き出す最小の確認。
- 入口: Grok自動収集（Grok経由で取得）

---
title: "BloodCast：Hyprlandの第2ディスプレイをWebRTCでiPhoneへゼロコピー転送（120HzでCPU 1コア約6%・MIT）"
date: 2026-12-27
status: stock
source: https://x.com/bassa_dev/status/2136954163582116006
entry: Grok自動収集
summary: "Hyprlandが作った第2ディスプレイをWebRTCでSafariへ送り、ケーブルもiPhoneアプリも無しにLinuxの窓を指でスクロールする試作。MITでリポジトリは https://github.com/xFurti/blood-cast 。120Hzの測定ではCPU 1コアの約6%、ピーク103MiB、Intelハードウェアエンコードとゼロコピーを使ったと本人が書いている。"
type: proto
---

- 元の情報: @bassa_dev の2026-12-27のX投稿。直後の投稿でMIT、リポジトリ https://github.com/xFurti/blood-cast と公開されている。Grok経由で取得して確認した。
- 面白いところ: 仮想出力を作る側（Hyprland）と、受け取る側をブラウザに寄せて、専用アプリなしで第2画面にしている点。120HzでCPU 1コア約6%・ピーク103MiBという実測があり、表示コピーを減らす部品として数字で比べられる。
- 作れそうなもの: 箱の中のWayland画面を、スマホのブラウザへ仮想出力として出す最小構成。まず仮想出力の作り方と、エンコード経路でコピーが何回残るかを読むところから。
- 入口: Grok自動収集（Grok経由で取得）

---
title: "punktfunk＋WireGuardハブで2880x1800@60Hzのゲーム画面を飛ばすリモートストリーミング構成"
date: 2026-12-13
status: stock
source: 本人が貼った構成図の画像（出典URLは未確認）
entry: チャット
summary: "小さいクラウドVM 1台をWireGuardのハブにしてNAT越えと固定到達点を済ませ、自宅のWindows PCで描画したゲーム画面をpunktfunkでノートPCへ配信する構成の実例。WireGuard経由のRTTは10ms程度で、2880x1800@60Hzが実用遅延で飛んでいる。"
type: proto
---

- 元の情報: 本人が2026-12-13に貼った構成図の画像。図そのものは転載せず、内容を言葉で記録する。punktfunk自体の入手先やライセンスは未確認。
- ホスト側: 自作PC（Windows 11 Pro、Ryzen 5 5600G、RAM 32GB、GPUは図に「RTX 5600 Ti 16GB」とあるが5060 Tiの書き間違いの可能性）。仮想ディスプレイ2880x1800@60Hzに原神を描画し、punktfunk-hostが配信する。
- クライアント側: ThinkPad X1 Carbon Gen 13（Gentoo Linux、Core Ultra 7 258V、RAM 32GB、Arc Graphics 140V、2880x1800@60Hz）。punktfunk-clientで受信し、Xbox Series X|SコントローラーをBluetooth接続している。
- 中継: さくらのクラウドのVM（1コア／1GBメモリ）をWireGuardのハブにして、両端がそこへ接続する（クライアントはWiFi経由、ホストは有線）。WireGuard経由のRTTは10ms程度。
- 面白いところ: 中継役は一番小さいクラウドVM 1台で足りていて、NAT越えと「いつも同じ場所にいる到達点」をその1台に任せる割り切り。本人の「どこでも」系（どこでもソース管理、どこでもマイクラ）と同じ発想で、家に固定IPやポート開放を持たずに、外から家のマシンへ届く道を作る型として使える。hakoの箱を外から触る経路や、GPUラボの画面を飛ばす経路の参考になる。
- 作れそうなもの: 自宅サーバー（i9＋RTX 3090）側に配信役を置き、小さいVMをWireGuardハブにして、外出先のノートやタブレットから画面と操作を飛ばす試作。まずpunktfunkの入手先と対応OSを確認する。
- 入口: チャット

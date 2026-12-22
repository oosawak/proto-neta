---
title: "antty：Android上のDebian 13端末（Rust＋GLES 3、prootでRootなし）"
date: 2026-12-22
status: stock
source: https://x.com/Uncookedboots/status/2134246113494380850
entry: Grok自動収集
summary: "Android 10以降・arm64-v8a向け端末。公式Debian 13（trixie）slimを内蔵しprootでRootなしに動かす。GPUエンジンはlibghostty-vt 1.0.2＋Rust＋GLES 3、16 KBページ対応。suやadb install等の高リスク操作は毎回確認する承認ブリッジを持ち、MCPの終了コードは75（承認待ち）・77（拒否または時間切れ）・69（利用不可）・64（使い方）。GPL-3.0-or-later、早期テスト中。"
type: proto
---

- 元の情報: @Uncookedboots の2026-12-19のX投稿。Android 16と17で一通り実測し、Shizuku経由のadbも実測済みとある。GitHubは本文中の短縮URLのみで、展開先は本文に無い。Grok経由で取得して確認した。
- 面白いところ: Androidの箱の中でDebianを動かす形そのものに加え、危険な操作をコマンド文字列のフィルタではなく、Rootの有無と切り離した承認ブリッジで止めている。エージェントに箱を触らせる時の線引きとして対照になる。
- 作れそうなもの: prootのDebian上でGLES 3のカーソルだけを描く小さい端末ビューと、承認待ち・拒否を終了コードで返す最小の承認ブリッジ。
- 入口: Grok自動収集（Grok経由で取得）

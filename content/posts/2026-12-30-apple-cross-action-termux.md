---
title: "apple-cross-action v2：MacとXcodeなしでApple向けを交差コンパイル、Termuxや未脱獄iPhoneからも"
date: 2026-12-30
status: stock
source: https://x.com/NL8526/status/2138054505711513703
entry: Grok自動収集
summary: "apple-cross-action v2をApache-2.0で公開したという投稿。MacとXcodeなしで証明書なしの側載パッケージも出せるとし、ホストにWindows、WSL2、Linux、Android Termux、未脱獄のiPhone／iPad（a-Shell）、クラウドCIを挙げる。対象にRust、Godot、Unity、Tauri、SwiftUIなどがあり、署名済みパッケージやTestFlight、公証まで投稿にある。リポジトリURLは投稿にない。"
type: proto
---

- 元の情報: @NL8526 の2026-12-29（GMT）のX投稿。apple-cross-action v2、ライセンスはApache-2.0と投稿にある。macOS／iOS等のSDKをその場で合成して交差コンパイルするとし、リポジトリURLは投稿にない。Grok経由で取得して確認した。
- 面白いところ: Mac側でビルドする前提を外し、LinuxやAndroid Termux、未脱獄iPhoneからApple向けを組む橋になっている点。対象にRust、Godot、Tauriが並ぶので、Mac版やGodot作品の配布経路と直結する。署名や公証まで本当に通るかは投稿の主張として要確認。
- 作れそうなもの: まずリポジトリとライセンスを確認し、Linux上で証明書なしの最小パッケージが1つ出るところだけ切る。署名なしでどこまで進み、どこで止まるかを見る。
- 入口: Grok自動収集（Grok経由で取得）

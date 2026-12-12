---
title: "ACE Music V1 Flash：VRAM 8GBで曲全体を生成するローカル音楽生成モデル"
date: 2026-12-12
status: stock
source: https://x.com/LiLensss/status/2131458781649514791
entry: チャット
summary: "自分のPCで最長10分の曲（48kHzステレオ、30言語の歌唱またはインストゥルメンタル）を生成するローカル音楽生成モデル。コードはApache-2.0、重みはHugging Face公開だが別途Community License。VRAM 8GBのノートPCでも動くとされ、再生より速い生成を主張している。"
type: proto
---

- 元の情報: 本人が2026-12-12に共有した @LiLensss のX投稿（2026-12-11投稿）。Grok Build経由で取得。一次情報はリンク先リポジトリ（github.com/ACE-Music/ACE-Music-V1-Flash）のREADMEでも確認済みで、数値・速度・対応環境は投稿と一致していた。
- 要点: 基盤はQwen3.5 2Bをループ型Transformerにしたもの（重み24層、深さ32層相当）＋ドラフトモデル＋DiTと畳み込みデコーダ。メロディと和声はABC記譜で先に書いて編集でき、渡した曲のカバーもできる。Apple silicon、NVIDIA、AMD、Vulkan、CPUで動作。導入時のディスクは約13GB。acemusicコマンドがデスクトップ／Web／CLI／HTTP API／agent skillを兼ねる。
- 速度と評価（投稿とREADMEの主張。こちらで再現はしていない）: RTX 5090で最初の音声まで4.4秒、3分40秒の曲を55秒で生成し最速で実時間の8倍。16GB Radeonでも1.2倍で、計測したマシンはいずれも再生より速いとしている。WildSongBenchのオープンウェイト総合指数83.28で1位（ただしMureka 9の83.94が上回る旨もREADMEに明記）。ホスト版はArtificial Analysisのボーカル榜でElo 1158の1位と主張。榜そのものとHugging Faceの重みページは未確認。
- ライセンスの注意: コードはApache-2.0だが、重みは「ACE Music v1 Flash Community License Agreement」という別ライセンス。商用利用の可否は重み側の条文確認が要る（引用投稿でも、商用利用できることと安心して商用利用できることは別、という指摘があった）。
- 面白いところ: Sunoのようなクラウド課金ではなく、手元のマシンで完結する音楽生成。自宅のRTX 3090（VRAM 24GB）なら余裕で回るはずで、muse-stageの音楽プレイヤーや紹介動画のBGM、ゲームのBGMを自前で量産する材料になる。agent skill付きで、AIエージェントから直接叩ける形なのも本人の作り方に合う。
- 作れそうなもの: 3090で1曲生成して生成時間と音質を実測し、ABC記譜でメロディを固定できるか試す。商用に使う前に重みのライセンス条文を読む。
- 入口: チャット

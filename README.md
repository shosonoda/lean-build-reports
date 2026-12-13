# Lean ビルドレポート

Lean 4 のプロジェクトを計算機 RIKYU でソースからビルドし、工程ごとの時間・使った計算資源・費用を記録したレポートです。

公開ページ: https://shosonoda.github.io/lean-build-reports/

| プロジェクト | 実行日 | 本体のモジュール | 費用 | 範囲 |
|---|---|---|---|---|
| [symmetric-q-stability-lean](https://shosonoda.github.io/lean-build-reports/symmetric-q-stability-lean/) ・ [証明ネットワーク](https://shosonoda.github.io/lean-build-reports/symmetric-q-stability-lean/proofnet.html) | 2026-12-12 | 656,221 | 331,098 円 | ビルド ＋ 作者のバックボーン検証（Comparator なし） |
| [openai-math](https://shosonoda.github.io/lean-build-reports/openai-math/) | 2026-12-11 | 191,169 | 19,015 円 | ビルドのみ |
| [mathlib4](https://shosonoda.github.io/lean-build-reports/mathlib4/) | 2026-12-10 | 8,769 | 397 円 | ビルドのみ |
| [alpoge-rh](https://shosonoda.github.io/lean-build-reports/alpoge-rh/) | 2026-12-10 | 175,187 | 7,208 円 | ビルドのみ |
| [fermats-last-theorem](https://shosonoda.github.io/lean-build-reports/fermats-last-theorem/) | 2026-12-09 | 60,475 | 3,929 円 | ビルドのみ |
| [navier-stokes](https://shosonoda.github.io/lean-build-reports/navier-stokes/) | 2026-12-09 | 2,270 | 425 円 | ビルドのみ |
| [formal-papers](https://shosonoda.github.io/lean-build-reports/formal-papers/) | 2026-12-08 | 84,019 | 7,559 円 | ビルドのみ |
| [ias-resolutions](https://shosonoda.github.io/lean-build-reports/ias-resolutions/) | 2026-12-08 | 38,409 | 6,114 円 | ビルドのみ |
| [openai-ym-20261028](https://shosonoda.github.io/lean-build-reports/openai-ym-20261028/) | 2026-11-12 | 9,470 | 2,528 円 | ビルド ＋ 付属の検証ファイル（Comparator なし） |

「範囲」の「ビルドのみ」は、Comparator による検証を含まないことを表します。


別のページで公開しているレポート:

- [alpoge-rh（検証の報告）](https://shosonoda.github.io/lean-rh-alpoge/) — Alpöge による Riemann 予想の Lean 形式証明の独立ビルド報告（範囲: ビルド ＋ Comparator 検証）

連絡先: Sho Sonoda (RIKEN / CyberAgent) ・ sho.sonoda@riken.jp

このリポジトリの内容はすべて生成物です（`index.html`、`<プロジェクト>/index.html`、`projects.json`）。

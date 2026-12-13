# Lean build reports / Lean ビルドレポート

Reports of building Lean 4 projects from source on the RIKYU supercomputer, recording the time by phase, the compute resources used and the cost.

Site: https://shosonoda.github.io/lean-build-reports/?lang=en (switch between Japanese and English with the toggle at the top of each page, or with `?lang=en` / `?lang=ja` in the URL)

| Project | Run date | Project modules | Cost | Scope |
|---|---|---|---|---|
| [symmetric-q-stability-lean](https://shosonoda.github.io/lean-build-reports/symmetric-q-stability-lean/) · [proof network](https://shosonoda.github.io/lean-build-reports/symmetric-q-stability-lean/proofnet.html) | 2026-12-12 | 656,221 | 331,098 JPY | Build + the authors' backbone check (no Comparator) |
| [openai-math](https://shosonoda.github.io/lean-build-reports/openai-math/) | 2026-12-11 | 191,169 | 19,015 JPY | Build only |
| [mathlib4](https://shosonoda.github.io/lean-build-reports/mathlib4/) | 2026-12-10 | 8,769 | 397 JPY | Build only |
| [alpoge-rh](https://shosonoda.github.io/lean-build-reports/alpoge-rh/) | 2026-12-10 | 175,187 | 7,208 JPY | Build only |
| [fermats-last-theorem](https://shosonoda.github.io/lean-build-reports/fermats-last-theorem/) | 2026-12-09 | 60,475 | 3,929 JPY | Build only |
| [navier-stokes](https://shosonoda.github.io/lean-build-reports/navier-stokes/) | 2026-12-09 | 2,270 | 425 JPY | Build only |
| [formal-papers](https://shosonoda.github.io/lean-build-reports/formal-papers/) | 2026-12-08 | 84,019 | 7,559 JPY | Build only |
| [ias-resolutions](https://shosonoda.github.io/lean-build-reports/ias-resolutions/) | 2026-12-08 | 38,409 | 6,114 JPY | Build only |
| [openai-ym-20261028](https://shosonoda.github.io/lean-build-reports/openai-ym-20261028/) | 2026-11-12 | 9,470 | 2,528 JPY | Build + bundled verification files (no Comparator) |

“Build only” in the Scope column means that verification with Comparator is not included.


Reports published on other pages:

- [alpoge-rh (verification report)](https://shosonoda.github.io/lean-rh-alpoge/) — Independent build report of Alpöge's Lean formal proof of the Riemann hypothesis (scope: Build + Comparator verification)

Contact: Sho Sonoda (RIKEN / CyberAgent) · sho.sonoda@riken.jp

Everything in this repository is generated (`index.html`, `<project>/index.html`, `projects.json`).

---

## 日本語

Lean 4 のプロジェクトを計算機 RIKYU でソースからビルドし、工程ごとの時間・使った計算資源・費用を記録したレポートです。

公開ページ: https://shosonoda.github.io/lean-build-reports/ （ページ上部のスイッチか、URL の `?lang=ja` / `?lang=en` で日本語と英語を切り替えられます）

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

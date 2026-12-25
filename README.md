# Lean build reports / Lean ビルドレポート

Reports of building Lean 4 projects from source on the RIKYU supercomputer, recording the time by phase, the compute resources used and the cost.

Site: https://shosonoda.github.io/lean-build-reports/?lang=en (switch between Japanese and English with the toggle at the top of each page, or with `?lang=en` / `?lang=ja` in the URL)

| Project | Run date | Project modules | Cost | Scope |
|---|---|---|---|---|
| [crypto-notes](https://shosonoda.github.io/lean-build-reports/crypto-notes/) · [proof network](https://shosonoda.github.io/lean-build-reports/crypto-notes/proofnet.html) | 2026-12-23 | 212,569 | 116,622 JPY | Build only |
| [formal-papers-all](https://shosonoda.github.io/lean-build-reports/formal-papers-all/) · [proof network](https://shosonoda.github.io/lean-build-reports/formal-papers-all/proofnet.html) | 2026-12-22 | 215,028 | 20,781 JPY | Build only |
| [openai-math-20261219](https://shosonoda.github.io/lean-build-reports/openai-math-20261219/) · [proof network](https://shosonoda.github.io/lean-build-reports/openai-math-20261219/proofnet.html) | 2026-12-21 | 20,505 | 2,055 JPY | Build only |
| [openai-math-20261212](https://shosonoda.github.io/lean-build-reports/openai-math-20261212/) · [proof network](https://shosonoda.github.io/lean-build-reports/openai-math-20261212/proofnet.html) | 2026-12-13 | 22,359 | 2,565 JPY | Build only |
| [openai-math](https://shosonoda.github.io/lean-build-reports/openai-math/) · [proof network](https://shosonoda.github.io/lean-build-reports/openai-math/proofnet.html) | 2026-12-11 | 191,169 | 19,015 JPY | Build only |
| [alpoge-anonymous-claude](https://shosonoda.github.io/lean-build-reports/alpoge-anonymous-claude/) · [proof network](https://shosonoda.github.io/lean-build-reports/alpoge-anonymous-claude/proofnet.html) | 2026-12-15 | 100,481 | 9,846 JPY | Build only |
| [cfsg](https://shosonoda.github.io/lean-build-reports/cfsg/) · [proof network](https://shosonoda.github.io/lean-build-reports/cfsg/proofnet.html) | 2026-12-13 | 229,751 | 24,285 JPY | Build only |
| [symmetric-q-stability-lean](https://shosonoda.github.io/lean-build-reports/symmetric-q-stability-lean/) · [proof network](https://shosonoda.github.io/lean-build-reports/symmetric-q-stability-lean/proofnet.html) | 2026-12-12 | 656,221 | 331,098 JPY | Build + the authors' backbone check (no Comparator) |
| [mathlib4](https://shosonoda.github.io/lean-build-reports/mathlib4/) · [proof network](https://shosonoda.github.io/lean-build-reports/mathlib4/proofnet.html) | 2026-12-10 | 8,769 | 397 JPY | Build only |
| [alpoge-rh](https://shosonoda.github.io/lean-build-reports/alpoge-rh/) · [proof network](https://shosonoda.github.io/lean-build-reports/alpoge-rh/proofnet.html) | 2026-12-10 | 175,187 | 7,208 JPY | Build only |
| [fermats-last-theorem](https://shosonoda.github.io/lean-build-reports/fermats-last-theorem/) · [proof network](https://shosonoda.github.io/lean-build-reports/fermats-last-theorem/proofnet.html) | 2026-12-09 | 60,475 | 3,929 JPY | Build only |
| [navier-stokes](https://shosonoda.github.io/lean-build-reports/navier-stokes/) · [proof network](https://shosonoda.github.io/lean-build-reports/navier-stokes/proofnet.html) | 2026-12-09 | 2,270 | 425 JPY | Build only |
| [formal-papers](https://shosonoda.github.io/lean-build-reports/formal-papers/) · [proof network](https://shosonoda.github.io/lean-build-reports/formal-papers/proofnet.html) | 2026-12-08 | 84,019 | 7,559 JPY | Build only |
| [ias-resolutions](https://shosonoda.github.io/lean-build-reports/ias-resolutions/) · [proof network](https://shosonoda.github.io/lean-build-reports/ias-resolutions/proofnet.html) | 2026-12-08 | 38,409 | 6,114 JPY | Build only |
| [openai-ym-20261028](https://shosonoda.github.io/lean-build-reports/openai-ym-20261028/) · [proof network](https://shosonoda.github.io/lean-build-reports/openai-ym-20261028/proofnet.html) | 2026-11-12 | 9,470 | 2,528 JPY | Build + bundled verification files (no Comparator) |

openai/math: openai-math-20261219, openai-math-20261212, openai-math belong to one group (Three builds of the same repository, openai/math, at different commits: the whole repository (the December 4 commit, 191,169 modules) on 2026-12-11; the formalizations of the 12 manuscripts added in the December 12 update (22,359 modules) on 2026-12-13, continuing from the artifacts of the first build; and the formalizations of the eight main results added in the December 14 and 19 updates (20,505 modules) on 2026-12-21.).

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
| [crypto-notes](https://shosonoda.github.io/lean-build-reports/crypto-notes/) ・ [証明ネットワーク](https://shosonoda.github.io/lean-build-reports/crypto-notes/proofnet.html) | 2026-12-23 | 212,569 | 116,622 円 | ビルドのみ |
| [formal-papers-all](https://shosonoda.github.io/lean-build-reports/formal-papers-all/) ・ [証明ネットワーク](https://shosonoda.github.io/lean-build-reports/formal-papers-all/proofnet.html) | 2026-12-22 | 215,028 | 20,781 円 | ビルドのみ |
| [openai-math-20261219](https://shosonoda.github.io/lean-build-reports/openai-math-20261219/) ・ [証明ネットワーク](https://shosonoda.github.io/lean-build-reports/openai-math-20261219/proofnet.html) | 2026-12-21 | 20,505 | 2,055 円 | ビルドのみ |
| [openai-math-20261212](https://shosonoda.github.io/lean-build-reports/openai-math-20261212/) ・ [証明ネットワーク](https://shosonoda.github.io/lean-build-reports/openai-math-20261212/proofnet.html) | 2026-12-13 | 22,359 | 2,565 円 | ビルドのみ |
| [openai-math](https://shosonoda.github.io/lean-build-reports/openai-math/) ・ [証明ネットワーク](https://shosonoda.github.io/lean-build-reports/openai-math/proofnet.html) | 2026-12-11 | 191,169 | 19,015 円 | ビルドのみ |
| [alpoge-anonymous-claude](https://shosonoda.github.io/lean-build-reports/alpoge-anonymous-claude/) ・ [証明ネットワーク](https://shosonoda.github.io/lean-build-reports/alpoge-anonymous-claude/proofnet.html) | 2026-12-15 | 100,481 | 9,846 円 | ビルドのみ |
| [cfsg](https://shosonoda.github.io/lean-build-reports/cfsg/) ・ [証明ネットワーク](https://shosonoda.github.io/lean-build-reports/cfsg/proofnet.html) | 2026-12-13 | 229,751 | 24,285 円 | ビルドのみ |
| [symmetric-q-stability-lean](https://shosonoda.github.io/lean-build-reports/symmetric-q-stability-lean/) ・ [証明ネットワーク](https://shosonoda.github.io/lean-build-reports/symmetric-q-stability-lean/proofnet.html) | 2026-12-12 | 656,221 | 331,098 円 | ビルド ＋ 作者のバックボーン検証（Comparator なし） |
| [mathlib4](https://shosonoda.github.io/lean-build-reports/mathlib4/) ・ [証明ネットワーク](https://shosonoda.github.io/lean-build-reports/mathlib4/proofnet.html) | 2026-12-10 | 8,769 | 397 円 | ビルドのみ |
| [alpoge-rh](https://shosonoda.github.io/lean-build-reports/alpoge-rh/) ・ [証明ネットワーク](https://shosonoda.github.io/lean-build-reports/alpoge-rh/proofnet.html) | 2026-12-10 | 175,187 | 7,208 円 | ビルドのみ |
| [fermats-last-theorem](https://shosonoda.github.io/lean-build-reports/fermats-last-theorem/) ・ [証明ネットワーク](https://shosonoda.github.io/lean-build-reports/fermats-last-theorem/proofnet.html) | 2026-12-09 | 60,475 | 3,929 円 | ビルドのみ |
| [navier-stokes](https://shosonoda.github.io/lean-build-reports/navier-stokes/) ・ [証明ネットワーク](https://shosonoda.github.io/lean-build-reports/navier-stokes/proofnet.html) | 2026-12-09 | 2,270 | 425 円 | ビルドのみ |
| [formal-papers](https://shosonoda.github.io/lean-build-reports/formal-papers/) ・ [証明ネットワーク](https://shosonoda.github.io/lean-build-reports/formal-papers/proofnet.html) | 2026-12-08 | 84,019 | 7,559 円 | ビルドのみ |
| [ias-resolutions](https://shosonoda.github.io/lean-build-reports/ias-resolutions/) ・ [証明ネットワーク](https://shosonoda.github.io/lean-build-reports/ias-resolutions/proofnet.html) | 2026-12-08 | 38,409 | 6,114 円 | ビルドのみ |
| [openai-ym-20261028](https://shosonoda.github.io/lean-build-reports/openai-ym-20261028/) ・ [証明ネットワーク](https://shosonoda.github.io/lean-build-reports/openai-ym-20261028/proofnet.html) | 2026-11-12 | 9,470 | 2,528 円 | ビルド ＋ 付属の検証ファイル（Comparator なし） |

openai/math: openai-math-20261219、openai-math-20261212、openai-math は同じグループです（同じリポジトリ openai/math の、3 つの時点のビルドです。2026-12-11 に全体（12 月 4 日のコミット、191,169 モジュール）をビルドし、2026-12-13 に、12 月 12 日の更新で追加された 12 本の論文の形式化（22,359 モジュール）を、前回の成果物を引き継いでビルドしました。2026-12-21 に、12 月 14 日と 19 日の更新で追加された 8 つの主結果の形式化（20,505 モジュール）をビルドしました。）。

「範囲」の「ビルドのみ」は、Comparator による検証を含まないことを表します。


別のページで公開しているレポート:

- [alpoge-rh（検証の報告）](https://shosonoda.github.io/lean-rh-alpoge/) — Alpöge による Riemann 予想の Lean 形式証明の独立ビルド報告（範囲: ビルド ＋ Comparator 検証）

連絡先: Sho Sonoda (RIKEN / CyberAgent) ・ sho.sonoda@riken.jp

このリポジトリの内容はすべて生成物です（`index.html`、`<プロジェクト>/index.html`、`projects.json`）。

# Future Determination Bias (FDB) — スタートページ

この Wiki は FDB (Future Determination Bias) 理論の概要と、詳細ドキュメントへの入り口をまとめたものです。物理学部卒レベルで GR を知っている読者が、最初の数分で「何が新しく、どこで GR と一致/相違するのか」を掴めるように構成しています。

## FDB とは（超概要）
- **情報流ドリフト**として重力を再定義：超低エネルギー EM 背景 (ULE‑EM) の監視率勾配が有効ポテンシャルを与える。
- **局所・強重力では GR と同型**：1/r² 幾何・測地線・重力赤方偏移・SIS レンズは一致。
- **銀河外縁で 1/r 実効項**：銀河–ボイド界面の波導で 1/r ドリフトが立ち上がり、平坦回転曲線と BTFR を自然に再現。
- **ゼロ自由度検証**：強レンズ H1 比 \(R=\theta_E' c^2/(2\pi v_c^2)=1\) を中央値と散布で即チェック。重計算不要。

## 最新 PDF
- **英語版論文 (main.pdf)** — 最新リリース: [download](https://github.com/genki/gravitation/releases/latest/download/main.pdf)
- **日本語解説書 (main.ja.pdf)** — 最新リリース: [download](https://github.com/genki/gravitation/releases/latest/download/main.ja.pdf)

## 関連ページ
- [FDB heavy mode χ 準粒子](FDB-chi) — ULE‑EM 内部の heavy モード（準粒子）解説。ガンマ線や殻内分布の話をまとめています。
- [Informing Tensor](Informing-Tensor) — ULE-EM 前波が担うスピン2テンソル場 \(I_{\mu\nu}\) の定義と GR との対応。
- **English versions:** [FDB heavy mode χ (EN)](FDB-chi-EN), [Informing Tensor (EN)](Informing-Tensor-EN)

## すぐ再現したい人向けメモ
1. `git clone https://github.com/genki/gravitation` の後、`make refresh` で英語/日本語 PDF を再生成（Pandoc + XeLaTeX が必要）。
2. H1 比テスト: `src/analysis/h1_ratio_test.py` （データは `data/strong_lensing/`）。
3. SPARC/BTFR: `src/scripts/sparc_sweep.py` → `build/sparc_aicc.csv` と図を生成。

詳細はリポジトリの README と各 PDF の “Data & code availability” を参照してください。

## 用語クイック参照
- **ULE‑EM**: 超低エネルギーの Proca 型電磁場。
- **H1 比**: \(R=\theta_E' c^2/(2\pi v_c^2)\); \(v_c=\sqrt{2}\sigma\) 軸で 2π 固定。
- **波導**: 銀河–ボイド界面のプラズマ勾配で EM が界面に沿ってガイドされ、1/r フラックスになる。

---
更新履歴: 2025-11-26 スタートページ新設。

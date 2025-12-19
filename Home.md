# Future Determination Bias (FDB) — スタートページ

この Wiki は FDB (Future Determination Bias) 理論の概要と、詳細ドキュメントへの入り口をまとめたものです。物理学部卒レベルで GR を知っている読者が、最初の数分で「何が新しく、どこで GR と一致/相違するのか」を掴めるように構成しています。

## What is FDB?（3行で）
- **重力の再解釈**: GR と同型の 1/r² 幾何を、超低エネルギー電磁場（**ULE‑EM**）前波による情報ドリフトとして読み替える枠組み。
- **基礎一貫性**: レンズ効果や重力波など既存の検証と同じ数学的構造を保ち、自由度を増やさずに記述する。
- **条件付き拡張**: 特定スケール／環境では同じ枠組みから 1/r 的有効力が立ち上がりうるため、銀河回転や BTFR も同一規格化で扱える余地を持つ。

## FDB とは（もう少し詳しく）
- **情報流ドリフト**として重力を再定義：超低エネルギー EM 背景 (ULE‑EM) の監視率勾配が有効ポテンシャルを与える。
- **局所・強重力では GR と同型**：1/r² 幾何・測地線・重力赤方偏移・SIS レンズは一致。
- **銀河外縁で 1/r 実効項**：銀河–ボイド界面の波導で 1/r ドリフトが立ち上がり、平坦回転曲線と BTFR を自然に再現。
- **ゼロ自由度検証**：強レンズ H1 比 $R=\theta_E' c^2/(2\pi v_c^2)=1$ を中央値と散布で即チェック。重計算不要。

## 最新 PDF
- **英語版論文 (main.pdf)** — 最新リリース: [download](https://github.com/genki/gravitation/releases/latest/download/main.pdf)
- **日本語解説書 (main.ja.pdf)** — 最新リリース: [download](https://github.com/genki/gravitation/releases/latest/download/main.ja.pdf)

## Key objects quick ref
- **ULE‑EM**: 超低エネルギーの Proca 型電磁場。  
- **informing tensor** $I_{\mu\nu}$: ULE‑EM 前波を TT 射影で束ねたスピン2テンソル（GW セクターは GR と同型）。  
- **monitoring rate** $\Gamma(x)$: 位置の連続測位レート。勾配が加速度 $\mathbf a\propto-\nabla\Gamma$ を与える。  
- **情報ポテンシャル** $\Phi_{\rm FDB}$: $\Gamma$ を畳み込んだ有効ポテンシャル（外縁で $1/r$ 形）。  

## 観測との接点（入口）
- **H1（強レンズ比）**: $R=\theta_E' c^2/(2\pi v_c^2)=1$ を中央値・散布で判定（パラメータ0）。  
- **SPARC 回転曲線**: 外縁 $r\ge2.5R_d$ の $\Delta v^2=\mathrm{median}(v_{\rm obs}^2-v_{\rm bar}^2)$ が一定か。  
- **BTFR**: 傾き1固定、切片 $b=\mathrm{median}(y-x)$ で $v^4\propto M_{\rm bar}$ を検証。  

## 関連ページ
- [FDB heavy mode χ 準粒子](FDB-chi) — ULE‑EM 内部の heavy モード（準粒子）解説。ガンマ線や殻内分布の話をまとめています。
- [Informing Tensor](Informing-Tensor) — ULE-EM 前波が担うスピン2テンソル場 $I_{\mu\nu}$ の定義と GR との対応。
- [計算場宇宙論（Computing Field）](Computing-Field) — ULE‑EM（情報ソリトン）と advanced Hopfion（物質ソリトン）で「時間=H-index」「質量=ドレッシング」「重力=情報流勾配」をまとめたノート。
- [計算場理論（Computing Univ）](Computing-Univ) — 縮小共形宇宙・EM Hopfion・情報カーネル・共形揺らぎを「外部視点＝計算法則」として統合した記事。
- [2ソリトン共鳴（Two Solitons）](2-Solitons) — 縮小宇宙（共形時間）での2ソリトン共鳴と、中心近傍での局所収束（新核+外向き放射）の証明スケッチ。
- [Information Kernel $K_H$](Information-Kernel) — 共形電磁場を非局所に畳み込み、ヘリシティ密度/流束からトポロジカル情報を読む枠組み。
- **English versions:** [FDB heavy mode χ (EN)](FDB-chi-EN), [Informing Tensor (EN)](Informing-Tensor-EN)
- **用語集**: [FDB-Glossary](FDB-Glossary) — 用語と記号の簡易辞典。  
- **数式ノート**: [FDB-Math-Notes](FDB-Math-Notes) — Proca 方程式・H1 定義など式の補足。  

## すぐ再現したい人向けメモ
1. `git clone https://github.com/genki/gravitation` の後、`make refresh` で英語/日本語 PDF を再生成（Pandoc + XeLaTeX が必要）。
2. H1 比テスト: `src/analysis/h1_ratio_test.py` （データは `data/strong_lensing/`）。
3. SPARC/BTFR: `src/scripts/sparc_sweep.py` → `build/sparc_aicc.csv` と図を生成。

詳細はリポジトリの README と各 PDF の “Data & code availability” を参照してください。

## 用語クイック参照
- **ULE‑EM**: 超低エネルギーの Proca 型電磁場。
- **H1 比**: $R=\theta_E' c^2/(2\pi v_c^2)$; $v_c=\sqrt{2}\sigma$ 軸で 2π 固定。
- **波導**: 銀河–ボイド界面のプラズマ勾配で EM が界面に沿ってガイドされ、1/r フラックスになる。

---
更新履歴: 2025-11-26 スタートページ新設。

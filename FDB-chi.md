# FDB heavy mode χ 準粒子

**概要** — FDB（Future Determination Bias）における heavy mode χ は、超低エネルギー電磁場 (ULE‑EMW) セクターの **重い固有振動モード（準粒子）** です。質量は WIMP スケール（50–500 GeV 程度）、電荷・色荷は 0 で標準模型とはごく弱く結合し、銀河のエバネッセント層の殻の内部に局所的に存在します。宇宙全体に均一に広がる DM とは異なり、殻の外では元の超低周波 EM モードに溶けて識別されません。

## 位置づけ
- ULE‑EMW の内部自由度として現れる **quasi‑particle**。重力そのものの主役ではなく、FDB 本体（情報流＋波導構造）に付随する励起モード。
- 銀河–ボイド界面の**エバネッセント場＋プラズマ勾配**が強い殻の内部だけで定義され、外に出ると消失（連続モードに再変換）。

## 有効場とパラメータ
重いスカラー場として書ける最小形：
- ラグランジアン \( \mathcal{L}_\text{free} = \tfrac12 (\partial_\mu\chi)(\partial^\mu\chi) - \tfrac12 m_\chi^2 \chi^2 \)
- 想定質量域: \(50\text{–}500\,\mathrm{GeV}\)（ガンマ線 10–100 GeV 帯に対応）
- コンプトン長: \( \lambda_C = \hbar/(m_\chi c) \)
  - \(m_\chi=100\,\mathrm{GeV} \Rightarrow \lambda_C \approx 2\times10^{-18}\,\mathrm{m}\)
  - \(m_\chi=500\,\mathrm{GeV} \Rightarrow \lambda_C \approx 4\times10^{-19}\,\mathrm{m}\)
  - 天体物理スケールでは点粒子近似で十分。

## 生成（モード変換）
エバネッセント層の殻で、
\(
Q_\chi(\mathbf r) \propto |\vec E_\text{ULE}(\mathbf r)|^2\,|\nabla n_e(\mathbf r)|^2
\)
のように、ULE‑EM 強度とプラズマ密度勾配に比例して χ–反χ ペアが対生成。殻のポテンシャルと銀河重力で局所的に閉じ込められる。

## 安定性・対消滅
- 数密度 \(n_\chi\)、有効断面積 \(\langle\sigma v\rangle \sim 10^{-26\text{–}25}\,\mathrm{cm^3/s}\) をとると
  \( \tau_\text{ann} \,\equiv\, 1/(n_\chi\langle\sigma v\rangle) \sim 10^{26}\,\mathrm{s} \)。
- 宇宙年齢 \( \sim 4\times10^{17}\,\mathrm{s} \) の 10⁸–10⁹ 倍で、実質安定。
- ガンマ線へのリーク率は \( j_\gamma/\rho_\chi\sim10^{-26}\,\mathrm{s^{-1}} \) 程度で、FDB エネルギー密度から見て自然なオーダー。

## ガンマ線観測との関係
- \(\chi\chi \to \text{SM} \to \pi^0 \to \gamma\gamma\) などで **10–100 GeV** 帯の γ を生成可能。J-factor 形 \((\propto\int\rho_\chi^2 ds)\) の球対称ハローを与え、GC excess 風の分布を再現できる。
- 矮小銀河では殻・プラズマ勾配が弱いため \(Q_\chi\) が小さく、γ が非検出でも自然。

## MSP 説との比較
- MSP: バルジ内多数のパルサー → 点源の重ね合わせ。球対称ハロー成分は説明しにくい。
- χ heavy mode: 殻内で生成された準粒子の対消滅 → \(\rho^2\) 依存の球対称ハロー。MSP 成分との混在もあり得る。

## 時間発展（概略）
生成・消失・漏れをまとめると、\( \frac{dn_\chi}{dt} = Q_\text{prod} - \langle\sigma v\rangle n_\chi^2 - \Gamma_\text{leak} n_\chi \)

銀河形成後はおおむね \( dn_\chi/dt \approx 0 \) の準定常状態にあるとみなせる。
\(
\( \frac{dn_\chi}{dt} = Q_\text{prod} - \langle\sigma v\rangle n_\chi^2 - \Gamma_\text{leak} n_\chi \)
\)
銀河形成後はおおむね \(dn_\chi/dt \approx 0\) の準定常状態にあるとみなせる。

## まとめ
- **何か**: ULE‑EMW セクターの重い固有振動モード（準粒子）。
- **どこに**: 銀河のエバネッセント殻の内側だけ。外では連続モードに溶ける。
- **何を説明**: 銀河中心 10–100 GeV γ を χχ 対消滅で説明しうる。重力本体は FDB（情報流＋波導）であり、χ は付随モード。

---

全文はリポジトリ内の `kai_particle.md` を参照してください。

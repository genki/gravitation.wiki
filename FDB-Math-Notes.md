# FDB Math Notes（やさしめ補足）

## Proca 方程式と Yukawa 核
Lagrangian:
\[
\mathcal{L}= -\tfrac14 F_{\mu\nu}F^{\mu\nu}+\tfrac12\mu_\gamma^{2}A_\mu A^\mu - J_\mu A^\mu,\quad \mu_\gamma=m_\gamma c/\hbar .
\]
静電ポテンシャルは Yukawa 形 \( \propto e^{-r/\lambda_C}/r \) で \(\lambda_C=\hbar/(m_\gamma c)\)。

## Wavefront Green 関数
光円錐上にのみサポートを持つ前縁:
\[
G_{\rm front}(x,x')=\frac{1}{2\pi}\,\theta(t-t')\,\delta((x-x')^2).
\]
界面（波導）を通過する成分のみが informing tensor の核になる。

## Informing tensor
TT 射影付きで定義:
\[
I_{\mu\nu}(x)=\kappa(P_{\rm TT})_{\mu\nu}{}^{\alpha\beta}\int d^4x'\,G_{\rm front}(x,x')\,T^{\rm (mat)}_{\alpha\beta}(x').
\]
真空では \(\Box I_{\mu\nu}=0,\ \partial^\mu I_{\mu\nu}=0,\ I^\mu{}_\mu=0\) → GR の GW と同型（速度 \(c\)、偏極 = スピン2のみ）。

## Monitoring rate とドリフト
連続測位の強さ \(\Gamma(x)\) を情報流強度に同一視し、
\[
\mathbf a(x) = -\alpha_m \nabla \Gamma(x),\qquad \Gamma\propto I(x).
\]
波導幾何で \(I\propto 1/r\) ⇒ \(|\mathbf a|\propto 1/r\) ⇒ \(v\simeq \text{const}\)（平坦回転）。

## 情報ポテンシャル \(\Phi_{\rm FDB}\)
\[
\Phi_{\rm FDB}(\mathbf{x}) = \int d^3x'\,K(\mathbf{x},\mathbf{x}')\,\rho(\mathbf{x}'),\qquad
K_{\rm sphere}\approx \frac{e^{-r/\lambda}}{r},\quad
K_{\rm disk}\sim \text{waveguide\,+\,loop強化}.
\]
銀河外縁では \(K_{\rm disk}\) が 1/r 力を支配し、BTFR/回転曲線を統一。

## H1 ratio（ゼロ自由度）
\[
R \equiv \frac{\theta_E' c^2}{2\pi v_c^2},\quad
\theta_E'=\theta_E\frac{D_s}{D_{ls}},\quad
v_c=\sqrt{2}\sigma .
\]
切片 \(b_0=\log_{10}(2\pi)-2\log_{10}c\)。中央値 \(m_R\) と散布 \(s_R\)（1.4826×MAD）だけを報告。

## BTFR（傾き1）
\(x=\log_{10}M_{\rm bar},\ y=\log_{10}v_{\rm flat}^4\); 直線 \(y=x+b\) で \(b=\mathrm{median}(y-x)\)。 \(\Delta v^2\equiv v_{\rm obs}^2-v_{\rm bar}^2\) が一定 → \(L_0=GM_{\rm bar}/\Delta v^2\)。

詳細は main.pdf / main.ja.pdf の各節・付録を参照。

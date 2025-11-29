# FDB Glossary / 用語集

- **ULE‑EM (Ultra‑Low‑Energy EM)**  
  超低エネルギーの Proca 電磁場。コンプトン長 \(\lambda_C\sim10^{1}\text{--}10^{2}\,\mathrm{kpc}\) を想定し、宇宙網や銀河外縁で導波・反射される。

- **Wavefront (前波)**  
  ULE‑EM の光円錐上に載った因果的前縁。グリーン関数 \(G_{\rm front}\) で表し、informing tensor の核になる。

- **Informing tensor \(I_{\mu\nu}\)**  
  ULE‑EM 前波を TT 射影で束ねたスピン2テンソル。定義  
  \[
  I_{\mu\nu}(x)=\kappa(P_{\rm TT})_{\mu\nu}{}^{\alpha\beta}\int d^4x'\,G_{\rm front}(x,x')T^{\rm (mat)}_{\alpha\beta}(x')
  \]
  真空では GR の \(h_{\mu\nu}^{\rm TT}\) と同型（速度 \(c\)、スピン2偏極）。

- **Monitoring rate \(\Gamma(x)\)**  
  情報の連続測位レート [s\(^{-1}\)]。勾配が加速度を与える: \(\mathbf a=-\alpha_m\nabla\Gamma(x)\)。

- **Information potential \(\Phi_{\rm FDB}\)**  
  \(\Gamma\) を畳み込んで得る有効ポテンシャル。外縁では \(1/r\) 形となり、平坦回転・BTFR を与える。

- **Waveguide (導波路)**  
  銀河–ボイド界面で ULE‑EM が全反射し、フラックス保存が球面 \(1/r^2\) から円筒 \(1/r\) に切り替わる幾何。

- **Evanescent depth \(\delta\)** / **Leak length \(\lambda_{\rm eff}\)**  
  界面へのしみ出し距離 / 有効漏洩長。 \(\lambda_{\rm eff}^{-1}=\lambda_C^{-1}+L_{\rm wg}^{-1}\)。

- **H1 ratio (strong lens)**  
  \(R\equiv \theta_E' c^2/\(2\pi v_c^2\)\), \(\theta_E'=\theta_E D_s/D_{ls}\), \(v_c=\sqrt{2}\sigma\). 分母は常に \(2\pi v_c^2\)（\(\sigma\) 軸なら \(4\pi\sigma^2\)）。

- **BTFR (slope‑1 form)**  
  \(y=\log_{10}v_{\rm flat}^4\), \(x=\log_{10}M_{\rm bar}\); 直線 \(y=x+b\) で \(b=\mathrm{median}(y-x)\)。

- **\(\Delta\mathrm{AICc}\)**  
  \(\mathrm{AICc}_{\rm FDB}-\mathrm{AICc}_{\rm NFW}\); 負が FDB 有利。外縁 \(r\ge2.5R_d\) を主指標に採用。

付録や詳細は論文 PDF（main.pdf / main.ja.pdf）を参照。

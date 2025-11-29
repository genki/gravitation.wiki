# Informing Tensor in FDB Theory

## 1. 概観

FDB 理論において重力的相互作用は「場の歪み」ではなく、超低エネルギー電磁波（ULW-EM）の **因果的フロント（wavefront）** が担う情報伝達として描かれる。この「知らせ」をテンソル場として表すのが **informing tensor** \(I_{\mu\nu}\) である。

- GR の線形化重力波 \(h_{\mu\nu}^{\text{TT}}\) に対応するスピン2の成分を持つ  
- 宇宙網や銀河エバネッセント帯という媒質効果を含んだ「ULW-EM 前波モード」の有効表示

---

## 2. 基本アイデア

1. **通知レベル（informing）**: 物質の運動状態・慣性の偏りが ULW-EM の wavefront を通じて因果的に全空間へ届く。これを担う場が \(I_{\mu\nu}\)。
2. **ポテンシャルレベル（information potential）**: informing tensor の静的成分や蓄積が「情報ポテンシャル」\(\Phi_{\text{FDB}}\) を形づくり、その勾配が観測される重力ポテンシャルとなる。

→ ソースの運動状態を「知らせる」テンソル場として、GR の重力波＋弱場ポテンシャルの役割を FDB 的に再構成したもの。

---

## 3. 定義と構成

### 3.1 物質テンソルと Green 関数

物質のストレス・エネルギーテンソルを \(T^{\text{(mat)}}_{\alpha\beta}(x)\) とする。ULW-EM を Proca 型で書けば

$$ (\Box+\mu^2)A_\mu(x)=J_\mu(x) $$

解は遅延 Green 関数で

$$ A_\mu(x)=\int d^4x'\,G_{\text{ret}}(x,x')\,J_\mu(x') $$

Hadamard 形式で

$$ G_{\text{ret}}=G_{\text{front}}+G_{\text{tail}} $$

FDB では「重力的情報」を担うのは **front 部のみ**。ミンコフスキー背景・\(\mu\to0\) で

$$ G_{\text{front}}(x,x')=\frac{1}{2\pi}\,\theta(t-t')\,\delta\!\big((x-x')^2\big) $$

### 3.2 TT 射影と informing tensor

背景ミンコフスキーに対する transverse-traceless 射影 \(P_{\text{TT}}\) を用いて定義：

$$ I_{\mu\nu}(x)\equiv \kappa\,(P_{\text{TT}})_{\mu\nu}{}^{\alpha\beta}\int d^4x'\,G_{\text{front}}(x,x')\,T^{\text{(mat)}}_{\alpha\beta}(x') $$

- \(\kappa\): FDB 固有結合定数（有効重力定数 \(G_{\text{eff}}\) に対応）  
- \(P_{\text{TT}}\): スピン2横波・トレースレスのみ抽出  
- 因果構造は \(G_{\text{front}}\) により常に光円錐上の前波のみが寄与

---

## 4. 運動方程式と GR 重力波との対応

### 4.1 真空中

$$ \Box I_{\mu\nu}\simeq0,\qquad \partial^\mu I_{\mu\nu}=0,\qquad I^\mu{}_\mu=0 $$

線形化 GR の重力波方程式と同型。

### 4.2 遠方場・四重極放射

遅延 front を \(G_{\text{front}}\sim\frac{1}{4\pi}\frac{\delta(t'-(t-r/c))}{r}\) とすると

$$ I_{\mu\nu}(t,\mathbf{x})\simeq \frac{\kappa}{4\pi r}(P_{\text{TT}})_{\mu\nu}{}^{\alpha\beta}\int d^3x'\,T^{\text{(mat)}}_{\alpha\beta}\!\left(t-\frac{r}{c},\mathbf{x}'\right) $$

質量四重極モーメント

$$ Q_{ij}(t)=\int d^3x'\,\rho(t,\mathbf{x}')\left(x'_i x'_j-\frac{1}{3}\delta_{ij}|\mathbf{x}'|^2\right) $$

より遠方の TT 成分

$$ I_{ij}^{\text{TT}}\simeq \frac{2G_{\text{eff}}}{c^4 r}\,\frac{d^2 Q_{ij}^{\text{TT}}}{dt^2}\bigg|_{t-r/c} $$

放射パワー（情報放射）

$$ P=-\frac{G_{\text{eff}}}{5c^5}\left\langle\dddot{Q}_{ij}\dddot{Q}_{ij}\right\rangle $$

→ GR の四重極放射公式と一致。連星パルサ軌道減衰を再現可能。

---

## 5. 通知の普遍性と情報ポテンシャル

### 5.1 通知の普遍性

front Green 関数により、ソースの運動情報は距離に依らず光円錐上で同じ内容が届く（時間遅れのみ）。GR 的な因果的普遍性を担保。

### 5.2 情報ポテンシャルとの関係

静的ポテンシャルはカーネル積分

$$ \Phi_{\text{FDB}}(\mathbf{x})=\int d^3x'\,K(\mathbf{x},\mathbf{x}')\,\rho(\mathbf{x}') $$

- 球対称では \(K_{\text{sphere}}(r)\approx e^{-r/\lambda}/r\) に近く GR/ニュートンへ漸近  
- ディスク銀河・フィラメントでは反射・導波・ループ蓄積により増幅した \(K_{\text{disk}}\) が形成され、回転曲線フラット化などを説明

---

## 6. 境界条件：銀河エバネッセント帯

銀河ディスクはプラズマ勾配と遮断帯で ULW-EM 静的成分を閉じ込める。  
informing tensor を

- 静的・超長波成分（情報ポテンシャル形成に効く）  
- 時間変化の速い成分（GR 的重力波に対応し銀河を貫通）

に分けることで、回転曲線の説明と重力波透過を両立。

---

## 7. GR との関係と課題

### 7.1 一致する部分

- 波動方程式・偏極（スピン2・2自由度）  
- 四重極放射公式 → 連星パルサ減衰と整合  
- 弱重力・低速極限で太陽系テストと整合（\(\Phi_{\text{FDB}}\) の適切な同定が前提）

### 7.2 異なる・拡張する部分

- 担体が ULW-EM の前波で具体化  
- 情報ポテンシャル核 \(K\) が幾何・トポロジー（銀河エバネッセント帯・宇宙網）に依存  
- ループ蓄積により DM 的効果や有効負圧を生む余地

### 7.3 未解決課題

- informing tensor の有効作用の構成  
- 宇宙網背景での \(G_{\text{front}}\) の厳密形  
- 構造形成シミュレーションでの \(K(\mathbf{x},\mathbf{x}')\) の具体化  
- Bullet Cluster や Lyman-α forest との詳細照合

---

## 8. まとめ

- informing tensor \(I_{\mu\nu}\) は ULW-EM の **causal wavefront** を介して \(T^{\text{(mat)}}_{\alpha\beta}\) の情報を伝えるスピン2横波・トレースレス場。  
- 線形領域では GR の重力波と同型の方程式・放射公式を持ち、観測と整合可能。  
- 静的成分の蓄積が形成する \(\Phi_{\text{FDB}}\) は構造依存で、銀河回転曲線のフラット化や宇宙加速の説明余地を与える。

FDB における「重力情報の因果的通知」を担う中核場として、informing tensor は GR 重力波テンソルの媒質付き一般化に相当する。

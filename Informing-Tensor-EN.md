# Informing Tensor in FDB Theory (English)

## 1. Overview
In FDB, gravity is rephrased as information carried only by the **causal wavefront of ultra‑low‑energy EM (ULW‑EM)**. That “notice” is represented by the **informing tensor** $I_{\mu\nu}$.
- Corresponds to the spin‑2 sector like linearized GR $h_{\mu\nu}^{\text{TT}}$
- Explicitly includes medium effects (cosmic web / galactic evanescent layers) on ULW‑EM wavefronts

---

## 2. Two‑layer picture
1. **Informing layer:** motion / inertial bias of matter is sent causally via ULW‑EM wavefronts → encoded in $I_{\mu\nu}$.
2. **Potential layer:** static / accumulated parts of $I_{\mu\nu}$ build an information potential $\Phi_{\text{FDB}}$; its gradient is the observed “gravity.”

---

## 3. Definition
### 3.1 Source tensor and Green function
Stress–energy $T^{\text{(mat)}}_{\alpha\beta}(x)$; Proca‑type ULW‑EM:

$$ (\Box+\mu^2) A_\mu = J_\mu $$

$$ A_\mu(x) = \int d^4x'\, G_{\text{ret}}(x,x')\, J_\mu(x') $$

Hadamard split $G_{\text{ret}} = G_{\text{front}} + G_{\text{tail}}$. FDB keeps **front only**. In Minkowski, $\mu\to0$:

$$ G_{\text{front}}(x,x') = \frac{1}{2\pi}\,\theta(t-t')\,\delta\big((x-x')^2\big) $$

### 3.2 TT projection and informing tensor
With transverse–traceless projector $P_{\text{TT}}$:

$$ I_{\mu\nu}(x) = \kappa (P_{\text{TT}})_{\mu\nu}{}^{\alpha\beta} \int d^4x' \, G_{\text{front}}(x,x') \, T^{\text{(mat)}}_{\alpha\beta}(x') $$

- $\kappa$: coupling → effective $G_{\text{eff}}$
- $P_{\text{TT}}$: keeps spin‑2, trace‑free part

---

## 4. Dynamics and GR correspondence
### 4.1 Vacuum
$$ \Box I_{\mu\nu} \simeq 0,\quad \partial^\mu I_{\mu\nu} = 0,\quad I^\mu{}_\mu = 0 $$

Same form as GR linearized wave equation.

### 4.2 Far zone / quadrupole
With $G_{\text{front}}\sim\frac{1}{4\pi}\frac{\delta(t'-(t-r/c))}{r}$:

$$ I_{\mu\nu} \simeq \frac{\kappa}{4\pi r} (P_{\text{TT}})_{\mu\nu}{}^{\alpha\beta} \int d^3x' \, T^{\text{(mat)}}_{\alpha\beta}\left(t-\frac{r}{c},\mathbf{x}'\right) $$

Mass quadrupole:

$$ Q_{ij}=\int d^3x'\,\rho\left(x'_i x'_j-\tfrac13\delta_{ij}\lvert\mathbf{x}'\rvert^2\right) $$

Far‑field TT part:

$$ I_{ij}^{\text{TT}} \simeq \frac{2 G_{\text{eff}}}{c^4 r} \frac{d^2 Q_{ij}^{\text{TT}}}{dt^2}\bigg|_{t-r/c} $$

Radiated power:

$$ P=-\frac{G_{\text{eff}}}{5c^5}\Big\langle\dddot{Q}_{ij}\dddot{Q}_{ij}\Big\rangle $$

→ identical to GR quadrupole formula; binary pulsar decay is reproduced.

---

## 5. Universality of notice & information potential
Front Green function makes the “notice” distance‑blind (apart from light‑travel time). Static potential:

$$ \Phi_{\text{FDB}}(\mathbf{x})=\int d^3x'\,K(\mathbf{x},\mathbf{x}')\,\rho(\mathbf{x}') $$
- Spherical: $K_{\text{sphere}}\approx e^{-r/\lambda}/r$ → Newton/Yukawa‑like  
- Disks/filaments: reflections & guiding amplify $K_{\text{disk}}$ → flat rotation curves.

---

## 6. Boundary conditions (galactic evanescent layer)
- Static ultra‑long modes trapped → boost $\Phi_{\text{FDB}}$ inside disks.
- Fast modes pass through as informing radiation → compatible with LIGO/Virgo/KAGRA detections.

---

## 7. Agreement / extension vs GR
**Agrees:** wave equation, spin‑2 polarization, quadrupole power, weak‑field solar‑system limit (with suitable $\Phi_{\text{FDB}}$).  
**Extends:** explicit carrier (ULW‑EM front), geometry‑dependent kernel $K$, loop accumulation allowing DM‑like and acceleration effects.  
**Open:** full effective action, $G_{\text{front}}$ on cosmic‑web backgrounds, concrete $K(\mathbf{x},\mathbf{x}')$ for simulations, Bullet Cluster / Lyman‑α comparisons.

---

## 8. Summary
- $I_{\mu\nu}$: spin‑2 TT field of ULW‑EM causal fronts conveying $T^{\text{(mat)}}$ information.  
- Linear sector = GR gravity waves; static accumulation yields structure‑dependent $\Phi_{\text{FDB}}$ that can flatten galaxy rotation curves and allow cosmic acceleration.  
- Serves as the FDB carrier of “gravitational notice,” i.e., a medium‑aware generalization of GR’s wave tensor.

# Informing Tensor in FDB Theory (English, full version)

## 1. Overview
In the FDB picture, gravity is not “curvature of spacetime” but **information transport** carried solely by the causal wavefront of ultra‑low‑energy EM (ULW‑EM). That carrier field is the **informing tensor** $I_{\mu\nu}$.

- Corresponds to the spin‑2 part of linearized GR ($h_{\mu\nu}^{\text{TT}}$)  
- Explicitly includes medium effects of the cosmic web and galactic evanescent layers on ULW‑EM wavefronts

---

## 2. Basic idea (two layers)
1. **Informing layer:** Motion / inertial bias of matter is broadcast causally by ULW‑EM wavefronts; this is encoded in $I_{\mu\nu}$.
2. **Potential layer:** Static or accumulated parts of $I_{\mu\nu}$ build an “information potential” $\Phi_{\text{FDB}}$ whose gradient is the observed gravitational potential.

Thus $I_{\mu\nu}$ “tells” the state of sources, reconstituting the role of GR’s waves + weak‑field potential.

---

## 3. Definition: building the informing tensor

### 3.1 Matter tensor and Green function
Stress–energy of matter: $T^{\text{(mat)}}_{\alpha\beta}(x)$.  
For ULW‑EM (Proca‑type):

$$ (\Box+\mu^2)A_\mu(x) = J_\mu(x) $$

Solution with retarded Green function:

$$ A_\mu(x) = \int d^4x'\, G_{\text{ret}}(x,x')\, J_\mu(x') $$

Hadamard split:

$$ G_{\text{ret}} = G_{\text{front}} + G_{\text{tail}} $$

FDB: only the **front** part carries “gravitational” information. Minkowski, $\mu\to0$:

$$ G_{\text{front}}(x,x') = \frac{1}{2\pi}\,\theta(t-t')\,\delta\!\big((x-x')^2\big) $$

### 3.2 TT projection and definition
Introduce the transverse–traceless projector $P_{\text{TT}}$ (spin‑2, trace‑free). Define

$$
I_{\mu\nu}(x) \equiv \kappa\,
(P_{\text{TT}})_{\mu\nu}{}^{\alpha\beta}
\int d^4x'\,
G_{\text{front}}(x,x')\,
T^{\text{(mat)}}_{\alpha\beta}(x')
$$

- $\kappa$: FDB coupling (maps to effective $G_{\text{eff}}$)  
- $P_{\text{TT}}$: keeps only the spin‑2 transverse traceless part  
- $G_{\text{front}}$: causal wavefront; support only on the light cone

Embedded properties:
- **Causality:** only light‑cone front contributes.  
- **Spin‑2:** only two GR‑like polarizations remain.

---

## 4. Equations of motion and GR correspondence

### 4.1 Vacuum

$$ \Box I_{\mu\nu} \simeq 0,\quad \partial^\mu I_{\mu\nu}=0,\quad I^\mu{}_\mu=0 $$

Same form as the linearized GR wave equation.

### 4.2 Far zone & quadrupole

With $G_{\text{front}}\sim\frac{1}{4\pi}\frac{\delta(t'-(t-r/c))}{r}$:

$$ I_{\mu\nu} \simeq \frac{\kappa}{4\pi r}(P_{\text{TT}})_{\mu\nu}{}^{\alpha\beta} \int d^3x'\, T^{\text{(mat)}}_{\alpha\beta}\left(t-\frac{r}{c},\mathbf{x}'\right) $$

Mass quadrupole:

$$ Q_{ij} = \int d^3x'\,\rho(t,\mathbf{x}')\left(x'_i x'_j-\tfrac13\delta_{ij}|\mathbf{x}'|^2\right) $$

Far‑field TT part:

$$ I_{ij}^{\text{TT}} \simeq \frac{2G_{\text{eff}}}{c^4 r}\,\frac{d^2 Q_{ij}^{\text{TT}}}{dt^2}\bigg|_{t-r/c} $$

Radiated power (informing radiation):

$$ P = -\frac{G_{\text{eff}}}{5c^5}\Big\langle \dddot{Q}_{ij}\dddot{Q}_{ij} \Big\rangle $$

→ Identical to GR quadrupole formula; binary pulsar decay is reproduced.

---

## 5. “Universality of notice” and the information potential

### 5.1 Universality (distance‑blind front)
Because $G_{\text{front}}$ lives on the light cone, the “notice” about source motion reaches near and far observers identically (up to light‑travel time). GR‑like universality is preserved.

### 5.2 Link to the potential $\Phi_{\text{FDB}}$

$$ \Phi_{\text{FDB}}(\mathbf{x}) = \int d^3x'\, K(\mathbf{x},\mathbf{x}')\, \rho(\mathbf{x}') $$

The kernel $K$ includes static parts of $I_{\mu\nu}$, loop accumulation, reflections:
- Spherical systems: $K_{\text{sphere}}\approx e^{-r/\lambda}/r$ (Newton/Yukawa‑like).  
- Disks/filaments: waveguiding and loops amplify $K_{\text{disk}}$, producing flat rotation curves.

---

## 6. Boundary conditions: galactic evanescent layer
- Static ultra‑long ULW‑EM modes are trapped in the disk’s evanescent zone → boost $\Phi_{\text{FDB}}$ locally.
- Faster modes transmit as informing radiation → consistent with LIGO/Virgo/KAGRA detections from distant binaries.

Splitting modes this way lets FDB explain disk rotation (static) while allowing GW transparency (dynamic).

---

## 7. Agreement with / extension beyond GR

**Agrees**
- Wave equation & spin‑2 polarization  
- Quadrupole power formula (binary pulsar decay)  
- Weak‑field solar‑system limit when $\Phi_{\text{FDB}}$ is identified appropriately

**Extends**
- Explicit carrier: ULW‑EM front (medium‑aware)  
- Geometry‑dependent kernel $K$ (evanescent layer / cosmic web topology)  
- Loop accumulation → DM‑like effects or effective negative pressure (cosmic acceleration) possible

**Open issues**
- Full effective action for $I_{\mu\nu}$  
- Exact $G_{\text{front}}$ on cosmic‑web backgrounds  
- Concrete $K(\mathbf{x},\mathbf{x}')$ for structure‑formation simulations  
- Tests vs. Bullet Cluster, Lyman‑α forest, etc.

---

## 8. Summary
- $I_{\mu\nu}$: spin‑2 TT field of ULW‑EM causal fronts conveying $T^{\text{(mat)}}$ information.  
- Linear sector = GR gravity waves; static accumulation yields structure‑dependent $\Phi_{\text{FDB}}$ that can flatten galaxy rotation curves and allow cosmic acceleration.  
- Serves as the FDB carrier of “gravitational notice,” a medium‑aware generalization of the GR wave tensor.

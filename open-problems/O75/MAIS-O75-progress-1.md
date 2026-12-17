# Progress report for [MAIS-O75](../MAIS-O75.md)

## [*Entropic Selection Between Two Flat Strata on the Torus*](https://github.com/xiaohuang-6/mais-o75-two-stratum-entropic-selection/tree/ee843ca102927aa021723abafd95d36dc97489b6) ([PDF](https://github.com/xiaohuang-6/mais-o75-two-stratum-entropic-selection/blob/ee843ca102927aa021723abafd95d36dc97489b6/proof.pdf))

*Xiao Huang (with AI assistance via Google Antigravity 2.0) · December 2026 · Checked and repaired by Bhagyesh Kumar (with Claude Fable 5.2 verification check) · MAIS-O75 remains open for the uniform hitting law across the separatrix in part (c).*

**[Companion repository (`ee843ca`)](https://github.com/xiaohuang-6/mais-o75-two-stratum-entropic-selection/tree/ee843ca102927aa021723abafd95d36dc97489b6)** · [Submission and review thread](https://github.com/Math-for-AI-Safety/MAIS/issues/73)

## What is established

Together with three short repairs supplied during review by Bhagyesh Kumar, Xiao Huang's manuscript establishes parts (a) and (b) in full and part (c) from the named starting point and inside each open basin.

- **Part (a) — Sharp exit time ($b = 1$).** Starting from $X_0 = (0, \pi/2)$ under isotropic Langevin dynamics $dX_t = -\nabla L(X_t)\ dt + \sqrt{2\varepsilon}\ dB_t$, the explicit two-dimensional Poisson corrector

```math
\Phi_\varepsilon(x,y) = \frac{\sin^2 y - \sin^2 \rho}{2\varepsilon} + \frac{2\cos^2 y \log(\cos x)}{\varepsilon}\chi(x)
```

  cancels the $O(\varepsilon^{-1})$ gradient terms identically on the collar around $\lbrace x = 0\rbrace$. Paired with the transverse exponential Lyapunov barrier $W(x) = \exp(\tfrac12 \sin^4\rho \sin^2 x / \varepsilon)$ and Bhagyesh Kumar's barrier repair $g(y) = (y-\rho)(\pi-\rho-y)/(2\varepsilon)$ (which satisfies $\mathcal{L}_\varepsilon g \le -1$ on $\mathbb{T}^1 \times [\rho, \pi-\rho]$, giving a uniform first-moment and hence second-moment bound directly via the Markov property), this yields

```math
\mathbb{E}_{(0,\pi/2)}[\tau_H] = \frac{\cos^2 \rho}{2\varepsilon}\Bigl(1 + O\bigl(\varepsilon \log^2(1/\varepsilon)\bigr)\Bigr), \qquad b = 1.
```

  This rigorously confirms the $b = 1$ scaling predicted heuristically by Martin Larsson's two-axis Bessel limit [[L26]](../../references/L26.md).

- **Part (b) — Sharp relaxation time ($a = 5/4$, no logarithmic factor).** Laplace asymptotics give $Z_\varepsilon = \frac{\sqrt{2}\ \Gamma(1/4)^3}{\sqrt{\pi}}\varepsilon^{1/4}(1 + o(1))$. An odd vertical-bridge test function gives the upper bound $\lambda_1(-\mathcal{L}_\varepsilon) \le \bigl(\frac{16\sqrt{2}}{\Gamma(1/4)^3} + o(1)\bigr)\varepsilon^{5/4}$, and a Muckenhoupt–Hardy basin decomposition around $\lbrace y = 0\rbrace$ and $\lbrace y = \pi\rbrace$ bridged across $\lbrace |x| \le \varepsilon^{1/2}\rbrace$ yields $\lambda_1(-\mathcal{L}_\varepsilon) \ge c_- \varepsilon^{5/4}$ (using a factor of 2 on the intra-basin terms in the final variance decomposition, since the rectangle anchors are not conditional basin means — Bhagyesh Kumar's repair). Hence $t_{\mathrm{rel}}(\varepsilon) = \Theta(\varepsilon^{-5/4})$ with $a = 5/4$.
  *(Note on the subleading term of $Z_\varepsilon$: the manuscript's claimed $O(\varepsilon^{1/2})$ relative remainder is actually true — numerically, the relative error divided by $\sqrt{\varepsilon}$ settles near $-0.077$, because the $\varepsilon^{1/4}$ relative / $\varepsilon^{1/2}$ absolute contribution cancels via the regularized value $\int_0^{2\pi} \sin^{-2}y\ dy = 0$ — though the written proof justifies only $O(\varepsilon^{1/4})$ relative error, which already suffices for $a = 5/4$.)*

- **Part (c) — Degenerate noise $\sqrt{2\varepsilon L}$ (convergence and off-separatrix hitting laws).** On each open cell of $\mathbb{T}^2 \setminus W_0$, $\log L(X_t)$ has globally bounded drift and diffusion coefficients, so $\tau_{W_0} = +\infty$ a.s. Under the random clock $s(t) = \int_0^t L(X_u)\ du$, the process decouples into two independent 1D Feller-exit diffusions for $0 < \varepsilon < 2$, proving almost-sure convergence $X_t \to X_\infty \in W_0$.
  - From the named starting point $X_0 = (\pi/4, \pi/2)$, $X_\infty$ concentrates on $\lbrace x = 0\rbrace$ with $(X_\infty^{(2)} - \pi/2)/\sqrt{\varepsilon} \xrightarrow{d} \mathcal{N}(0, 3/4)$.
  - Uniformly on compact subsets strictly inside each open regime: $\cos^2 x_0 > |\cos y_0|$ selects the vertical stratum ($\lambda = 1/2$) at $\cos y_\ast = \cos y_0 / \cos^2 x_0$, and $|\cos y_0| > \cos^2 x_0$ selects the horizontal stratum ($\lambda = 1/4$) at $\cos^2 x_\ast = \cos^2 x_0 / |\cos y_0|$.
  - **Variance repair (Bhagyesh Kumar):** In Proposition 4.1(a) of the manuscript, the arrival-time jitter contribution to the vertical-regime landing variance is missing a factor of $e^{4 s_X} = 1/\cos^2 x_0$. Including it gives the corrected timing term $\frac{8 v_\ast^2}{u_0^2}\int_0^{s_X} e^{-4r}(1 - u_0^2 e^{4r})\ dr$, verified numerically at $(u_0, v_0, \varepsilon) = (0.5, 0.2, 10^{-5})$ (formula: $5.37$ vs. manuscript's $3.82$; independent simulations: $5.34$–$5.38$). At the named start $(\pi/4, \pi/2)$, $v_\ast = 0$, so the $\mathcal{N}(0, 3/4)$ result is unaffected.

## What remains open

To complete part (c) uniformly over arbitrary compact subsets of $\mathbb{T}^2 \setminus W_0$:

- **Transition layer around the separatrix:** Away from the cell center, consider starts with $\cos^2 x_0 - |\cos y_0| = c\sqrt{\varepsilon}$. The difference between the deterministic arrival times is then on the scale of the random fluctuations. We expect the probability of vertical selection to follow a Gaussian crossover as $c$ varies. Proving this law uniformly remains open.
- **The unstable equilibrium $(\pi/2, \pi/2)$ and its neighborhood:** This point lies in $\mathbb{T}^2 \setminus W_0$ (and on the algebraic separatrix), where both deterministic hitting clocks are infinite and linearized instability rates ($\sigma_X \sim \tfrac14 \log(1/\varepsilon)$ vs. $\sigma_Y \sim \tfrac18 \log(1/\varepsilon)$) favor horizontal selection.

## Why it matters for AI safety

This is the first proved quantitative contrast between two candidate noise models on a singular optimal set with strata of different flatness ($\lambda = 1/2$ vs. $\lambda = 1/4$). Under constant isotropic noise, transversal volume drives the long-run distribution onto the flatter horizontal stratum ($\lambda = 1/4$) on polynomial timescale $\varepsilon^{-1}$ (relaxing on $\varepsilon^{-5/4}$). Under noise that vanishes at zero loss ($\sigma \propto \sqrt{L}$), the process freezes where it first arrives, so the initial condition — specifically which side of the separatrix $\cos^2 x_0 = |\cos y_0|$ it starts on — largely decides between the less flat and flatter strata. Anyone invoking training noise as a mechanism for simplicity bias needs to account for how strongly the selection depends on the noise structure.

## What to try next

- Close the remaining part (c) uniformity gap by establishing the joint arrival-time Gaussian crossover along $\cos^2 x_0 - |\cos y_0| = O(\sqrt{\varepsilon})$ and the logarithmic exit-time comparison near $(\pi/2, \pi/2)$.
- Compare this exact two-stratum test case with Larsson's general stratum-wise Dirichlet forms [[L26]](../../references/L26.md) and with label-noise SGD on matrix factorization in [MAIS-O76](../MAIS-O76.md), where the noise covariance tracks the Hessian rather than the scalar loss.

*Related: [MAIS-O75](../MAIS-O75.md) (the open problem) · [[L26]](../../references/L26.md) (Larsson's heuristic Dirichlet-form limit) · [issue #73](https://github.com/Math-for-AI-Safety/MAIS/issues/73) (submission and review thread).*

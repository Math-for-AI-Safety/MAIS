# Entropic Selection Between Two Flat Strata on the Torus

**By:** Xiao Huang ([@xiaohuang-6](https://github.com/xiaohuang-6)) · December 2026

**Record:** [MAIS-O75](../MAIS-O75.md) · Progress · Open

**Sources:** [Issue #73](https://github.com/Math-for-AI-Safety/MAIS/issues/73) · [Manuscript (PDF)](https://github.com/xiaohuang-6/mais-o75-two-stratum-entropic-selection/blob/ee843ca102927aa021723abafd95d36dc97489b6/proof.pdf) · [Companion repository (`ee843ca`)](https://github.com/xiaohuang-6/mais-o75-two-stratum-entropic-selection/tree/ee843ca102927aa021723abafd95d36dc97489b6)

**Contributions:** [@xiaohuang-6](https://github.com/xiaohuang-6) prepared the manuscript with AI assistance via Google Antigravity 2.0. Bhagyesh Kumar ([@invi-bhagyesh](https://github.com/invi-bhagyesh)) contributed the three review repairs identified below.

**Review:** [@invi-bhagyesh](https://github.com/invi-bhagyesh) reviewed the manuscript. Claude Fable 5.2 provided an additional check.

## What is established

With three repairs from [@invi-bhagyesh](https://github.com/invi-bhagyesh), the manuscript by [@xiaohuang-6](https://github.com/xiaohuang-6) establishes parts (a) and (b) in full and part (c) from the named starting point and inside each open basin.

### Part (a) — Sharp exit time

Starting from $X_0 = (0, \pi/2)$ under isotropic Langevin dynamics $dX_t = -\nabla L(X_t)\ dt + \sqrt{2\varepsilon}\ dB_t$, the explicit two-dimensional Poisson corrector

```math
\Phi_\varepsilon(x,y) = \frac{\sin^2 y - \sin^2 \rho}{2\varepsilon} + \frac{2\cos^2 y \log(\cos x)}{\varepsilon}\chi(x)
```

cancels the $O(\varepsilon^{-1})$ gradient terms identically on the collar around $\lbrace x = 0\rbrace$. Paired with the transverse exponential Lyapunov barrier $W(x) = \exp(\tfrac12 \sin^4\rho \sin^2 x / \varepsilon)$ and the barrier repair by [@invi-bhagyesh](https://github.com/invi-bhagyesh) $g(y) = (y-\rho)(\pi-\rho-y)/(2\varepsilon)$ (which satisfies $\mathcal{L}_\varepsilon g \le -1$ on $\mathbb{T}^1 \times [\rho, \pi-\rho]$, giving a uniform first-moment and hence second-moment bound directly via the Markov property), this yields

```math
\mathbb{E}_{(0,\pi/2)}[\tau_H] = \frac{\cos^2 \rho}{2\varepsilon}\Bigl(1 + O\bigl(\varepsilon \log^2(1/\varepsilon)\bigr)\Bigr), \qquad b = 1.
```

This rigorously confirms the $b = 1$ scaling predicted heuristically by the two-axis Bessel limit of Martin Larsson ([@martin-o-larsson](https://github.com/martin-o-larsson)) [[L26]](../../references/L26.md).

### Part (b) — Sharp relaxation time

Laplace asymptotics give

```math
Z_\varepsilon = \frac{\sqrt{2}\ \Gamma(1/4)^3}{\sqrt{\pi}}\varepsilon^{1/4}(1 + o(1)).
```

An odd vertical-bridge test function gives the upper bound below. The lower bound follows from a Muckenhoupt–Hardy decomposition of the basins around $y=0$ and $y=\pi$, bridged across $\lvert x\rvert \le \varepsilon^{1/2}$.

```math
c_- \varepsilon^{5/4} \le \lambda_1(-\mathcal{L}_\varepsilon)
\le \left(\frac{16\sqrt{2}}{\Gamma(1/4)^3} + o(1)\right)\varepsilon^{5/4}.
```

The repair by [@invi-bhagyesh](https://github.com/invi-bhagyesh) puts a factor of 2 on the intra-basin terms in the final variance decomposition because the rectangle anchors are not conditional basin means. Hence $t_{\mathrm{rel}}(\varepsilon) = \Theta(\varepsilon^{-5/4})$ with $a = 5/4$ and no logarithmic factor.

**Subleading term.** The manuscript claims a relative remainder of $O(\varepsilon^{1/2})$ for $Z_\varepsilon$. Numerically, the relative error divided by $\sqrt{\varepsilon}$ settles near $-0.077$. The term of absolute order $\varepsilon^{1/2}$ cancels because the regularized value of $\int_0^{2\pi} \sin^{-2}y\ dy$ is zero. The written proof gives a relative error of $O(\varepsilon^{1/4})$, which already suffices for $a = 5/4$.

### Part (c) — Degenerate noise: convergence and off-separatrix hitting laws

With noise $\sqrt{2\varepsilon L}$, on each open cell of $\mathbb{T}^2 \setminus W_0$, $\log L(X_t)$ has globally bounded drift and diffusion coefficients, so $\tau_{W_0} = +\infty$ a.s. Under the random clock $s(t) = \int_0^t L(X_u)\ du$, the process decouples into two independent 1D Feller-exit diffusions for $0 < \varepsilon < 2$, proving almost-sure convergence $X_t \to X_\infty \in W_0$.

From the named starting point $X_0 = (\pi/4, \pi/2)$, $X_\infty$ concentrates on $\lbrace x = 0\rbrace$ with

```math
\frac{X_\infty^{(2)} - \pi/2}{\sqrt{\varepsilon}} \xrightarrow{d} \mathcal{N}(0, 3/4).
```

Uniformly on compact subsets strictly inside each open regime:

- $\cos^2 x_0 > \lvert\cos y_0\rvert$ selects the vertical stratum ($\lambda = 1/2$) at $\cos y_\ast = \cos y_0 / \cos^2 x_0$.
- $\lvert\cos y_0\rvert > \cos^2 x_0$ selects the horizontal stratum ($\lambda = 1/4$) at $\cos^2 x_\ast = \cos^2 x_0 / \lvert\cos y_0\rvert$.

**Variance repair by [@invi-bhagyesh](https://github.com/invi-bhagyesh).** In Proposition 4.1(a) of the manuscript, the arrival-time jitter contribution to the vertical-regime landing variance is missing a factor of $e^{4 s_X} = 1/\cos^2 x_0$. The corrected timing term is

```math
\frac{8 v_\ast^2}{u_0^2}\int_0^{s_X} e^{-4r}(1 - u_0^2 e^{4r})\ dr.
```

At $(u_0, v_0, \varepsilon) = (0.5, 0.2, 10^{-5})$, the corrected formula gives 5.37 versus the manuscript's 3.82. Independent simulations gave 5.34–5.38. At the named start $(\pi/4, \pi/2)$, $v_\ast = 0$, so the $\mathcal{N}(0, 3/4)$ result is unaffected.

## What was checked

This entry covers the version pinned above. The barrier, variance decomposition and timing correction are described with the results they affect. The simulation in part (c) checks the variance at one starting point; it does not establish a uniform law.

## What remains open

To complete part (c) uniformly over arbitrary compact subsets of $\mathbb{T}^2 \setminus W_0$:

- **Transition layer around the separatrix:** Away from the cell center, consider starts with $\cos^2 x_0 - |\cos y_0| = c\sqrt{\varepsilon}$. The difference between the deterministic arrival times is then on the scale of the random fluctuations. We expect the probability of vertical selection to follow a Gaussian crossover as $c$ varies. Proving this law uniformly remains open.
- **The unstable equilibrium and its neighborhood:** At $(\pi/2, \pi/2)$, which lies in $\mathbb{T}^2 \setminus W_0$ and on the algebraic separatrix, both deterministic hitting clocks are infinite. The linearized instability rates favor horizontal selection:

```math
\sigma_X \sim \tfrac14 \log(1/\varepsilon), \qquad \sigma_Y \sim \tfrac18 \log(1/\varepsilon).
```

## Why it matters for AI safety

This is the first proved quantitative contrast between two candidate noise models on a singular optimal set with strata of different flatness ($\lambda = 1/2$ vs. $\lambda = 1/4$). Under constant isotropic noise, transversal volume drives the long-run distribution onto the flatter horizontal stratum ($\lambda = 1/4$) on polynomial timescale $\varepsilon^{-1}$ (relaxing on $\varepsilon^{-5/4}$). Under noise that vanishes at zero loss ($\sigma \propto \sqrt{L}$), the process freezes where it first arrives, so the initial condition — specifically which side of the separatrix $\cos^2 x_0 = |\cos y_0|$ it starts on — largely decides between the less flat and flatter strata. Anyone invoking training noise as a mechanism for simplicity bias needs to account for how strongly the selection depends on the noise structure.

## What to try next

- Close the remaining part (c) uniformity gap by establishing the joint arrival-time Gaussian crossover along $\cos^2 x_0 - |\cos y_0| = O(\sqrt{\varepsilon})$ and the logarithmic exit-time comparison near $(\pi/2, \pi/2)$.
- Compare this exact two-stratum test case with the general stratum-wise Dirichlet forms of [@martin-o-larsson](https://github.com/martin-o-larsson) [[L26]](../../references/L26.md) and with label-noise SGD on matrix factorization in [MAIS-O76](../MAIS-O76.md), where the noise covariance tracks the Hessian rather than the scalar loss.

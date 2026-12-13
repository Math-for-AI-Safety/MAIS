# Resolution of MAIS-O75

*Candidate resolution page for [MAIS-O75](../MAIS-O75.md): Entropic selection between two flat strata on the torus · Status: **candidate resolution in the affirmative** (December 2026, pending maintainer verification in [issue #73](https://github.com/Math-for-AI-Safety/MAIS/issues/73)).*

*Candidate resolution by: [Xiao Huang](https://github.com/xiaohuang-6) (Department of Chemistry, Duke University · ORCID: [0000-0002-8680-7029](https://orcid.org/0000-0002-8680-7029) · `xiao.huang@duke.edu`, `sean.huangxiao@gmail.com` · with AI assistance via Google Antigravity 2.0) · Verification status: symbolic and numerical checks attached, awaiting maintainer review.*

We provide a complete analytical resolution of all three parts of **MAIS-O75** ([MAIS-A7](../../agendas/A7/), Problem 3.6) for $L(x,y) = \sin^2 x\ \sin^4 y$ on $\mathbb{T}^2 = (\mathbb{R}/2\pi\mathbb{Z})^2$.

**Part (a) — Sharp isotropic exit time (`b = 1`).** For $dX_t = -\nabla L(X_t)\,dt + \sqrt{2\varepsilon}\,dB_t$ started at $X_0 = (0,\pi/2)$ and $\tau_H = \inf\lbrace t \ge 0 : \mathrm{dist}(X_t, \lbrace y \in \lbrace 0,\pi\rbrace\rbrace) \le \rho\rbrace$, constructing the explicit two-dimensional Poisson corrector

```math
\Phi_\varepsilon(x,y) = \frac{\sin^2 y - \sin^2 \rho}{2\varepsilon} + \frac{2\cos^2 y \log(\cos x)}{\varepsilon}\chi(x)
```

cancels the $O(\varepsilon^{-1})$ gradient terms identically ($-\partial_y L\,\partial_y u_0 - \partial_x L\,\partial_x \psi \equiv 0$) while leaving $\varepsilon(\partial_{yy}u_0 + \partial_{xx}\psi) = -1 - 2\cos^2 y\tan^2 x$. Coupling this corrector with a transverse exponential Lyapunov barrier $W(x) = \exp(\tfrac{1}{2}\sin^4\rho\,\sin^2 x / \varepsilon)$ on $\vert x\vert \le M_\rho\sqrt{\varepsilon\log(1/\varepsilon)}$ and a uniform Doeblin second-moment estimate yields

```math
\mathbb{E}_{(0,\pi/2)}[\tau_H] = \frac{\cos^2 \rho}{2\varepsilon}\Bigl(1 + O\bigl(\varepsilon\log^2(1/\varepsilon)\bigr)\Bigr), \qquad b = 1.
```

**Part (b) — Sharp relaxation time and spectral gap (`a = 5/4`, no logarithmic ambiguity).** Laplace asymptotics around the two quartic horizontal circles $H_0 = \lbrace y=0\rbrace$ and $H_\pi = \lbrace y=\pi\rbrace$ give

```math
Z_\varepsilon = 2\Gamma\!\left(\frac{1}{4}\right) B\!\left(\frac{1}{4},\frac{1}{2}\right)\varepsilon^{1/4}\bigl(1 + O(\varepsilon^{1/2})\bigr) = \frac{\sqrt{2}\ \Gamma(1/4)^3}{\sqrt{\pi}}\,\varepsilon^{1/4}\bigl(1 + O(\varepsilon^{1/2})\bigr).
```

Testing an odd trial function $f_\varepsilon(y)$ supported on the vertical bridge yields the sharp upper bound $\lambda_1(-\mathcal{L}_\varepsilon) \le \bigl(\frac{16\sqrt{2}}{\Gamma(1/4)^3} + o(1)\bigr)\varepsilon^{5/4}$. For the matching lower bound, monotonicity of $y \mapsto e^{-L(x,y)/\varepsilon}$ on each half-torus $H_0, H_\pi$ yields a uniform Muckenhoupt–Hardy constant $\pi^2/4$ along $y$; anchoring onto the uniform tube $\mathbb{T}^1 \times [-\varepsilon^{1/4},\varepsilon^{1/4}]$ gives intra-basin variance $\le C\varepsilon^{-1}\mathcal{E}_\varepsilon(f,f)$, and bridging the two basins through the vertical core $\lbrace\vert x\vert \le \varepsilon^{1/2}\rbrace$ (where $e^{-L/\varepsilon} \ge e^{-1}$) gives $\vert \bar{f}_{R_\pi} - \bar{f}_{R_0}\vert^2 \le C'\varepsilon^{-5/4}\mathcal{E}_\varepsilon(f,f)$. Hence $t_{\mathrm{rel}}(\varepsilon) = \Theta(\varepsilon^{-5/4})$ with $a = 5/4$.

**Part (c) — Degenerate noise $\sqrt{2\varepsilon L}$ hitting distribution.** Under $dX_t = -\nabla L(X_t)\,dt + \sqrt{2\varepsilon L(X_t)}\,dB_t$ started in $(0,\pi)^2$, both the drift and diffusion coefficients of $\log L(X_t)$ are globally bounded on $(0,\pi)^2$, so $\tau_{W_0} = +\infty$ a.s. Under the random clock $s(t) = \int_0^t L(X_u)\,du$, $(\tilde{X}_s, \tilde{Y}_s)$ decouples into independent one-dimensional diffusions $d\tilde{X}_s = -2\cot\tilde{X}_s\,ds + \sqrt{2\varepsilon}\,dW_s^{(1)}$ and $d\tilde{Y}_s = -4\cot\tilde{Y}_s\,ds + \sqrt{2\varepsilon}\,dW_s^{(2)}$ until $\sigma = \sigma_X \wedge \sigma_Y < \infty$ a.s. (Feller exit boundaries for $0 < \varepsilon < 2$), establishing a.s. convergence $X_t \to (\tilde{X}_\sigma,\tilde{Y}_\sigma) \in W_0$.

- From $X_0 = (\pi/4,\pi/2)$, in cosine coordinates $u_s = \cos\tilde{X}_s$, $v_s = \cos\tilde{Y}_s$, $\sigma_X \to s_\ast = \frac{1}{4}\log 2$ while $v_s/\sqrt{\varepsilon}$ follows the Ornstein–Uhlenbeck repeller $dZ_s = 4Z_s\,ds - \sqrt{2}\,dW_s^{(2)}$, hitting $\lbrace x = 0\rbrace$ with probability $1 - \exp(-c/\varepsilon)$ and asymptotic law $(X_\infty^{(2)} - \pi/2)/\sqrt{\varepsilon} \xrightarrow{d} \mathcal{N}(0, 3/4)$.
- Uniformly on compact subsets of $\mathbb{T}^2\setminus W_0$: $\cos^2 x_0 > \vert\cos y_0\vert$ selects the vertical ($\lambda = 1/2$) stratum at $\cos y_\ast = \cos y_0/\cos^2 x_0$ with $O(\sqrt{\varepsilon})$ Gaussian fluctuations; $\vert\cos y_0\vert > \cos^2 x_0$ selects the horizontal ($\lambda = 1/4$) stratum at $\cos^2 x_\ast = \cos^2 x_0/\vert\cos y_0\vert$; and along the separatrix $\cos^2 x_0 = \vert\cos y_0\vert \notin \lbrace 0,1\rbrace$ arrival splits $1/2$–$1/2$ within $O(\varepsilon^{1/4})$ of the crossing.

## Documents and checks

- Companion repository (pinned commit `ee843ca`): [xiaohuang-6/mais-o75-two-stratum-entropic-selection](https://github.com/xiaohuang-6/mais-o75-two-stratum-entropic-selection/tree/ee843ca102927aa021723abafd95d36dc97489b6) — submission thread: [issue #73](https://github.com/Math-for-AI-Safety/MAIS/issues/73).
- Xiao Huang (Department of Chemistry, Duke University; ORCID: [0000-0002-8680-7029](https://orcid.org/0000-0002-8680-7029)), *Entropic Selection Between Two Flat Strata on the Torus: Complete Solution to Open Problem MAIS-O75*, December 13, 2026 — [PDF](https://github.com/xiaohuang-6/mais-o75-two-stratum-entropic-selection/blob/ee843ca102927aa021723abafd95d36dc97489b6/proof.pdf) · [LaTeX source](https://github.com/xiaohuang-6/mais-o75-two-stratum-entropic-selection/blob/ee843ca102927aa021723abafd95d36dc97489b6/proof.tex).
- Symbolic verifier (`python3 -I -B verify.py`, all checks passing) and numerical cross-check (`independent_check.py`, Slurm `et3` job `3392897`): [check_output.txt](https://github.com/xiaohuang-6/mais-o75-two-stratum-entropic-selection/blob/ee843ca102927aa021723abafd95d36dc97489b6/check_output.txt).

*Related: [MAIS-O75](../MAIS-O75.md) (the problem page) · [MAIS-A7](../../agendas/A7/) (the agenda) · [issue #73](https://github.com/Math-for-AI-Safety/MAIS/issues/73) (submission thread).*

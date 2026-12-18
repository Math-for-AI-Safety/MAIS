# Recovery thresholds and exact policy queries

**By:** Mike Musty ([@michaelmusty](https://github.com/michaelmusty)), with GPT-6.3 Astra · December 2026

**Record:** [MAIS-O25](../MAIS-O25.md) · Progress · Open

**Sources:** [Issue #77](https://github.com/Math-for-AI-Safety/MAIS/issues/77) · [Manuscript (PDF)](https://github.com/user-attachments/files/36412587/MAIS-O25.pdf) · [Lean sources](https://github.com/user-attachments/files/36412588/MAIS-O25-Lean-4.33.0.zip)

**Contributions:** [@michaelmusty](https://github.com/michaelmusty) directed the project and credits GPT-6.3 Astra with developing the argument, drafting the note, writing the Lean proofs and running checks. He reports a separate review and kernel replay by Claude Fable 5.2. The formalization builds on the AI Safety Formalization Atlas by Mario Brcic ([@mbrcic](https://github.com/mbrcic)).

**Review:** Bhagyesh Kumar ([@invi-bhagyesh](https://github.com/invi-bhagyesh)) served as maintainer. GPT-6.3 Astra and Claude Fable 5.2 provided automated mathematical assessments for MAIS. Independent Lean replay by MAIS is pending.

## What is established

An auditor can choose an intervention, hide some of the agent’s observations and ask for the exact probability that the agent takes action 1. How many such questions recover its causal graph and probability tables? The submission separates two questions: how much it helps to choose the next experiment after seeing an answer, and whether the same budget works across different classes of models.

The oracle is optimal, with arbitrary behavior at ties. The target is worst-case expected model error at most $\varepsilon$. A wrong graph costs 1; otherwise the error is the largest absolute difference in table entries. The model class must include the full-dimensional box in [A2, Problem 4.3](https://github.com/Math-for-AI-Safety/MAIS/blob/8f6a4a6fbbdb636935e6b60e216233e4cf0101c7/agendas/A2/MAIS-A2.tex#L280-L282).

**Fixed class.** Suppose a common policy family with regret at most $\delta$ on every task implies model error at most $L\delta$ whenever $0\leq\delta<\tau$, for some positive threshold $\tau$. For each fixed admissible class, as the target error tends to zero, the budgets satisfy

```math
N_{\mathrm{ad}}(\varepsilon)=\Theta(\log(1/\varepsilon)),\qquad
N_{\mathrm{nonad}}(\varepsilon)=\Theta(1/\varepsilon).
```

The advantage of adaptivity grows without bound, even against randomized schedules fixed before seeing answers. Along a line through the box, each question changes its deterministic answer at most once under a fixed tie rule. A list of $n$ questions gives at most $n+1$ regions on that line; an adaptive tree of depth $n$ can distinguish up to $2^n$. Section 2 turns that count into an expected-error lower bound. Section 3 gives the corresponding searches by comparing an unknown score with known scores from interventions that fix the state.

**Uniform budget.** For $0<\varepsilon\leq 1/2$, the proposed upper bound is

```math
N_{\mathrm{ad}}(\varepsilon)\leq 16(K+1)^4
\log_2\!\left(\frac{24(K+1)(1+L+1/\tau)}{\varepsilon}\right).
```

The main reading compares a model to all rivals in the ambient margin class. The paper also treats recovery only among members of a subclass when the analyst knows that subclass. Here $K$ is the [maximum table dimension over the ambient class](https://github.com/Math-for-AI-Safety/MAIS/blob/8f6a4a6fbbdb636935e6b60e216233e4cf0101c7/agendas/A2/MAIS-A2.tex#L184), not the dimension of the true graph alone.

**Why the threshold matters.** Sections 5–7 fix five binary variables and $(K,\lambda,L,\rho)=(31,0.30,272,0.01)$. Over eligible classes on this skeleton with the ambient recovery guarantee below $\tau$, the worst adaptive budget for $0<\varepsilon\leq0.10$ and $0<\tau\leq2^{-52}$ has order

```math
\Theta\bigl(\log(1/\varepsilon)+\log(1/\tau)\bigr).
```

One hidden probability differs by 0.40 within each pair of models. The reward does not expose that row directly. The edge-strength condition determines which value it must take, but the deciding contrasts can be extremely close to the cutoff. A degree-five interpolation argument shows that a single question separates at most five of the constructed pairs under a fixed tie rule. Increasing the number of pairs forces a larger budget even at error 0.10.

Thus the listed parameters alone do not give a uniform bound at fixed accuracy if the recovery threshold can shrink freely. The fixed-class rate still holds: the accuracy range where it applies can depend on the class.

## What was checked

The AI-assisted review covered the manuscript and selected Lean declarations. Exact arithmetic checks on 292 grid models (grid sizes 6, 20, 40 and 80, with two models per point) covered table ranges, edge witnesses and competing contrasts. These finite checks do not prove the general theorem. The maintainers have not independently replayed the Lean build.

Minrui Xu’s O2 work, posted by [@nuodeng33](https://github.com/nuodeng33) in [#69](https://github.com/Math-for-AI-Safety/MAIS/issues/69), already gives a logarithmic fixed-class rate for sampled responses at zero regret and corruption. [Section 4, equations (6)–(8)](https://github.com/nuodeng33/open-math-lean-studies/blob/904941d560516a50704989c76b550b46574663ee/NeuralNetworkResearch/MAIS-O2/MINIMAX-BEHAVIORAL-TOMOGRAPHY.md#L73-L120) makes the local recovery cutoff explicit. Exact probabilities can simulate samples. The distinctive results here include the nonadaptive comparison and the five-variable lower bound showing that threshold dependence can be necessary.

## What remains open

The original wording leaves open what control over the recovery threshold a uniform bound may assume. [O26](../MAIS-O26.md) asks for sharper dependence on $K$; the argument here does not settle it.

## Why it matters for AI safety

An auditor can benefit substantially from adapting tests to earlier answers. Yet even a rough estimate can require precise behavioral comparisons. The result concerns exact optimal responses and counts queries, not computation. The ambient dimension can grow exponentially with the number of variables, so this bound does not establish practical scalability.

## What to try next

Seek conditions that bound the recovery threshold in terms of the actual graph’s size and depth. Start with the five-variable family and identify which extra margin would exclude arbitrarily small deciding contrasts.

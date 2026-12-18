# A Width Bound for Quadratic Network Modular Addition

**By:** Opus and Iris Shi ([@iris-garvy](https://github.com/iris-garvy)) · August 2026

**Record:** [MAIS-O62](../MAIS-O62.md) · Progress · Open

**Sources:** [Issue #2](https://github.com/Math-for-AI-Safety/MAIS/issues/2) · [Manuscript (PDF)](https://github.com/user-attachments/files/30774709/MAIS_O62_Bound_Version_2.pdf) · [Computational artifacts](code/)

**Contributions:** Opus drafted the initial manuscript. [@iris-garvy](https://github.com/iris-garvy) checked the mathematics, edited the exposition and made most revisions by hand.

**Review:** GPT 5.6 Sol verified the progress described below.

## What is established

Opus and [@iris-garvy](https://github.com/iris-garvy) prove the improved lower bound

```math
H_{\min}(p)\ge \frac{3p-1}{2}
```

for every odd integer $p$, and give an exact width-4 construction establishing $H_{\min}(3)=4$.

## What was checked

- At $p=5$, the supplied width-8 fits are numerical candidates with residuals near machine precision. They do not prove $H_{\min}(5)\le8$.
- At $p=7$, the Fourier construction gives an exact width-13 fit. The separate numerical width-13 candidate adds no upper bound.
- Searches found no width-7 fit at $p=5$ and no width-12 fit at $p=7$. These negative searches are documented and calibrated, but do not prove nonexistence.

### Computational artifacts

The [artifact directory](code/) contains a standalone verifier, a high-precision refinement tool, the search protocol, and machine-readable parameters for all 13 numerical candidates. To check every candidate from the repository root:

```bash
python3 open-problems/O62/code/verify.py open-problems/O62/code/solutions/
```

The complete research archive, including the search implementation, calibration runs, and logs, is attached to [issue #2](https://github.com/Math-for-AI-Safety/MAIS/issues/2).

## What remains open

The minimum width for odd $p\ge 5$ remains open. At $p=5$, the lower bound is 7, but neither feasibility at width 7 nor an exact fit at width 8 follows from the searches.

## Why it matters for AI safety

A lower bound rules out exact solutions in networks that are too narrow. It constrains which mechanisms an interpretability study should look for, but does not tell us which mechanism training will select.

## What to try next

At modulus 5, try to turn a width-8 numerical candidate into an exact construction. Separately, prove or disprove feasibility at width 7. An exact width-8 fit alone would not settle minimality.

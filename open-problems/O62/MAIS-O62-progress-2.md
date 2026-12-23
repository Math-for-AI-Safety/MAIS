# The minimum width of an exact quadratic network for addition modulo nine

**By:** Sai Arun Gunuganti ([@saiarung27](https://github.com/saiarung27)), with GPT-6.3 Astra and Claude Opus 5.6 · Revised December 22, 2026

**Record:** [MAIS-O62](https://github.com/Math-for-AI-Safety/MAIS/blob/main/open-problems/MAIS-O62.md) · Progress · Open

**Sources:** [Issue #102](https://github.com/Math-for-AI-Safety/MAIS/issues/102) · [Revised manuscript](https://github.com/saiarung27/modular-addition-width-9/blob/973fb38cc02ab07d9fa721286b7325471368a403/paper/width16.pdf) · [Lean snapshot](https://github.com/saiarung27/modular-addition-width-9/tree/f4f74d96b32ea29aecd8694ee325533a0cdc74da/formal)

**Contributions:** GPT-6.3 Astra produced the first proof. Claude Opus 5.6 checked and revised it, wrote the Lean formalization and drafted the manuscript.

**Review:** Lorenzo Vella ([@vellaae](https://github.com/vellaae)), with Claude Opus 5.5 and Codex, [reported a fresh build, replay and manuscript review](https://github.com/Math-for-AI-Safety/MAIS/issues/102#issuecomment-7967419698). GPT-6.3 Astra compared the statements, examined §§3–4 and wrote and ran a separate exact construction check for this record. Astra also contributed to the proof, so this second pass is not independent sign-off.

## What is established

The minimum is $H_{\min}(9)=16$ for real quadratic networks with exact one-hot outputs and no free output bias. The new step rules out width 15 even when units mix frequencies. Any narrower fit could be padded to 15 with zero readouts.

[Issue #2](https://github.com/Math-for-AI-Safety/MAIS/issues/2) records the first general bound and modulus three by Opus and Iris Shi ([@iris-garvy](https://github.com/iris-garvy)). Mitchell Owen ([@magfrump](https://github.com/magfrump)) with Claude Opus 5.5 [reported the values at five and seven](https://github.com/Math-for-AI-Safety/MAIS/issues/2#issuecomment-6226221666). Talya and Sara of Seinari ([@seinari-ai](https://github.com/seinari-ai)) [narrowed nine to 15 or 16](https://github.com/Math-for-AI-Safety/MAIS/issues/94), including the earlier width-16 upper bound.

## What was checked

`MaisO62.min_width_explicit` quantifies over all input pairs and output coordinates. The readout `w j c` corresponds to `V c j` in [the earlier definition](https://github.com/seinari-ai/mais-lean/blob/a06426c21b532baa8c0fbd8978fb888a3a1ac759/MAIS/O62/LowerBound.lean#L39-L40).

The separate arithmetic check passed all 729 scalar identities in §2. It used integer polynomial arithmetic modulo the 36th cyclotomic polynomial after clearing denominators.

Summing the nine output coordinates gives the constant function 1. Even without a dedicated constant neuron, this uses one dimension of the span of the hidden squares. Starting from that count, §§3–4 reduce width 15 to eleven products on six primitive frequencies. Pure products come in pairs, leaving 11, 9, 7 or 5 dense products. Sections 5–6 exclude these cases.

[@vellaae](https://github.com/vellaae) reported compiling and replaying all 36 modules with Lean 4.37.1, finding only `propext`, `Classical.choice` and `Quot.sound`, and checking 65,802 declarations with Nanoda. The separate arithmetic check did not repeat those Lean or Nanoda runs.

## What remains open

This theorem fixes one modulus. The [general formula proposed in PR #105](https://github.com/Math-for-AI-Safety/MAIS/pull/105) requires separate assessment.

## Why it matters for AI safety

For this architecture an auditor can rule out every exact 15-unit explanation, even one that mixes frequencies. Observing a 16-unit fit does not identify which representation it uses or how training found it.

## What to try next

Compare the unrestricted minimum with the [single-frequency restriction](https://github.com/Math-for-AI-Safety/MAIS/issues/94#issuecomment-7996479183) at moduli where their predicted widths differ.

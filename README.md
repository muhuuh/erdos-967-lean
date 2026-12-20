# Erdős Problem 967 · The finite Erdős–Ingham problem

**Arani** ([GitHub @muhuuh](https://github.com/muhuuh) · [X @aranimontes](https://x.com/aranimontes/status/2132113244156244167)), with OpenAI Codex

[Original proofs published 13 December 2026](https://github.com/muhuuh/open_math_solved/tree/10abac3e436278a6a0251650012f78f078eff4ff/results/erdos-967-finite) · [DOI 10.5281/zenodo.25443950](https://doi.org/10.5281/zenodo.25443950) · [Publication history and citation](HISTORY.md)

**Can three spinning arrows cancel a fixed one?** Their lengths, $1/2$, $1/3$ and $1/5$, add up to more than the fixed arrow’s length of one. But all three angles follow a single clock. They can come remarkably close to closing the loop, yet they always leave a gap.

[Illustrated explanation](ONE_PAGER.md) · [Full mathematical proof](PROOF.md) · [Verify in Lean 4](VERIFY.md)

[![Three arrows of lengths one half, one third and one fifth rotate at different speeds. The endpoint nearly returns to the start twice, leaving gaps of about 0.0241 and 0.0026.](media/erdos-967-preview.gif)](media/erdos-967-animation.mp4)

[Watch the original animation (19 seconds)](media/erdos-967-animation.mp4) · [See the near misses in still images](ONE_PAGER.md#a-near-miss)

## What we proved

For **every finite set** $A$ of integers greater than one and every real $t$,

$$
1+\sum_{n\in A} n^{-1-it}\ne 0.
$$

This proves [Conjecture 3.1 in Fredy Yip’s paper](https://arxiv.org/pdf/2512.16528#page=3). We give a [second, shorter proof](PROOF.md#4-a-separate-proof-for-2-3-and-5) for $A=\{2,3,5\}$, the case [Erdős and Ingham singled out in 1964](https://users.renyi.hu/~p_erdos/1964-05.pdf#page=15) and Yip recorded as Question 3.2. For infinite sets, [Yip found a counterexample](https://arxiv.org/abs/2512.16528).

## The idea in brief

At $t=0$ all terms are positive. At any other time, a zero and its complex conjugate would give two polynomial equations. For a nonempty set, [Schanuel’s theorem](PROOF.md#1-leave-one-prime-out) lets us set aside one prime and keep the other prime variables algebraically independent. We eliminate that prime’s variable and show that the remaining equation is nontrivial by reducing modulo the same prime. This contradicts independence. [See the calculation for 2, 3, 4 and 12](PROOF.md#worked-example-with-repeated-prime-factors).

Lean 4.34.1 checked both proofs using [OpenAI’s proof of Schanuel’s theorem](VERIFY.md#source-of-the-external-theorem).

[Formal statements](lean/Statement.lean#L14-L20) · [Proof steps in Lean](PROOF.md#map-of-the-lean-proofs) · [Recorded checks](replay/checked.txt#L57-L63) · [Prior work and credits](PROOF.md#prior-work-verification-and-credits)

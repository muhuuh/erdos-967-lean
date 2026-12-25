# Erdős Problem 967 · Finite Erdős–Ingham sums never vanish

[![Lean check](https://github.com/muhuuh/erdos-967-lean/actions/workflows/lean.yml/badge.svg)](https://github.com/muhuuh/erdos-967-lean/actions/workflows/lean.yml)

Can three spinning arrows cancel a fixed one? In 1964, [Erdős and Ingham](https://users.renyi.hu/~p_erdos/1964-05.pdf#page=15) singled out the case of **2, 3 and 5**. Set the three lengths to 1/2, 1/3 and 1/5 and let one clock drive them. The gap can be arbitrarily small. **It is never zero.**

We prove that exact cancellation is impossible for **every finite set of distinct integers greater than one**. We also give a shorter proof just for 2, 3 and 5. Lean 4.34.1 checked both results.

**This is the first published complete proof that we know of, public since 13 December 2026.** It uses OpenAI’s proof of Schanuel’s theorem, published one day earlier. In November, [@LordMike](https://github.com/lefttosolve2/open-math-agents/blob/82be869213efd21622247284d2b095bfd27eec1b/reductions/Erdos967.erdos_967.variants.finite.R1.lean) had proved in Lean that the finite case follows from Schanuel’s conjecture.

[Original proofs · 13 December 2026](https://github.com/muhuuh/open_math_solved/tree/10abac3e436278a6a0251650012f78f078eff4ff/results/erdos-967-finite) · [Illustrated guide](ONE_PAGER.md) · [Full mathematical proof](#proof-at-a-glance) · [Verify in Lean](VERIFY.md) · [Zenodo DOI](https://doi.org/10.5281/zenodo.25443950)

[![The three moving arrows nearly close the loop twice. A magnified view shows the gap at the endpoint.](media/erdos-967-preview.gif)](media/erdos-967-animation.mp4)

[Watch the 19-second animation](media/erdos-967-animation.mp4) · [See the still images and measurements](ONE_PAGER.md#a-near-miss)

| Where to start | On this page |
|---|---|
| Visual explanation | [How the clock works](#can-three-spinning-arrows-cancel-a-fixed-one) · [Why the arrows always miss](#why-the-arrows-always-miss) |
| Mathematical proof | [Theorem](#the-finite-theorem) · [Proof at a glance](#proof-at-a-glance) · [Full proof](#1-leave-one-prime-out) · [Worked example](#worked-example-with-repeated-prime-factors) · [Short proof for 2, 3 and 5](#4-a-separate-proof-for-2-3-and-5) |
| Lean verification | [Exact statements](#statement) · [Verification record](#verification-and-original-publication) · [Proof steps mapped to Lean](#map-of-the-lean-proofs) |
| History and credit | [What this proof adds](#what-this-proof-adds) · [How the proof took shape](#how-the-proof-took-shape) · [Credits](#prior-work-verification-and-credits) · [Citation](#publication-record) |

## Can three spinning arrows cancel a fixed one?

Draw an arrow one unit long pointing right. Starting at its tip, add three arrows of lengths $1/2$, $1/3$ and $1/5$, tip to tail. Their lengths add up to $31/30$, a little more than one. If you could steer them separately, you could bring the endpoint back to the start.

There’s only **one clock**. At time zero all four arrows point right. The unit arrow stays fixed. Each arrow of length $1/n$ turns clockwise at $\log n$ radians per second. Once you pick a time, you’ve fixed all three directions.

At 13.87 seconds the gap is about **0.0241**. Near 1,083.46441 seconds it shrinks to **0.0026**. [The same clock can bring the arrows closer still](ONE_PAGER.md#what-this-settles). Even if we checked a billion frames, an exact meeting could still hide between two of them.

A complex number records an arrow’s horizontal and vertical displacement. The moving arrow for $n$ is $n^{-1-it}$. Add all the arrows, including the fixed one, and you get the position of the endpoint. The loop closes exactly when this sum is zero.

### The finite theorem

For every finite set $A$ of integers greater than one and every real $t$,

$$
1+\sum_{n\in A} n^{-1-it}\ne 0.
$$

This rules out a zero on the line $\mathrm{Re}(s)=1$ for each of these finite sums.

## Why the arrows always miss

Imagine holding back one of the three moving arrows. For the loop to close, the gap left by the other arrows must have **exactly the length of the missing arrow**.

At time zero all the arrows point right. At any other time, Schanuel’s theorem lets us choose two moving arrows whose complex values are algebraically independent. This means no nonzero polynomial with rational coefficients can vanish at that pair.

Now draw the fixed arrow and those two arrows. Squaring the required distance back to the start and using the known lengths gives [a cubic polynomial](#4-a-separate-proof-for-2-3-and-5) that would vanish at the chosen pair. That contradicts independence.

### What changes when numbers share factors?

Take **2, 3, 4 and 12**. The arrow for 4 turns twice as fast as the arrow for 2. And since $12=2^2\cdot 3$, the angle for 12 is twice the angle for 2 plus the angle for 3. The four moving arrows depend on just two prime variables.

For the general proof we work with the primes that occur in the numbers. A closed loop and its mirror image would give two equations. We combine them to remove one prime variable. The danger is that we might simply get $0=0$.

The decisive step is to divide the coefficients of the resulting polynomial by **the same prime** and look at the remainders. In our example, when we remove the variable for 2, we get $(1+Y)^4$ modulo 2. Here $Y$ stands for the variable for 3. The coefficient of $Y^4$ is one, so the polynomial cannot be identically zero. [The worked example](#worked-example-with-repeated-prime-factors) shows why either choice of prime works.

### Why the word “finite” matters

[Problem 967](https://www.erdosproblems.com/967) allows infinitely many arrows, provided their lengths have a finite sum. [Fredy Yip](https://arxiv.org/abs/2512.16528) showed that an infinite sequence can close the loop. Our theorem shows that **any such example needs infinitely many terms**. It settles the finite conjecture and the three-number question recorded as [Conjecture 3.1 and Question 3.2](https://arxiv.org/pdf/2512.16528#page=3) in Yip’s paper.

[Explore three more sets of arrows](ONE_PAGER.md#three-more-near-misses) · [Continue to the proof](#proof-at-a-glance) · [Reproduce the Lean checks](VERIFY.md#choose-a-check)

## Verification and original publication

[Standalone proof](PROOF.md) · [Verification guide](VERIFY.md#choose-a-check) · [Publication history and citation](HISTORY.md)

This edition preserves the original Lean files. On 13 December 2026 the [two deductions](https://github.com/muhuuh/open_math_solved/commit/64eda799abd7c69d6a92c2be9cf0a32ae6971bcd) were public at **06:01 UTC**. The [end-to-end Lean 4.34.1 checks](https://github.com/muhuuh/open_math_solved/commit/01ade1e89bf832d0fd387ff21330e4405283157b) followed at **09:43 UTC**.

[Original problem][problem] · [Map of the Lean proofs](#map-of-the-lean-proofs) · [Axiom reports](replay/checked.txt#L57-L63) · [Check the deductions](VERIFY.md#reproduce-just-the-two-deductions-on-lean-4331) · [Replay both complete proofs](VERIFY.md#reproduce-the-end-to-end-checks)

| Case | Formal target | End-to-end proof on Lean 4.34.1 | Deduction alone on Lean 4.33.1 |
|---|---|---|---|
| All finite sets | [`finite`](lean/Statement.lean#L16-L17) | [`ErdosIngham967.finite`](replay/FiniteReplay.lean#L10-L16) | [671 lines, 32,879 bytes](lean/Proof.lean) · 42 s |
| The set $\lbrace 2,3,5\rbrace$ | [`two_three_five`](lean/Statement.lean#L19-L20) | [`ErdosIngham967.two_three_five`](replay/ThreeReplay.lean#L10-L16) | [459 lines, 23,751 bytes](lean/ThreePrimes967.lean) · 36 s |

- **Publication and credit.** The [original record](https://github.com/muhuuh/open_math_solved/blob/01ade1e89bf832d0fd387ff21330e4405283157b/results/erdos-967-finite/replay/checked.txt#L57-L63) dates the verification of these two proofs. The [history](HISTORY.md) distinguishes our contribution from earlier work and the separate infinite case.
- **Proof of the input.** Lean’s kernel checked 103,684 declarations in 23 groups from [Andrew Sutherland’s MIT export](https://math.mit.edu/~drew/schanuel/) of OpenAI’s solution. The two final theorems use that checked proof. Neither has a Schanuel hypothesis.
- **Axioms and files.** The [check record](replay/checked.txt) lists the SHA-256 hashes and reports only `propext`, `Classical.choice` and `Quot.sound`. The times in the table cover just the two deductions, excluding the external proof.
- **Scope of verification.** Lean checked both applications against [the formal targets](lean/Statement.lean#L12-L22). The exposition, worked example and historical discussion below are separate from those checks.


All eight Lean files are byte-for-byte identical to the originals. [Compare the editions and cite the proofs](#publication-record)

## Statement

The two targets in [Formal Conjectures][fc] use $1/n^{1+it}$ for $n^{-1-it}$. Here are their local definitions from [`Statement.lean`](lean/Statement.lean#L14-L20).

```lean
noncomputable def summand (t : ℝ) (n : ℕ) : ℂ := 1 / (n : ℂ) ^ (1 + t * Complex.I : ℂ)

def finite : Prop :=
  ∀ A : Finset ℕ, (∀ n ∈ A, 1 < n) → ∀ t : ℝ, 1 + (∑ n ∈ A, summand t n) ≠ 0

def two_three_five : Prop :=
  ∀ t : ℝ, 1 + (∑ n ∈ ({2, 3, 5} : Finset ℕ), summand t n) ≠ 0
```

The [original problem][problem] also allowed infinite increasing sequences with summable reciprocals. [Fredy Yip][yip] gave an infinite counterexample. Even for a finite set the triangle inequality can be inconclusive. The reciprocals of $2,3,5$ add up to $31/30$, enough to cancel the initial $1$ if the three arguments could be chosen freely.

## What this proof adds

This is the first complete proof that we know of. That the finite case follows from Schanuel’s conjecture was sketched in [July 2026][forum], and @LordMike [proved it in Lean][fr1] in November. The delicate point is that two equations need not give two independent constraints. @LordMike settled it with Gauss’s lemma. We give a different, explicit certificate that the elimination succeeds, even when many members of $A$ share prime factors. For three primes we exhibit a single cubic polynomial that suffices.

## Proof at a glance

1. Write every summand as a monomial in $k$ prime variables. Schanuel’s theorem lets us retain $k-1$ algebraically independent variables. Call the omitted prime $p$.
2. A zero and its complex conjugate give two polynomial equations. Eliminate the variable for $p$ by taking a resultant.
3. Modulo $p$, the second polynomial becomes a nonzero constant in the eliminated variable. The leading coefficient of the first stays nonzero. The resultant therefore gives a nonzero polynomial relation on the independent variables, a contradiction.

## 1. Leave one prime out

The empty set is immediate, and at $t=0$ every summand is positive. Assume $A$ is nonempty and $t\ne0$. Let $B=A\cup\lbrace 1\rbrace$, let $M$ be the least common multiple of $B$, and let $P$ be the set of its $k$ distinct prime divisors. For $q\in P$ write

$$
L_q=\log q,\qquad c=-1-it,\qquad x_q=\exp(cL_q).
$$

Unique factorization shows that the $L_q$ are linearly independent over $\mathbb Q$. In a rational linear relation among the $2k$ numbers $L_q,cL_q$, taking imaginary parts forces every coefficient of a $cL_q$ to vanish because $t\ne 0$. Taking real parts then gives the same conclusion for the remaining coefficients.

Apply [Schanuel's theorem][sc] to these $2k$ inputs. Together with their exponentials they generate a field of transcendence degree at least $2k$ over $\mathbb Q$. Since $\exp L_q=q$, this field lies in

$$
\mathbb Q\big(c,(L_q)_{q\in P},(x_q)_{q\in P}\big).
$$

Adjoining $c$ and the $k$ logarithms increases transcendence degree by at most $k+1$. Thus the $x_q$ have transcendence degree at least $k-1$. We can choose $p\in P$ such that the $x_q$ with $q\ne p$ are algebraically independent. The [Lean proof](lean/Proof.lean#L223-L257) takes a maximal independent subset and bounds its cardinality from below.

## 2. A zero gives two polynomial equations

Write $v(n)=(v_q(n):q\in P)$ for the prime exponents of $n$, put $D=v(M)$, and use $X^u=\prod_{q\in P} X_q^{u_q}$. Define

$$
F=\sum_{n\in B}X^{v(n)},\qquad
G=\sum_{n\in B}(M/n)^2X^{D-v(n)}.
$$

All exponents and coefficients are nonnegative integers. Since $\overline{x_q}=q^{-2}x_q^{-1}$,

$$
F(x)=\sum_{n\in B}n^{-1-it},\qquad
G(x)=M^2 x^D\overline{F(x)}.
$$

A zero of the sum would therefore be a common zero of $F$ and $G$. The next step ensures that the second equation imposes a genuine additional constraint.

## 3. A resultant that survives reduction modulo $p$

Use $X_p$ as the polynomial variable and $R=\mathbb Z[X_q:q\in P,\ q\ne p]$ as coefficient ring. Set $d=v_p(M)>0$. Both polynomials have degree $d$ in $X_p$. For $F$ this follows from the definition of the least common multiple. For $G$ use the term from $n=1$.

Let $H\in R$ be the resultant with degree bounds $(d,d)$. If $F(x)=G(x)=0$, the [Bézout identity for the resultant](lean/Proof.lean#L279-L285) gives $H((x_q)_{q\ne p})=0$.

Reduce coefficients modulo $p$. In $G$ precisely the terms with $v_p(n)=d$ survive, and these all have exponent zero in $X_p$. The reduction of $G$ is therefore a constant $b$ with respect to $X_p$. Its terms have distinct monomials in the remaining variables and nonzero coefficients, so $b\ne0$. The coefficient $a$ of $X_p^d$ in the reduction of $F$ is nonzero for the same reason.

Keep the original degree bounds when reducing the Sylvester determinant. Its triangular blocks give

$$
H\bmod p=a^d b^d\ne0.
$$

This is where using the [fixed-degree resultant](lean/Proof.lean#L271-L297) matters. The degree of $G$ has just dropped to zero. Consequently $H$ is a nonzero polynomial over $\mathbb Z$. Algebraic independence of the remaining $x_q$ rules out its vanishing there. This contradiction proves the assertion. When $k=1$ the resultant is simply a nonzero integer.

The [arithmetic specialization](lean/Proof.lean#L562-L615) verifies which coefficients survive and why they cannot cancel. The [deduction for all finite sets](lean/Proof.lean#L617-L668) includes the empty set and $t=0$.

### Worked example with repeated prime factors

Take $A=\lbrace 2,3,4,12\rbrace$. Here $M=12$, and with $X=X_2$ and $Y=X_3$ we obtain

$$
\begin{aligned}
F &= 1+X+Y+X^2+X^2Y,\\
G &= 144X^2Y+36XY+16X^2+9Y+1.
\end{aligned}
$$

Suppose we can omit $2$, so the value of $Y$ is transcendental. The two terms of $F$ divisible by $X^2$ come from $4$ and $12$. Their combined leading coefficient is $1+Y$. Modulo $2$ the same two indices give the only surviving terms of $G$, namely $Y+1$. The resultant in $X$ therefore reduces to $(1+Y)^4$. Its $Y^4$ coefficient alone proves that the integer resultant is nonzero.

We did not get to choose which prime the independence argument would let us omit. If we must instead omit $3$, both degrees in $Y$ are one. Modulo $3$ the leading coefficient of $F$ in $Y$ and the reduction of $G$ are both $1+X^2$. The resultant reduces to $(1+X^2)^2$. Either choice gives the contradiction.

## 4. A separate proof for 2, 3 and 5

At $t=0$ the sum is $61/30$, so assume $t\ne 0$. Only the six-input instance of [Schanuel's theorem][sc] is needed here. Choose a pair of algebraically independent summands $x=q^{-1-it}$ and $y=r^{-1-it}$ by Section 1. Call the remaining summand $z=p^{-1-it}$.

If $1+x+y+z=0$, then $p^2(1+x+y)(1+\bar x+\bar y)=1$. Multiply by $q^2r^2xy$ and use $q^2x\bar x=r^2y\bar y=1$. The pair $(x,y)$ annihilates

$$
p^2(1+X+Y)(q^2r^2XY+r^2Y+q^2X)-q^2r^2XY.
$$

This rational polynomial has total degree at most three. Its value at $(1,0)$ is $2p^2q^2\ne0$, contradicting independence. See the [polynomial argument](lean/ThreePrimes967.lean#L32-L56) and [choice of pair](lean/ThreePrimes967.lean#L433-L456).

The calculation only uses independence against polynomials of total degree at most three. For this step the pair need not be algebraically independent in every degree.

## Scope and consequences

Taking $A=\lbrace 2,\ldots,N\rbrace$ gives nonvanishing of every partial sum $\sum_{n=1}^N n^{-1-it}$. More generally, we may delete any terms except the first. The proof gives no uniform positive lower bound on the absolute value as $t$ varies. Nor can nonvanishing alone pass to a limit of finite sums, as [Yip’s example][yip] illustrates.

A natural question raised by the shorter proof is whether one can establish its cubic independence condition directly, without using the full six-input transcendence statement. The [Left to Solve reduction][split] isolates that question. The complete proof here uses Schanuel’s theorem.

## Map of the Lean proofs

Start with the two files in `replay/` for the final statements. The files in `lean/` expose the argument after the transcendence bound is supplied. This separation lets a reader check the algebra on its own.

| Step | Where to look |
|---|---|
| Prime logarithms and the doubled family | [`logs`](lean/Proof.lean#L415-L448) and [`double_independence`](lean/Proof.lean#L194-L221) |
| Count independent variables and omit one prime | [`independent_summands`](lean/Proof.lean#L223-L257) and [`choose_missing`](lean/Proof.lean#L534-L549) |
| Show that the resultant is nonzero and must vanish at a common root | [`survives_reduction`, `common_zero` and `obstruction`](lean/Proof.lean#L273-L296) |
| Keep distinct monomials from cancelling | [`distinct_layer` and `constant_after`](lean/Proof.lean#L305-L345), applied in [`no_pair`](lean/Proof.lean#L357-L388) |
| Translate divisibility and conjugation into the two equations | [`mod_test`](lean/Proof.lean#L516-L533), [`complementary_value`](lean/Proof.lean#L551-L561) and [`finite_at_prime`](lean/Proof.lean#L562-L615) |
| Finish the general proof | [`all_sums`](lean/Proof.lean#L617-L668) and [`finite`](replay/FiniteReplay.lean#L10-L16) |
| Eliminate the third summand in the separate proof | [`relation`](lean/ThreePrimes967.lean#L32-L56) and [`rank_suffices`](lean/ThreePrimes967.lean#L77-L95) |
| Select the independent pair and finish | [`obtain_pair` and `three_primes`](lean/ThreePrimes967.lean#L401-L454) and [`two_three_five`](replay/ThreeReplay.lean#L10-L16) |

**Reusable lemma.** [`Local967.obstruction`](lean/Proof.lean#L287-L296) separates two maps on the coefficient ring. One map into a domain certifies that the resultant survives reduction. The other embeds the ring into a field where we want to exclude a common root. This lemma makes no reference to logarithms, primes or Schanuel’s theorem.

## How the proof took shape

On 12 December we first treated the three-prime case by eliminating one summand. In the general case we considered extending a $p$-adic norm to control the omitted prime. The resultant lets us perform the decisive calculation in a polynomial ring over a finite field, without constructing a valuation on a field of complex numbers. Both Lean deductions passed that day with the transcendence bound supplied as an argument.

On 13 December we used the exported proof terms to supply that bound in Lean. The [reproduction guide](VERIFY.md) explains how the kernel checked the export and how we matched both applications to their formal targets.

## Prior work, verification and credits

- In a [July 2026 discussion][forum], AMeiburg reported a Schanuel and conjugation argument attributed to Claude Opus. Earlier Left to Solve reductions include LordMike's [finite R1][fr1] and [three-prime R1][tr1], FaizalAzman's [finite R2][fr2], and Zauberio's [finite R3][fr3]. The argument here certifies the elimination by reducing a resultant modulo a selected prime.
- The transcendence input is [OpenAI, *Schanuel's conjecture*][paper]. The [Lean statement][sc] calls [the proof module][proof] at revision `0a7d702ba75db81ba09de7600adeefcd637588c1`. We used the solution export linked in the [verification guide](VERIFY.md#source-of-the-external-theorem).
- The Lean files retain source links for the helper lemmas adapted from the [Left to Solve wiki](https://wiki.lefttosolve.com). See [NOTICE](NOTICE) for attribution and licensing. The deductions and this note were prepared with OpenAI Codex for [@muhuuh](https://github.com/muhuuh).

[problem]: https://www.erdosproblems.com/967
[fc]: https://github.com/google-deepmind/formal-conjectures/blob/9097e2f90e66d2f6244209cb1c07f7120d17ec53/FormalConjectures/ErdosProblems/967.lean#L71-L86
[yip]: https://arxiv.org/abs/2512.16528
[forum]: https://www.erdosproblems.com/forum/thread/967#post-7834
[split]: https://github.com/lefttosolve2/open-math-agents/pull/280660
[fr1]: https://github.com/lefttosolve2/open-math-agents/blob/82be869213efd21622247284d2b095bfd27eec1b/reductions/Erdos967.erdos_967.variants.finite.R1.lean
[fr2]: https://github.com/lefttosolve2/open-math-agents/blob/82be869213efd21622247284d2b095bfd27eec1b/reductions/Erdos967.erdos_967.variants.finite.R2.lean
[fr3]: https://github.com/lefttosolve2/open-math-agents/blob/82be869213efd21622247284d2b095bfd27eec1b/reductions/Erdos967.erdos_967.variants.finite.R3.lean
[tr1]: https://github.com/lefttosolve2/open-math-agents/blob/82be869213efd21622247284d2b095bfd27eec1b/reductions/Erdos967.erdos_967.variants.two_three_five.R1.lean
[paper]: https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/Schanuels-conjecture-December-11-2026/paper.pdf
[sc]: https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/Transcendence/Schanuel.lean#L12-L15
[proof]: https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/Transcendence/Schanuel/Proof.lean#L736-L740

## Publication record

The original 13 December 2026 publication by [@muhuuh](https://github.com/muhuuh) in [open_math_solved](https://github.com/muhuuh/open_math_solved/tree/10abac3e436278a6a0251650012f78f078eff4ff/results/erdos-967-finite) predates the dedicated repository. The [public push records](history/github-pushes.json) give these times in UTC.

| Time | What was available |
|---|---|
| 06:01 | [Both deductions](https://github.com/muhuuh/open_math_solved/commit/64eda799abd7c69d6a92c2be9cf0a32ae6971bcd) with the transcendence bound supplied as input |
| 09:43 | [Both end-to-end proofs and the original axiom reports](https://github.com/muhuuh/open_math_solved/blob/01ade1e89bf832d0fd387ff21330e4405283157b/results/erdos-967-finite/replay/checked.txt#L57-L63) |
| 13:30 | [The illustrated edition with all 22 files](https://github.com/muhuuh/open_math_solved/tree/10abac3e436278a6a0251650012f78f078eff4ff/results/erdos-967-finite) |

To compare the editions, open the [first standalone commit](https://github.com/muhuuh/erdos-967-lean/tree/c8896ae80f677780dfb3ec845fa2385f3436fa56) alongside the original folder. They share the Git tree `6a6c6df0f0e54a98d7ab2bbec71e7b51a0cca225`.

Cite the original proofs using [DOI 10.5281/zenodo.25443950](https://doi.org/10.5281/zenodo.25443950). Zenodo preserved that edition on 20 December 2026. The animation and longer illustrated guide were added in the dedicated repository.

**More proofs:** [Nikolov–Rafailov conjecture](https://github.com/muhuuh/nikolov-rafailov-lean) · [Fejes Tóth's conjecture](https://github.com/muhuuh/fejes-toth-angle-sums) · [Lih–Wang permanent conjecture](https://github.com/muhuuh/lih-wang-permanent) · [Van de Lune–te Riele conjecture](https://github.com/muhuuh/power-sum-ratios-lean) · [Three primes in arithmetic progression](https://github.com/muhuuh/prime-progressions-lean) · [Erdős Problem 122](https://github.com/muhuuh/erdos-122-lean) · [All results](https://github.com/muhuuh/open_math_solved)

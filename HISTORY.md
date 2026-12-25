# Publication history of the finite Erdős–Ingham proofs

[@muhuuh](https://github.com/muhuuh) published both proofs in [open_math_solved](https://github.com/muhuuh/open_math_solved/tree/10abac3e436278a6a0251650012f78f078eff4ff/results/erdos-967-finite) on **13 December 2026**. OpenAI Codex helped develop the deductions and write the exposition. This repository brings those files together under the problem number. Its creation date belongs to the standalone edition.

[Homepage and animation](README.md) · [Mathematical proof](PROOF.md) · [Illustrated explanation](ONE_PAGER.md) · [Reproduction guide](VERIFY.md) · [Attribution](NOTICE)

## What was public on 13 December 2026?

| Time in UTC | Public record | What readers could check |
|---|---|---|
| 06:01:24 | [`64eda79`](https://github.com/muhuuh/open_math_solved/commit/64eda799abd7c69d6a92c2be9cf0a32ae6971bcd) | The general finite argument and the separate argument for $\lbrace 2,3,5\rbrace$. Both deductions take the transcendence bound as an input. |
| 09:43:42 | [`01ade1e`](https://github.com/muhuuh/open_math_solved/commit/01ade1e89bf832d0fd387ff21330e4405283157b) | The [complete check record](https://github.com/muhuuh/open_math_solved/blob/01ade1e89bf832d0fd387ff21330e4405283157b/results/erdos-967-finite/replay/checked.txt#L57-L63), the replay scripts and the two final Lean theorems using OpenAI’s checked Schanuel proof. |
| 13:22:58 | [`c429264`](https://github.com/muhuuh/open_math_solved/commit/c4292641dfa6dba7192bddcae329ff317cb51aed) | Clarified the two levels of verification. |
| 13:30:38 | [`10abac3`](https://github.com/muhuuh/open_math_solved/tree/10abac3e436278a6a0251650012f78f078eff4ff/results/erdos-967-finite) | The worked example, diagram and proof guide in the edition copied here. |
| 20:02:40 | [Today in AI, issue 199](https://github.com/jaredec/todayinai/issues/199) | A separate project cited the original proof folder, illustrated explanation and verification guide. [Its log entry](https://github.com/jaredec/todayinai/commit/1c56554091104da7b6a3ffa877a0d4fedc1af337) also linked the proof. |

The first four times come from the `created_at` fields of public push events on the original repository. The [saved fields](history/github-pushes.json) come from [GitHub’s rolling events feed](https://api.github.com/repos/muhuuh/open_math_solved/events?per_page=100). Git commit times can differ by seconds. The final time is the creation time of the external issue. That citation corroborates public availability on 13 December. It supplies no independent mathematical review.

## Which files are the same?

The first commit here copies all 22 files in the original [result directory](https://github.com/muhuuh/open_math_solved/tree/10abac3e436278a6a0251650012f78f078eff4ff/results/erdos-967-finite) at `10abac3e436278a6a0251650012f78f078eff4ff`. The identifier of that directory is the Git tree `6a6c6df0f0e54a98d7ab2bbec71e7b51a0cca225`. The standalone edition gives the [full argument](PROOF.md) its own page, updates navigation and verification paths, and adds credit, citation and licensing information. The [original animation](media/erdos-967-animation.mp4) and [three examples](media/erdos-967-general-image.png) accompany this edition. The GIF is a smaller rendering of the animation.

To compare a full clone of this edition with the original, run the following from the root of this checkout. The first command prints the tree of the import. The second checks the imported Lean files, scripts, replay log, diagram and build configuration against the current edition. An empty diff means these files remain unchanged.

```sh
root=$(git rev-list --max-parents=0 HEAD)
git rev-parse "$root^{tree}"
git diff --exit-code "$root" HEAD -- lean replay figures lakefile.toml lean-toolchain NOTICE
```

## Mathematical credit

- **Question.** Paul Erdős and Albert Ingham posed the problem. [Fredy Yip](https://arxiv.org/abs/2512.16528) gave a counterexample for infinite sequences. Both results here concern finite sets.
- **Earlier ideas.** [AMeiburg’s July 2026 post](https://www.erdosproblems.com/forum/thread/967#post-7834) reports a Schanuel and conjugation sketch attributed to Claude Opus. [Earlier reductions and sources](PROOF.md#prior-work-verification-and-credits) include work by LordMike, FaizalAzman and Zauberio. In November, LordMike [proved in Lean](https://github.com/lefttosolve2/open-math-agents/blob/82be869213efd21622247284d2b095bfd27eec1b/reductions/Erdos967.erdos_967.variants.finite.R1.lean) that the finite case follows from Schanuel’s conjecture.
- **Our contribution.** For all finite sets we certify the elimination step by reducing a resultant modulo a chosen prime. For $\lbrace 2,3,5\rbrace$ we give a separate cubic argument. [Both Lean applications](VERIFY.md#what-lean-checked) use [OpenAI’s proof](https://github.com/openai/math/tree/0a7d702ba75db81ba09de7600adeefcd637588c1) through [Andrew Sutherland’s MIT export](https://math.mit.edu/~drew/schanuel/).
- **Related record.** [Left to Solve PR 280660](https://github.com/lefttosolve2/open-math-agents/pull/280660) records a reduction for the three-prime case. The complete proofs are in the independent publication above.

**First complete proof.** Ours is the first published complete proof of the finite case that we know of. We searched GitHub, Left to Solve, arXiv, Zenodo, the problem’s forum and the web, last on 25 December 2026. No mathematician has reviewed the claim to be first yet.

## How to cite

Cite the original proof archive on Zenodo using **[DOI 10.5281/zenodo.25443950](https://doi.org/10.5281/zenodo.25443950)**. The record includes a formatted citation and export options. [GitHub citation metadata](CITATION.cff) refers to the same edition.

The proofs first appeared on **13 December 2026**. The Zenodo deposit on **20 December 2026** preserves [commit `10abac3`](https://github.com/muhuuh/open_math_solved/tree/10abac3e436278a6a0251650012f78f078eff4ff/results/erdos-967-finite) with its licence and notices. The ZIP contains the original proof files and replay logs. The animation and expanded guide belong to the later standalone edition.

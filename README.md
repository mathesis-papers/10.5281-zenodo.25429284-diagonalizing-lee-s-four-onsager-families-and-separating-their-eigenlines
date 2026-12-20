# Diagonalizing Lee’s four Onsager families and separating their eigenlines

**Authors:** Haobo Ma, Wenlin Zhang

We answer Lee’s Problem 11.1 (arXiv:2611.28581v1, §11, (62) on p. 24, problem on p. 25) by showing that every listed element acts diagonalizably on every finite-dimensional irreducible Onsager module over an algebraically closed field of characteristic zero. Four lines in each evaluation module of dimension two yield common eigenbases and transition matrices for Problems 11.2 and 11.3. With r nontrivial regular factors, the first r operators in each family distinguish all its common eigenlines, and this bound is sharp. When all these factors have dimension two and r > 0, the optimal initial lengths are ⌊r/2⌋ + 1 for Aₖ, Bₖ and r for ψ and its tilde counterpart.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25429285](https://doi.org/10.5281/zenodo.25429285)
- Concept DOI: [https://doi.org/10.5281/zenodo.25429284](https://doi.org/10.5281/zenodo.25429284)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [lee-2026-onsager-diagonalizability](https://mathesis-omega-research.apps.chrono-ai.fun/papers/lee-2026-onsager-diagonalizability?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Diagonalizing Lee’s four Onsager families and separating their eigenlines. Mathesis, version 2. https://doi.org/10.5281/zenodo.25429285

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/806bbaa02ba8a926d25aee810c677646f47e5e3d/D5/S3/LinearAlgebra/Onsager/LeeDiagonalizability.lean#L721) | No public receipt |
| Theorem (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/806bbaa02ba8a926d25aee810c677646f47e5e3d/D5/S3/LinearAlgebra/Onsager/LeeDiagonalizability.lean#L721) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/806bbaa02ba8a926d25aee810c677646f47e5e3d/D5/S3/LinearAlgebra/Onsager/LeeDiagonalizability.lean#L721) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.

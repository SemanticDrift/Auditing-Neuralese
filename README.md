# Auditing Neuralese: State Transfer Measured Under Declared Constraints

**Author:** Carolina Johnson (CJ)
**Date:** December 2026
**License:** CC BY 4.0, Attribution required
**DOI:** [10.5281/zenodo.25043373](https://doi.org/10.5281/zenodo.25043373)
**ORCID:** [0009-0002-8819-3347](https://orcid.org/0009-0002-8819-3347)

---

## What This Does

Defines Neuralese as the message format of a learned codec and writes latent communication between models as a state transfer between two state spaces. Audits the transfer against declared constraints with the ⋆ Convergence Operator, which returns the post-projection state, the displacement, and the per-constraint residuals. Works the audit in full for two agents with different weights, extends it to key-value handoffs, and shows how the residual trains the bridge between the agents.

## The Problem It Solves

Hidden states and key-value caches passed between models bypass tokens, so no transcript records them, and they are often described as a language that humans cannot understand. A transfer through a learned map is a computation on numbers, and the quantities that describe it can be computed from the received state.

This paper provides a measurement made at the handoff: a latent-state handoff creates a transfer that can be measured against declared invariants, even when the transferred representation itself is not human-readable.

## The Transfer Channels

| Channel | Transfer | Carries |
|---|---|---|
| Token | T(h) = E_y, with y drawn from softmax(W_U h) | at most log₂ V bits per token |
| Latent, shared weights | T(h) = h | the full state |
| Latent, separate weights | T(h) = W_br h | the full state through a bridge |

For V = 50,000 a token carries at most 15.61 bits, and a 4,096-dimensional state in 16-bit floating point occupies 65,536 bits, about 4,200 times as much.

## What the Paper Establishes

| Result | Statement |
|---|---|
| Displacement | The displacement ‖ψ − ⋆ψ‖ equals the norm of the part of the transfer error that the constraints see, for every point of the constraint set |
| Stacking | Constraints on queries, keys, values, and layer outputs enter by stacking, and adding constraints never enlarges the invariant space |
| Key-value handoff | The residual of the attention output is the attention-weighted average of the row residuals, bounded by the largest row residual |
| Error reduction | When the true state satisfies the declared constraints, ⋆ never increases the distance to it, with an exact variance law under noise |
| Bridge training | The residual gives the gradient ∇_W L = δ_Bᵀ r h_Aᵀ, and the residual contracts when 0 < η‖h_A‖²λ_max < 2 |

A transfer between two agents with different weights is worked on the chalkboard with every step shown. The displacement is 0.0872 against a true error of 0.0894, and the corrected state is 0.0199 from the receiver's own state.

## What This Is Not

This paper does not decode Neuralese or interpret every coordinate of a state. It does not determine what a receiver computes from a state, which is set by the receiver's weights. The error-reduction guarantee holds when the true state satisfies the declared constraints.

## Dependencies

| Framework | DOI |
|---|---|
| The ⋆ Convergence Operator | [10.5281/zenodo.18232257](https://doi.org/10.5281/zenodo.18232257) |

Full publication list: [SemanticDrift.net](https://www.semanticdrift.net/)

## Repository Contents

| File | Description |
|---|---|
| README.md | This file |
| Auditing Neuralese.pdf | Full paper with derivations and the worked example |

## Citation

Johnson, C. (2026). Auditing Neuralese: State Transfer Measured Under Declared Constraints.
SemanticDrift. DOI: [10.5281/zenodo.25043373](https://doi.org/10.5281/zenodo.25043373)
## License

© 2026 Carolina Johnson (CJ)
Licensed under Creative Commons Attribution 4.0 International (CC BY 4.0)
Attribution required. https://creativecommons.org/licenses/by/4.0/

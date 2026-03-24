# FAQ

## How many provers are supported?

48+ backends including Coq, Lean 4, Idris2, Agda, Isabelle, Z3, CVC5, and many more.

## Are proofs sandboxed?

Yes. Each prover runs in an isolated environment with no access to the host filesystem or network. Resource limits (CPU, memory, time) are enforced.

## How is trust scored?

Trust uses a Bayesian confidence model. Proofs verified by multiple independent provers receive higher trust scores. Cross-validation across different proof systems increases confidence.

## Can I add my own prover?

Yes — implement the `ProverBackend` trait and register it in `backends/mod.rs`. See the [Guides](Guides) page.

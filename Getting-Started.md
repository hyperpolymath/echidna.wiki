# Getting Started

## Prerequisites

- Rust (nightly recommended)
- just (task runner)
- openssl-devel / libssl-dev

## Quick Setup

```bash
git clone https://github.com/hyperpolymath/echidna.git
cd echidna
just setup
just doctor
just build
```

## First Proof

```bash
# Start REPL
just repl

# Or verify a proof file
just verify examples/simple.v
```

## Install Prover Backends

```bash
# Install available provers
scripts/install-provers.sh

# Or install specific ones
scripts/install-provers.sh coq lean4 z3
```

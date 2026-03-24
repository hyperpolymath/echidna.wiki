# Architecture

## Trust Pipeline (11 steps)

1. Submission → 2. Format check → 3. Syntax validation → 4. Backend selection → 5. Sandbox setup → 6. Proof execution → 7. Result capture → 8. Confidence scoring → 9. Cross-validation → 10. Trust assignment → 11. Storage

## Prover Backend Trait

All provers implement `ProverBackend`:
```rust
trait ProverBackend {
    fn name(&self) -> &str;
    fn verify(&self, proof: &Proof) -> Result<VerificationResult>;
    fn supported_formats(&self) -> Vec<Format>;
}
```

## Module Map

| Module | Purpose |
|--------|---------|
| `core/` | Proof types, trust levels, result types |
| `backends/` | 48+ prover implementations |
| `pipeline/` | Trust pipeline orchestration |
| `sandbox/` | Isolation and resource limits |
| `api/` | REST endpoint handlers |
| `repl/` | Interactive proof REPL |
| `ml/` | Machine learning for prover selection |

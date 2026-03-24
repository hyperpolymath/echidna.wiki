# Guides

## Adding a New Prover Backend

1. Create `src/backends/your_prover.rs`
2. Implement `ProverBackend` trait
3. Register in `src/backends/mod.rs`
4. Add test proofs in `tests/fixtures/your_prover/`
5. Run: `cargo test --test your_prover`

## Using the API

```bash
# Start API server
just api

# Submit a proof
curl -X POST http://localhost:8080/verify \
  -H "Content-Type: application/json" \
  -d '{"prover": "coq", "proof": "..."}'
```

## Configuring Trust Levels

Edit `config/trust.toml` to adjust:
- Minimum confidence threshold
- Cross-validation requirements
- Prover trust weights

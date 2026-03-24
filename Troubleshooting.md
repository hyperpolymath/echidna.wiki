# Troubleshooting

## Build fails with openssl errors

```bash
# Fedora
sudo dnf install openssl-devel pkg-config

# Ubuntu
sudo apt install libssl-dev pkg-config
```

## Prover not found

Ensure the prover binary is on your PATH:
```bash
which coqc    # Coq
which lean    # Lean 4
which idris2  # Idris2
```

Install provers: `scripts/install-provers.sh`

## Sandbox permission errors

ECHIDNA uses process isolation. On SELinux systems, you may need:
```bash
sudo setsebool -P domain_can_mmap_files 1
```

## Run `just doctor` for a full diagnostic.

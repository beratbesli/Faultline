# Faultline

> **Generate the data your migration wasn't ready for.**

Faultline generates schema-valid adversarial PostgreSQL states, executes your real database migration, observes failures or semantic data loss, and reduces discovered problems into minimal reproducible counterexamples.

```text
Understand Schema ---> Synthesize Valid State ---> Execute Migration
         ^                                               |
         |                                               v
  Replay & Verify <--- Minimize Dataset <--- Observe Failure / Loss
```

- **Predictions suggest risk. Faultline produces evidence.**
- **AI may propose. Faultline must prove.**

## Quickstart

```bash
# 1. Build and install
cargo build --release
cp target/release/faultline ~/.local/bin/

# 2. Verify health & initialize configuration
faultline doctor
faultline init --up-sql ./migrations/001_up.sql
faultline inspect

# 3. Run counterexample search
faultline test --experiments 100 --seed 912831

# 4. Replay or export reproduction bundle
faultline replay <counterexample_id> --repeat 100
faultline export <counterexample_id> ./reproduction-package
```

## Failure Classes & Search Strategies

- **Migration Execution Failures:** Unique constraint, `NOT NULL`, foreign key, check constraint, cast, and arithmetic overflow errors.
- **Semantic Data Loss:** Succeeding migrations that silently lose data (e.g., `NUMERIC` → `INTEGER` truncation).
- **Collision Introduction:** Case-folding, trimming, and normalization creating unexpected duplicates.
- **Irreversible Migrations:** `UP -> DOWN -> COMPARE` rollback verification.
- **Strategies:** `collision`, `precision`, `nullability`, `boundary`, and schema-constrained `random` fuzzing.

## CI / CD Integration

Exit codes: `0` (no counterexamples), `1` (counterexample discovered), `2` (configuration or database error).

```yaml
name: Migration Test
on: [pull_request]
jobs:
  faultline:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Faultline
        run: faultline test --experiments 500 --seed 42 --json
```

## Model Context Protocol (MCP)

Expose schema inspection, migration analysis, search, and replay tools over `stdio` without granting raw destructive database access:

```bash
faultline mcp
```

## Documentation

- [Architecture Guide](docs/architecture.md)
- [Configuration Reference](docs/configuration.md)
- [CLI Reference](docs/cli.md)
- [MCP Server Setup](docs/mcp.md)
- [Product Vision and Boundaries](docs/product-vision.md)
- [Security Policy and Threat Model](SECURITY.md)
- [Safety & Isolation Model](docs/safety.md)

## License

Licensed under Apache-2.0 or MIT, at your option. See [LICENSE-APACHE](LICENSE-APACHE) and [LICENSE-MIT](LICENSE-MIT).

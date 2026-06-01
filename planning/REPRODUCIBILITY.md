# Reproducibility Notes

Current public artifacts:

- Paper repository: <https://github.com/omnirexflora-labs/fpcl-paper>
- Implementation artifact: `omniclaw==0.0.8`
- Package release: <https://pypi.org/project/omniclaw/0.0.8/>
- Benchmark repository: <https://github.com/omnirexflora-labs/fpcl-benchmarks>
- Benchmark release: <https://github.com/omnirexflora-labs/fpcl-benchmarks/releases/tag/v0.1.0>
- arXiv source package in this repository: `dist/arxiv-fpcl-20260529.tar.gz`

The benchmark repository installs OmniClaw from PyPI and includes Docker Compose
with Redis for reproduction:

```bash
docker compose up --build --abort-on-container-exit --exit-code-from benchmarks
```

The raw benchmark records used by the active manuscript are:

- `benchmarks/results/raw/concurrency_20260529T124036Z.json`
- `benchmarks/results/raw/idempotency_retry_20260529T124106Z.json`
- `benchmarks/results/raw/lifecycle_20260529T124118Z.json`
- `benchmarks/results/raw/trust_policy_20260529T124127Z.json`
- `benchmarks/results/raw/audit_reconstruction_20260529T124138Z.json`
- `benchmarks/results/raw/outcome_unknown_20260529T124145Z.json`
- `benchmarks/results/raw/overhead_20260529T124154Z.json`
- `benchmarks/results/raw/failure_injection_20260529T124200Z.json`

Use these results with their stated limits. They do not prove exactly-once
external payment effects, universal finality, external payment-service
correctness, distributed crash safety, regulatory compliance, or independently
tamper-evident audit storage.

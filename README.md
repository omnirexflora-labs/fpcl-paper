# Policy-Constrained Financial Execution for Autonomous Agents

This repository contains the manuscript package for the FPCL paper:

**Policy-Constrained Financial Execution for Autonomous Agents**

The paper introduces the Financial Policy Control Layer (FPCL), a buyer-side
control layer that decides whether an autonomous agent's payment intent may
become financial execution. The artifact studied in the paper is
`omniclaw==0.0.8`.

## Repository Layout

- `latex/main.tex`: active LaTeX manuscript source.
- `latex/main.pdf`: compiled manuscript PDF.
- `latex/references.bib`: BibTeX references used by the manuscript.
- `latex/figures/`: paper figures included in the compiled PDF.
- `references/verified-sources.md`: source verification notes.
- `planning/REPRODUCIBILITY.md`: reproducibility notes for the active paper.
- `dist/arxiv-fpcl-20260529/`: arXiv-ready source package directory.
- `dist/arxiv-fpcl-20260529.tar.gz`: arXiv-ready source archive.

## Public Artifacts

- Paper repository: <https://github.com/omnirexflora-labs/fpcl-paper>
- Benchmark repository: <https://github.com/omnirexflora-labs/fpcl-benchmarks>
- Benchmark release: <https://github.com/omnirexflora-labs/fpcl-benchmarks/releases/tag/v0.1.0>
- Implementation artifact: <https://pypi.org/project/omniclaw/0.0.8/>

## Build

From the `latex/` directory:

```bash
tectonic main.tex
```

Traditional TeX build sequence:

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

## Reproducibility

The benchmark artifact is intentionally maintained in a separate repository:

```text
omnirexflora-labs/fpcl-benchmarks
```

That repository installs `omniclaw==0.0.8` from PyPI and includes Docker
Compose instructions for reproducing the deterministic benchmark suite.

```bash
git clone https://github.com/omnirexflora-labs/fpcl-benchmarks.git
cd fpcl-benchmarks
docker compose up --build --abort-on-container-exit --exit-code-from benchmarks
```

The benchmark suite supports the bounded artifact claims stated in the paper.
It does not establish exactly-once external payment effects, universal payment
finality, external payment-service correctness, distributed crash safety,
regulatory compliance, independent tamper-evident audit storage, or production
latency.

## Citation

Use the repository release or commit hash for artifact citation until an arXiv
identifier or DOI is available.

# LaTeX Manuscript Package

This directory contains the draft LaTeX package for:

Policy-Constrained Financial Execution for Autonomous Agents

Canonical paper repository:

<https://github.com/omnirexflora-labs/fpcl-paper>

Benchmark artifact repository:

<https://github.com/omnirexflora-labs/fpcl-benchmarks>

## Files

- `main.tex`: draft manuscript source.
- `references.bib`: verified BibTeX seed copied from `../references/`.
- `main.pdf`: locally compiled draft PDF.

## Current Build Status

Compiled locally with Tectonic. The current build writes `main.pdf`
successfully.

Build command used:

```bash
tectonic main.tex
```

Traditional TeX build sequence, if using a full TeX distribution:

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

or:

```bash
latexmk -pdf main.tex
```

## Figure Policy

Do not include every benchmark figure in the paper. Use a small subset that
supports the main claims:

- concurrency overspend comparison
- idempotency duplicate-submission comparison
- lifecycle transition matrix
- trust-policy decision matrix or verdict counts
- outcome-unknown replay checks
- optional overhead figure if space allows

The regenerated SVGs live under `../benchmarks/reports/figures/`.

For arXiv packaging, convert selected SVGs to PDF or another supported format
and include the converted files in this directory. Do not rely on external links
for figures.

## Remaining Packaging Tasks

- Confirm optional ORCID before final arXiv metadata entry.

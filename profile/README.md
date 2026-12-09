# ProteinGym

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.15293562.svg)](https://doi.org/10.5281/zenodo.15293562)
[![PyPI version](https://img.shields.io/pypi/v/proteingym-base.svg)](https://pypi.org/project/proteingym-base/)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

ProteinGym is a widely used resource for comparing how well models predict the
effects of protein mutations. This organization holds formal schemas for
standardizing data storage, model containers with pinned dependencies under a
unified architecture, and benchmarking infrastructure to support bespoke
experiments.

- **Leaderboard and dataset browser**:
  [proteingym.github.io/proteingym-benchmark](https://proteingym.github.io/proteingym-benchmark/)
- **Datasets**: [ProteinGym on Hugging Face](https://huggingface.co/datasets/ProteinGym/ProteinGym2.0)
- **Original (old) ProteinGym**:
  [OATML-Markslab/ProteinGym](https://github.com/OATML-Markslab/ProteinGym)

## Core repositories

### 🧬 [proteingym-base](https://github.com/ProteinGym/proteingym-base)

**The shared library that data and models are processed and stored through.**

- **Purpose**: provides structured dataset classes and tools to facilitate benchmarking.
- **Key features**:
  - `Dataset` and `Subsets`: a dataset built from a TOML
    [manifest](https://github.com/ProteinGym/proteingym-base/blob/main/docs/manifest.md),
    with named cross-validation splits.
  - `.pgdata` archives: one self-contained file per dataset, for sharing and
    reloading.
  - Schemas for assays, sequences, structures and MSAs (FASTA, PDB, CIF, A3M,
    CSV).
  - `ModelCard`: the YAML front matter contract every model in the collection
    fills in.
  - Metrics (Spearman, top-k recovery, ...) and a `proteingym-base` CLI that
    builds archives and scores predictions.
- **Target users**: researchers assembling or sharing variant-effect datasets,
  and ML practitioners.

Install it with `pip install proteingym-base`.

### 🏆 [proteingym-benchmark](https://github.com/ProteinGym/proteingym-benchmark)

**Runs models and publishes results.**

- **Purpose**: turn model cards and dataset archives into reproducible runs and
  a public leaderboard.
- **Key features**:
  - Two DVC pipelines: supervised and zero-shot.
  - CI that validates every submitted model through the real pipelines on a
    dummy dataset, and publishes the model images to the GitHub Container
    Registry.
  - SvelteKit website that serves the leaderboard, the model pages, and the
    dataset pages.
- **Target users**: model developers, and researchers comparing prediction
  methods.

#### 📦 [proteingym-models](https://github.com/ProteinGym/proteingym-models)

**The model collection.**

- **Purpose**: hold every model as a card plus a container recipe.
- **Key features**:
  - Mounted into the benchmark as a git submodule at `models/`.
  - No mandated framework: the pipelines invoke the image's entrypoint, so any
    runner code works as long as it meets the entrypoint conventions.
- **Target users**: anyone submitting a model to the benchmark.

Submit a model with a pull request against this repository. See the benchmark's
[submission policy](https://github.com/ProteinGym/proteingym-benchmark/blob/main/CONTRIBUTING.md#model-submission-policy).

## How the three fit together

```text
             proteingym-base  (pip install proteingym-base)
    Dataset / Subsets - .pgdata archives - ModelCard - metrics - CLI
                                 |
            datasets, the model-card schema and the scoring
                                 |
          +----------------------+----------------------+
          v                                             v
   proteingym-models  ---- git submodule at ---->  proteingym-benchmark
   model cards and              models/            DVC pipelines, CI,
   container recipes                               leaderboard website
```

A benchmark run moves through all three:

1.  A dataset is assembled with **proteingym-base** from a TOML manifest and
    dumped as a `.pgdata` archive. Archives carrying cross-validation splits are
    what the benchmark consumes.
2.  A model is contributed to **proteingym-models** as a model card plus a
    container recipe. The benchmark needs no change: it reads the card to work
    out how to run the model.
3.  **proteingym-benchmark** expands the cards and the archives into a
    dataset x model x fold matrix and runs one container per job.
4.  Inside the container, the runner loads the archive with
    **proteingym-base**, builds the model the card names, scores the test
    instances and writes predictions back out as `.pgdata`.
5.  The `proteingym-base` CLI scores those predictions into a `metrics.csv`, and
    the benchmark's website renders it next to the model cards from
    **proteingym-models**.

## Getting started

- **Working with the data**: read the
  [tutorial notebooks](https://github.com/ProteinGym/proteingym-base/tree/main/docs/notebooks)
  in proteingym-base, which cover building datasets, archiving them and creating
  splits.
- **Submitting a model**: read the
  [proteingym-models README](https://github.com/ProteinGym/proteingym-models#readme)
  for the model-card fields and the container layout.
- **Running the benchmark locally**: read the
  [proteingym-benchmark README](https://github.com/ProteinGym/proteingym-benchmark#readme).

## Technical requirements

- **Python**: 3.12 or newer.
- **Containerization**: Docker for the benchmark pipelines and CI. Every model
  also ships a `Singularity.def`, for Apptainer/Singularity on HPC clusters
  without Docker.
- **Data versioning**: DVC.
- **Package management**: uv or pip.

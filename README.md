# minigraph

minigraph builds pangenome graphs from assemblies and maps sequences to linear or graph references.

minigraph is developed by the [minigraph project](https://github.com/lh3/minigraph). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `minigraph` · `0.21-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/minigraph/0.21-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/minigraph) and [GHCR](https://github.com/taffish/minigraph/pkgs/container/minigraph).

**[Installation](#installation) · [Data and Databases](#data-and-databases) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

Minigraph 0.21 defaults to `minigraph` for graph construction and sequence-to-graph alignment. Name a script after the launcher for related file operations. `mgutils.js` handles BED and GAF utilities, `mgutils-es6.js` includes `merge2vcf` and `gafcall.js` handles GAF and VCF. Supply your own reference data.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install minigraph 0.21-r1
```

## Data and Databases

### Resources, Databases, and Platform

No external database, network service, GPU, or bundled reference genome is
required at run time. Native container builds are requested for `linux/amd64`
and `linux/arm64`.

CPU, memory, and disk requirements scale with graph size, assembly size, and
thread count. The upstream README notes that graph generation for large human
assembly collections can be multi-day work on many CPU cores; the smoke test
uses only small mitochondrial fixtures.

## Quick Start

Use `ref.fa` as the linear reference and `query.fa` as the query FASTA.

```sh
taf-minigraph-v0.21-r1 minigraph ref.fa query.fa > out.paf
```

Inspect the PAF mappings in `out.paf`.

## Usage

Access Minigraph usage and version:

```sh
taf-minigraph
taf-minigraph -- --version
taf-minigraph minigraph --version
```

Map sequence to sequence and write PAF:

```sh
taf-minigraph minigraph ref.fa query.fa > out.paf
```

Map sequence to a graph and write GAF/PAF-like output:

```sh
taf-minigraph minigraph -cx lr graph.gfa query.fa > out.gaf
```

Generate an rGFA graph from assemblies:

```sh
taf-minigraph minigraph -cxggs -t 16 ref.fa sample1.fa sample2.fa > graph.gfa
```

Call per-sample paths through graph bubbles:

```sh
taf-minigraph minigraph -xasm --call -t 16 graph.gfa sample.fa > sample.call.bed
```

Run bundled helper scripts:

```sh
taf-minigraph mgutils.js
taf-minigraph mgutils-es6.js merge2vcf --help
taf-minigraph gafcall.js version
```

Use the separate gfatools app for common downstream graph utilities:

```sh
taf-gfatools gfatools bubble graph.gfa > bubbles.bed
taf-gfatools gfatools gfa2fa -s graph.gfa > stable.fa
```

### Command Mode

TAFFISH command mode is enabled. Option-leading calls such as
`taf-minigraph -cxggs ...` go to the default `minigraph` command. Explicit
command-mode calls run a named executable inside the same container:

```sh
taf-minigraph minigraph --version
taf-minigraph mgutils.js merge
taf-minigraph k8 /usr/local/share/minigraph/misc/mgutils-es6.js
```

Because Minigraph's first positional argument is often an input file, scripts
should prefer the explicit `taf-minigraph minigraph ...` form for normal
analysis runs. The shorter default-command form is mainly useful when the
first Minigraph argument is an option, for example `taf-minigraph -cxggs ...`.

### TAFFISH help

```sh
taf-minigraph-v0.21-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/minigraph/0.21-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Inputs

| Input | Meaning | Notes |
| --- | --- | --- |
| FASTA | linear reference or query assemblies/sequences | uncompressed or gzipped input is supported through zlib |
| GFA/rGFA | graph reference input | rGFA is preferred for reference-coordinate interpretation |
| BED-like call output | helper-script input for merge/VCF workflows | produced by `minigraph -xasm --call` |

### Output Notes

Minigraph writes mappings or graph output to stdout by default. Common outputs
include:

- PAF for sequence-to-sequence mapping
- GAF-like output for sequence-to-graph mapping
- rGFA/GFA for graph generation
- BED-like records from `--call`

Use shell redirection or `-o FILE` where upstream supports it. Large graph
generation runs can produce large stdout and stderr logs; redirect both in
production workflows.

## Technical Details

Release: [v0.21-r1](https://github.com/taffish/minigraph/tree/v0.21-r1) · [Package manifest](https://github.com/taffish/minigraph/blob/1a592ae1b9c778e27d09b8bab88b8e5e8b4c5948/taffish.toml) · Image: `ghcr.io/taffish/minigraph:0.21-r1`

<details>
<summary>Package overview</summary>

`minigraph` packages upstream Minigraph for TAFFISH.

Package identity:

- name: `minigraph`
- command: `taf-minigraph`
- kind: `tool`
- version: `0.21-r1`
- license: Apache-2.0
- upstream: https://github.com/lh3/minigraph
- upstream release: `v0.21`
- runtime version: `minigraph --version` reports `0.21-r606`
- image: `ghcr.io/taffish/minigraph:0.21-r1`

</details>

<details>
<summary>What This App Packages</summary>

Minigraph is a sequence-to-graph mapper and reference pangenome graph
constructor. It maps query sequences to linear FASTA references or GFA/rGFA
graphs, incrementally augments graphs from assemblies, emits PAF/GAF/GFA, and
can call per-sample paths through bubbles with `--call`.

This TAFFISH image builds upstream Minigraph `v0.21` from the official GitHub
tag and includes:

- `minigraph 0.21-r606`
- upstream `misc/mgutils.js`, `misc/mgutils-es6.js`, and `misc/gafcall.js`
- `k8 1.2` so the bundled JavaScript helpers can run directly
- upstream README, NEWS, man page, license, and small mitochondrial test data

</details>

<details>
<summary>Scope</summary>

This app supports:

- sequence-to-sequence mapping, similar in spirit to minimap2 without full
  minimap2 feature parity
- sequence-to-graph mapping against GFA/rGFA input
- incremental graph generation with presets such as `-cxggs`
- assembly-to-graph mapping and bubble path calling with `-xasm --call`
- direct command-mode access to bundled helper scripts and `k8`

This app does not:

- bundle production pangenome graphs, reference genomes, AGC archives, or human
  MHC cookbook data
- bundle `gfatools`; use the separate `taf-gfatools` app for `bubble`,
  `gfa2fa`, `gfa2bed`, and related GFA post-processing
- replace manual graph/SV curation or full scientific validation on production
  assemblies

</details>

<details>
<summary>Container Contents</summary>

- `minigraph`: upstream mapper and graph constructor
- `mgutils.js`, `mgutils-es6.js`, `gafcall.js`: upstream helper scripts
- `k8`: JavaScript runtime used by the helper scripts
- `/usr/local/share/minigraph/testdata/`: upstream small mitochondrial fixtures
- `/usr/local/share/doc/minigraph/`: upstream README and NEWS

</details>

<details>
<summary>Boundaries</summary>

This app is the Minigraph command-line runtime plus upstream helper scripts.
It intentionally keeps `gfatools` as a separate TAFFISH app because `gfatools`
is an independent GFA utility suite with its own package, release history, and
documentation in this hub.

The bundled `mgutils*.js` scripts are exposed for users following upstream
Minigraph recipes, but cookbook-scale workflows may still require external data
such as AGC archives, GNU parallel, or project-specific graph inputs prepared
outside this app.

</details>

<details>
<summary>Testing</summary>

The smoke test covers:

- `minigraph` runtime version `0.21-r606`
- upstream usage text
- bundled `mgutils.js`, `mgutils-es6.js`, `gafcall.js`, and `k8`
- dynamic-library completeness for `minigraph` and `k8`
- sequence-to-sequence PAF output, including gzipped query input
- graph generation with `-cxggs`
- bubble path calling with `-xasm --call`

The smoke test is small, deterministic, and offline. It does not replace full
scientific validation on real pangenome graphs or production assemblies.

</details>

## Troubleshooting

- `taf-minigraph --help` shows the TAFFISH help. Run `taf-minigraph` or
  `taf-minigraph -- --version` for upstream usage/version.
- Minigraph does not implement `--help`; with no arguments it prints its usage.
- If `gfatools bubble` or `gfatools gfa2fa` is needed, install/use
  `taf-gfatools` instead of expecting those commands in this image.
- Use `-t` to control threads and redirect stdout/stderr for large graph runs.

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT.

TAFFISH app packaging: Apache-2.0.

Upstream Minigraph is distributed under the MIT license. The bundled `k8`
runtime keeps its upstream license from the Bioconda package. Cite Minigraph as:

Li H, Feng X, Chu C. The design and construction of reference pangenome graphs
with minigraph. Genome Biology 21, 265 (2020). DOI:
`10.1186/s13059-020-02168-z`.

Upstream resources:

- https://github.com/lh3/minigraph
- https://github.com/lh3/minigraph/releases/tag/v0.21
- https://github.com/lh3/gfatools

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.

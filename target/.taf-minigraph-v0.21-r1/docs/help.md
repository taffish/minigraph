minigraph 0.21-r1

Purpose:
  Minigraph is a sequence-to-graph mapper and reference pangenome graph
  constructor. It maps FASTA query sequences to FASTA/GFA/rGFA targets,
  incrementally generates rGFA graphs, and can call assembly paths through
  graph bubbles.

Usage:
  taf-minigraph
  taf-minigraph -- --version
  taf-minigraph minigraph ref.fa query.fa > out.paf
  taf-minigraph minigraph -cx lr graph.gfa query.fa > out.gaf
  taf-minigraph minigraph -cxggs -t 16 ref.fa sample1.fa sample2.fa > graph.gfa
  taf-minigraph minigraph -xasm --call graph.gfa sample.fa > sample.call.bed

Common workflows:
  taf-minigraph minigraph ref.fa asm.fa > asm_vs_ref.paf
  taf-minigraph minigraph -cx lr graph.gfa reads_or_asm.fa > mappings.gaf
  taf-minigraph minigraph -cxggs -l10k ref.fa hap1.fa hap2.fa > tiny.graph.gfa
  taf-minigraph minigraph -xasm -l10k --call graph.gfa hap1.fa > hap1.call.bed
  taf-gfatools gfatools bubble graph.gfa > bubbles.bed
  taf-gfatools gfatools gfa2fa -s graph.gfa > stable.fa

Packaged commands:
  minigraph        Upstream mapper and graph constructor.
  mgutils.js       Upstream helper script for Minigraph BED/GAF workflows.
  mgutils-es6.js   Upstream helper script including merge2vcf.
  gafcall.js       Upstream GAF/VCF helper script.
  k8               JavaScript runtime used by the helper scripts.

Upstream usage and version:
  taf-minigraph                 Show upstream Minigraph usage.
  taf-minigraph -- --version    Show upstream Minigraph runtime version.
  taf-minigraph minigraph --version
  taf-minigraph mgutils.js
  taf-minigraph gafcall.js version

Command-mode note:
  Prefer taf-minigraph minigraph ... for normal analysis runs because the first
  Minigraph positional argument is usually an input file. Short forms such as
  taf-minigraph -cxggs ... are mainly for option-leading Minigraph calls.

Inputs:
  FASTA       Linear reference or query assemblies/sequences.
  GFA/rGFA    Sequence graph target; rGFA is preferred for reference graphs.
  BED-like    Optional Minigraph call output for helper-script workflows.

Key outputs:
  PAF         Sequence-to-sequence mapping output.
  GAF-like    Sequence-to-graph mapping output.
  GFA/rGFA    Incremental graph generation output.
  BED-like    Per-sample graph-bubble path calls from --call.

Platform and resources:
  Native container builds are requested for linux/amd64 and linux/arm64.
  No external database, network service, GPU, or bundled reference genome is
  required at run time. CPU, RAM, and disk use scale with graph/assembly size.

Boundaries:
  gfatools is not bundled here; use the separate taf-gfatools app for bubble,
  gfa2fa, gfa2bed, stat, view, and related GFA post-processing.
  Cookbook-scale workflows may require external data, AGC archives, GNU
  parallel, or project-specific graph inputs prepared outside this app.

Detailed documentation:
  https://github.com/lh3/minigraph
  https://github.com/lh3/minigraph#users-guide
  https://github.com/lh3/gfatools

Wrapper options:
  taf-minigraph --help       Show this TAFFISH help.
  taf-minigraph --version    Show TAFFISH wrapper version.
  taf-minigraph --compile    Compile the TAFFISH wrapper.
  taf-minigraph -- --version Pass option-leading arguments to minigraph.

Notes:
  Minigraph does not implement --help; run taf-minigraph with no arguments for
  upstream usage. Redirect stdout and stderr for large graph-generation runs.

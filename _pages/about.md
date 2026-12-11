---
layout: about
title: home
permalink: /
heading: "Bignon Research Group"
tagline: "Modeling DNA compaction and repair"
affiliation: >-
  Laboratoire de Physique et Chimie Théoriques &middot; Université de Lorraine &amp; CNRS &middot; Nancy, France
banner: /assets/img/banner.jpg # picture shown behind the title band
banner_alt: "Nucleosome model: DNA wrapped around the histone octamer"

figures:
  - image: /assets/img/research/histone-unwrapping.jpg
    alt: "Nucleosome models showing DNA unwrapping at the entry and exit sites, with the phi and theta angles marked"
    caption: "Effect of histone post-translational modifications"
    ref: "Karami & Bignon, Comput. Struct. Biotechnol. J. 23, 1387 (2024)"
    doi: "10.1016/j.csbj.2024.03.025"
  - image: /assets/img/research/sirt6-nucleosome.jpg
    alt: "SIRT6 bound to the nucleosome"
    caption: "Sirtuins at the nucleosome"
    ref: "Smirnova et al., eLife 12, RP87989 (2024)"
    doi: "10.7554/eLife.87989"
  - image: /assets/img/research/dna-lesion-nucleosome.jpg
    alt: "Superimposed nucleosome structures for undamaged DNA and 8oxoG:A, with a zoom on the lesion site"
    caption: "DNA lesions and repair"
    ref: "Vito et al., Biomolecules 16, 999 (2026)"
    doi: "10.3390/biom16070999"
---

We study how DNA is packaged in the cell, and what happens to that packaging when the genome must be read, copied or repaired. In a human cell, two metres of DNA fold into a nucleus a few micrometres wide. The first step is the nucleosome: 147 base pairs of DNA wrapped around a core of eight histone proteins. How tightly the DNA is wrapped decides whether a gene is accessible.

Our group attacks this problem with molecular simulation. We combine classical molecular dynamics, coarse-grained models, enhanced sampling, free-energy calculations and hybrid quantum mechanics/molecular mechanics (QM/MM). These methods let us follow chromatin at atomistic resolution, and explain why a chemical modification changes the way the nucleosome moves and interacts.

<!-- figures -->

## How histone modifications regulate DNA compaction

Histones carry many chemical marks: acetylation, methylation, oxidation, ADP-ribosylation. Each mark changes how DNA interacts with the histone octamer. We simulate nucleosomes with and without a given mark, and measure what changes: DNA unwrapping at the entry and exit sites, DNA breathing around the dyad, and the contacts that hold the particle together. The aim is to explain how a small chemical change can shift a nucleosome between a compact, silent state and an open, active one.

## How histone modifications are written and erased

Enzymes add and remove these marks. Inside the nucleosome the target residue is often buried, so the enzyme must first reach it. We model how an enzyme binds the nucleosome, which conformational changes expose the substrate, and how the reaction proceeds once the two meet. Lysine deacetylation by sirtuins is a current focus. The same questions apply to other writers and erasers.

## How DNA lesions are accommodated, and how repair reaches them

DNA is damaged by radiation and by reactive oxygen species. Inside a nucleosome, a lesion sits in sharply curved DNA and is partly hidden by the histone core. We ask how the lesion changes the structure and the dynamics of the particle, and how the repair machinery recognises it and gains access. We also study how lesions form in nucleosomal DNA, and how the histone core changes the repair outcome.

We also build the analysis tools that these studies need, such as ComPASS for communication pathways in protein–nucleic acid complexes and InterMap for interaction fingerprints in large molecular ensembles.

[Meet the group]({{ '/people/' | relative_url }}) or see [open positions]({{ '/open-positions/' | relative_url }}).

## Support

The group is funded by the [Agence Nationale de la Recherche (ANR)](https://anr.fr), [INSERM](https://www.inserm.fr) and the [Université de Lorraine](https://www.univ-lorraine.fr).

Calculations run on national resources from [GENCI](https://www.genci.fr) and on the regional [EXPLOR](https://explor.univ-lorraine.fr) cluster.

# Pantograph User Guide


![](https://graph-genome.github.io/img/pantograph.png)

* [Full Pantograph Technical Specification](https://docs.google.com/document/d/1NEYkRS6Ux1w_v0Soe74FeOAMOxGHOzDun00LdjMi-74)
---
## Quick Start

If you already have familiarity with graph genomes, there’s just 6 things you
need to know to interpret a Pantograph visualization. If there are unfamiliar
terms, keep reading for a more detailed explanation.

1. The [graph nodes](Introduction#an-introduction-to-pangenome-graphs) containing sequence are [sorted](Introduction#pangenome-sequence) left to right in their rough
linear order. Alternative nodes are placed in their genomic context.

2. Deletions / insertions appear in the [MSA Matrix](Introduction#pangenome-matrix-depiction-of-single-nucleotide-variants) as columns with blank cells in most
individuals.

3. SNPs appear as a mostly blank column where individuals with the SNP have a
cell filled in for the [alternative allele](Introduction#pangenome-matrix-depiction-of-single-nucleotide-variants).

4. Pantograph identifies co-linear syntenic regions and encapsulates them in
[Components](Links).

5. Linear Components are connected by non-linear [Links](Links). These are edges
representing inversions or translocations. This visualization technique allows
Pantograph to treat all individuals who share a rearrangement as a single
“variant” called a Link Column which contain colored cells indicating presence
or absence of the rearrangement in an individual.

6. You can zoom out by increasing “[Bin Width](Bin-Size)”: the number of ‘adjacent’
nucleotides binned together in the pangenome. This tends to lump SNPs with their
surrounding sequence while preserving large deletions. Bin widths of kilobases
will show you only the large scale rearrangements of the pangenome.
![](images/image4.png)
### Browse [Public Sequence Resource Data](https://workbench.lugli.arvadosapi.com/projects/lugli-j7d0g-825x3r5vcs41dus)
If you want to skip everything else, just go to [[Visualization of Public Sequence Resource Data|SARS-Examples#visualization-of-public-sequence-resource-data]] to take a look at a graphical pangenome of COVID-19 data.

### [Next: Introduction](Introduction)


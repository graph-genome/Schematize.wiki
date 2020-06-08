# Tutorial: Getting Started Using Pantograph

Welcome to Pantograph Genome Browser.

## Quick Start

If you already have familiarity with graph genomes, there’s just 6 things you
need to know to interpret a Pantograph visualization. If there are unfamiliar
terms, keep reading for a more detailed explanation.

1. The graph nodes containing sequence are sorted left to right in their rough
linear order. Alternative nodes are placed in their genomic context.

2. Deletions / insertions appear as columns with blank cells in most
individuals.

3. SNPs appear as a mostly blank column where individuals with the SNP have a
cell filled in for the alternative  allele.

4. Pantograph identifies co-linear syntenic regions and encapsulates them in
Components.

5. Linear Components are connected by non-linear Links. These are edges
representing inversions or translocations. This visualization technique allows
Pantograph to treat all individuals who share a rearrangement as a single
“variant” called a Link Column which contain colored cells indicating presence
or absence of the rearrangement in an individual.

6. You can zoom out by increasing “bin width”: the number of ‘adjacent’
nucleotides binned together in the pangenome. This tends to lump SNPs with their
surrounding sequence while preserving large deletions. Bin widths of kilobases
will show you only the large scale rearrangements of the pangenome.


## Introduction

This tool was designed to overcome several limitations of existing techniques in
order to communicate more information about the biological reality of genetic
diversity.  Pantograph’s main goals are 1) Show any combination of genome
rearrangements between individuals 2) show all sequence diversity in a
reference-free global view. 

The left to right x-axis of the browser is not a
single reference genome nucleotide position, but instead a pangenome union of
all genetic diversity within the species. You’ll be able to see the sequences of
specific individuals placed in the larger context of total genetic diversity.


At the end of this tutorial you should be able to browse a pangenome and
translate what you see into biological insights.


## An Introduction to Pangenome Graphs

![](images/image15.png)


### Pangenome Sequence

![](images/image5.png)


### Pangenome Matrix depiction of Single Nucleotide Variants

Let’s start with the familiar territory of [Multiple Sequence
Alignments](https://www.ebi.ac.uk/Tools/msa/) (MSA). An MSA shows many
individual sequences together by inserting gaps in Individual A at the position
where Individual B has extra sequence. This means that each column of an MSA
shows one homologous base across all individuals. Of course, homology is
inferred, not known. We tweak this concept by introducing a new column for every
observed variant.

In a Pangenome Matrix (Matrix), each variant has its own column and is shown as
either present or absent in each individual. In this representation of the
multiple sequences, SNPs, insertions, and deletions are all represented in the
same way. This allows you to read off the sequence of any individual by reading
the top “Pangenome Sequence” and skipping nucleotides that are not present for
that individual.

![](images/image13.png)

![](images/image25.png)


### Links to join Components

The Matrix is incapable of depicting nonlinear structural rearrangements. We
therefore break the matrix up into blocks, called Components, where the ends of
each Component correspond to the break-points for inversions and translocations
in the genome.  We use colored lines to show structural variations present in
the pangenome. These join different components in different ways for each
individual. We call these lines “Links”. 

Link is an alternative Edge
representing a structural rearrangement that shows the order of matrix
components in each individual. (Graph Genomes use edges for every kind of
variant. Our Component Segmentation software identifies the rare few Edges that
are nonlinear rearrangements and groups individuals sharing the same structural
rearrangement (https://github.com/graph-genome/component_segmentation). If
rearrangements are rare, one Component can contain thousands of Graph Genome
Nodes.)

In order to clearly show which Link applies to which individual, we introduce
“Departure” and “Arrival” columns at the end of each Component. Links are drawn
with an arrow point on the Arrivals side, and presence / absence of that
particular Link is shown in the Link Column below for each individual. 

There can
be more than one Departure or Arrival Column at the edges of one component, to
show multiple structural rearrangements at the same break point. The rule for
reading multiple Links is that each individual will only follow each Link at
most once.

![](images/image27.png)


Structure Variant Only View: Each box is one Component.

Adjacent Components are connected by black Links. Alternative Links are
structural variants shown in various colors. Links can be decorated with an
allele frequency based on the number of individuals that share the structural
variant.

The Matrix containing sequence can be hidden using “Show Rearrangements Only”
view, in which sequence information is hidden in favor of showing the frequency
of different structural variants within the pangenome. The browser has two
affordances for following a particular individual. 

The user can hover over an
individual to highlight the entire path of that individual. Links show non-
linear connections between two components. Sometimes the end of the Link
corresponds to a component outside the viewport. Clicking on a Link can be used
to jump the genome browser to the other side of the Link when the corresponding
Component is outside the viewport.

    TCCAA---CTCTCTGTGGTTCCGGTTGCTAT*
    TCCAAGGTCTCTCTGTGGTTCC----GCTAT*
    TCCAA---CTCTCTGGGGTTCCGG-TGCTAT*
    TCCAAGGTCTCTCTGAGGTTCC----GCTAT*
    TCCAAGGTCTCTCTGTGGTTCCGG-TGCTAT*

![](images/image4.png)

Schematic Layout for Graph Genomes. 

Top: The Five aligned sequences that were used to generate the Graph with color
coded components. Bottom: Schematic showing all information available inside of
a graph genome: SNPs, indels, structural rearrangements, and copy number
variation. The last row of GGTT is colored more darkly because of the two
traversals of the same Component.

    TCCAA---CTCTCTGTGGTTCCGGTTGCAT*
    TCC-AGGTCTCTCTGTGGTTCC----GCATGGT*
    TCCAA---CTCTCTGGGGTTCCGG-TGTATGGT*
    TCC-AGGTCTCTCTGAGGTTCC----GTAT*
    TCC-AGGTCTCTCTGTGGTTCCGG-TGTAT*

![](images/image4.png)

Schematic Layout for Graph Genomes.

Top: The Five aligned sequences that were used to generate the Graph with color
coded components. Bottom: Schematic showing all information available inside of
a graph genome: SNPs, indels, structural rearrangements, and copy number
variation. The last row of GGTT is colored more darkly because of the two
traversals of the same Component.

![](images/image11.png)


Figure: A) Five example sequences in a multiple sequence alignment. Similar
sequences have been colored by hand to indicate rearrangements not shown in a
multiple sequence alignment. B) A Preview of a Pangenome Schematic showing all
the same variation but including the transpositions and duplications.  SNPs,
duplications, and rearrangements in five individuals. Every component reads from
left to right; only follow each Link once.

### Inversion

Inversions are shown as an entire component row colored in red for specific
individuals. Inversions still use Arrival and Departure columns the same but
their sequence is interpreted as the reverse complement of the listed pangenome
sequence. The visualization does not pick which strand to present a set of
nodes, but graph construction should place the majority of individuals on the
plus strand.

    AGTA -----------TAG-CTACG-TAGCAT T-AG AATTA*
    ACTA T-ATT T-AG ATGCTA-CGTAG-CTA*
    AGTA -----------TAG-CTACG-TAGCAT TTAG AATTA*
    ACTA T-ATT T-AG ATGCTA-CGTAG-CTA*
    AGTA -----------TA-ACTAC-ATAGCAT TTAG AATTA*

![](images/image7.png)


Figure: Top: A best effort MSA of the same 5 sequences with two nested
inversions.

MSA’s are not ideal for showing inversions (underlined) and it’s impossible to
use a pure linear ordering to place the flipped pink and yellow sequences in
inverted positions. Bottom: Inversions are red rows in the inverted individuals
that run the length of a Component. 

Insertions can be inverted although the
upstream is still on the left and downstream on the right, the sequence content
is interpreted as reverse complement. The node AATTA would be TAATT in the
inverted individuals. In this example, we show an inversion (TTAG) nested inside
a larger inversion (center 3 Components) in order to show how Schematics handle
complex topology in many individuals.


### Allele Frequency Histogram

To see the proportion of individuals with a variant, enable “Allele Frequency
Histogram”. In this view, each component hides any rows not present in that
component.  This feature causes paths to render in different rows across the
full viewport and is off by default. The height of color edges on each component
represents how many paths the edge has.

![](images/image24.png)

Figure: Allele Histogram on real data from B1phi1 Viral pangenome


### Bin Size as Zoom Level

Because the whole genome is too long to show in one view, modern genome browsers
support zooming in/out. EThe Pangenome Sequence can be longer than the whole
genome sequence as a number of variants embedded in the pangenome graph grows.
Therefore, the existing graph genome browsers have struggled with this issue. We
explicitly define the zoom level as bin width on the pantograph pipeline so that
you can choose bin width arbitrarily on building a pangenome. 

The following two
figures show how the zoom level works. When bin width is 1, all nucleotide
sequences are shown on the top of Pangenome Sequence. You can see the entire
nucleotide sequence, but it usually won’t fit on the screen. Zooming out is done
by selecting a larger bin width. 

For example. the image below is set to 4
nucleotides per column. Nucleotide will not be shown but a wider range of
Pangenome Sequence is visible in the browser. 

If there are links across a
component, component_segmentation bundles all links in the component and moves
them to the start or end of the component. 

Notice that short variants tend to be
compressed as the bin width becomes wider. So, you can focus on larger
rearrangements when you set larger bin width.


![](images/image2.png)

Figure: SARS-CoV-b data with bin width = 1

![](images/image22.png)

Figure: SARS-CoV-b data with bin width = 4


### Example of SARS and SARS-CoV2

So far, we described how insertion, deletion and inversion are shown in the
Pantograph. Now, we move into the real-world example of SARS and SARS-CoV2. The
figure below shows the attempted alignment between SARS and SARS-CoV2. 

This
shows sequenced SARS-CoV2 genomes seem to have longer common sequence since most
paths present on the same component (caveat: one component includes several bins
here), while the upper right and lower left separation indicates very little
overlap between the two types of coronavirus. 

Interestingly, “sars-bat_MG772933”
genome has shared sequences with either SARS-CoV2 or SARS-ExoN1. Pantograph
Browser provides an insight about how genome sequences are shared or divergent
between samples on Pangenome Sequence.

![](images/image19.png)

Very preliminary results on an attempted alignment between SARS and SARS-CoV2.
Dark grey cells represent sequences present at a locus for an individual. The
upper right and lower left separation indicates very little overlap between the
two types of coronavirus. The first component with a bright green Arrival Link
is shared between all SARS-ExoN1 and some SARS-CoV2 strains.

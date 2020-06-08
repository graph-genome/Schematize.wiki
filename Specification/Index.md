<span class="c39 c21">Pantograph: A Scalable Approach to Pangenome Visualization</span> {#h.62wikczc42jp .c7}
=======================================================================================

<span class="c31 c21">COVID-19 Foreword</span> {#h.cpxze7krgdih .c24}
----------------------------------------------

<span>Pantograph as a project started in 2018 as a way to unlock the
next level of population genetics for researchers. Graph Genomes
discussed here are a new way of capturing sequence data designed to fix
problems systemic to the technology that we’ve been using for the past
30 years. For example, reference bias means genetic analysis is more
accurate for Europeans than for Africans </span><span
class="c21 c44">[(Liverpool
2019)](https://www.google.com/url?q=https://paperpile.com/c/GxsSdv/WAaN&sa=D&ust=1591639104557000)</span><span>.
</span><span class="c1">A technical paper on Pantograph was being
written by a team of 10 scientists before COVID-19 hit. </span>

<span class="c1"></span>

<span>Pantograph is extremely relevant to the current pandemic because
the success or failure of our efforts to fight the disease rely upon the
sequence diversity of the virus itself. Tests for infection rely on
knowing the exact sequence being tested. A rearrangement in the order of
genes, even if the content is the same, will return a false negative
test. Second, the vaccine targeting the Spike protein on the outside of
the virus relies on a lack of genetic diversity in the Spike protein
sequence </span><span class="c21 c44">[(“NIH Clinical Trial of
Investigational Vaccine for COVID-19 Begins”
2020)](https://www.google.com/url?q=https://paperpile.com/c/GxsSdv/Yzln&sa=D&ust=1591639104558000)</span><span
class="c1">. If there are any strains with a mutant protein, the vaccine
could be rendered ineffective and the virus would continue to spread.
SARS-CoV-2 is an RNA virus that will likely infect billions of people,
giving it a much higher mutation capability than we’ve previously dealt
with in pandemics. For example, the common cold is so impossible to
eradicate precisely because of the number of people infected and thus
the high number of mutations which exist around the globe. Current
sequencing techniques may be under-representing the full sequence
diversity of the virus because they are reference based. Eliminating
reference bias and enabling species genetic diversity on thousands of
individuals is the core goal of using a graph genome.</span>

<span class="c1"></span>

<span class="c1">Pantograph is a very small piece in a worldwide effort
to eradicate this disease. It is by no means the most important and the
disease will likely end without any involvement on our part. However,
given the scale of the pandemic, even a tiny improvement or speedup can
result in thousands of lives saved. That’s a difference which is worth
investing our resources in. Pantograph will continue to be useful in a
wide range of disease applications after the current crisis is averted,
so that we are never caught unprepared again.</span>

<span class="c31 c21">Abstract</span> {#h.tq0gifctbem1 .c24}
-------------------------------------

<span class="c1">Linear reference genome representations in current use
cannot capture non-reference sequence variation when visualizing
hundreds of individuals. Genome graphs are an attractive solution to
visualize and investigate the whole variation within large sets of
individuals at glance. Structural variants are associated with many
diseases, including childhood cancers and schizophrenia.  In order to
make sequencing data actionable for clinicians, structural variants need
to be put in the larger context of all known genetic variation.
 Understanding genetic variation in plants is equally important for
identifying pest and pathogen resistance and increasing crop yields to
support a growing population.</span>

##### <span class="c43">Visualization</span> {#h.jgljyjlkhxkf .c29}

<span class="c1">Here we present Pangenome Schematics, the first
visualization with the scalability to render graph genomes from
thousands of individuals over gigabase genome sizes with the ability to
show both whole chromosome features as well as zoom into nucleotide
sequence variation.  No tool to date has satisfied all these criteria.
 Scalability is accomplished through graph sorting and binning adjacent
sequences to create shared syntenic blocks called Components.
 Non-linear structural variants can be shared by many individuals as
Links across the pangenome.</span>

<span class="c39 c21">Visualization Tools Introduction</span><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 227.87px; height: 223.67px;">![](images/image12.png)</span> {#h.b3in35ucd0yu .c7}
==========================================================================================================================================================================================================================================================================================================================================

<span>A review of currently available visualization tools shows many
desirable features and a wide range of techniques, however, none of them
can scale to thousands of individuals with gigabase genomes while
maintaining the nonlinear nature of a graph.  The scalability of an
algorithm can be calculated mathematically based on what is being
rendered. In this paper, we focus exclusively on tools that influenced
the design of Pangenome Schematics. For a complete overview of the field
see </span><span class="c21 c44">[(Eizenga and Novak 2020; Yokoyama and
Kasahara
2020)](https://www.google.com/url?q=https://paperpile.com/c/GxsSdv/Qfk7e%2BkVG2T&sa=D&ust=1591639104559000)</span><span
class="c1">. </span>

### <span class="c17">The Matrix and the Tubemap</span> {#h.8zxbnm3a83a .c23}

<span>Previous work on graph genome visualization follows three main
areas.  First, Bandage style visualizations (Fig.) use force directed
layout to show the non-linear graph structure in a freeform space.  Its
strength is aesthetic appeal and clearly communicating components and
topological complexity but annotation and navigation is more challenging
than a linear layout.  See </span><span
class="c27">[Bandage](https://www.google.com/url?q=https://rrwick.github.io/Bandage/&sa=D&ust=1591639104560000)</span><span> and
</span><span class="c27">[Jason Chin’s
Graphviz](https://www.google.com/url?q=https://medium.com/@infoecho/constructing-a-graph-for-genome-comparison-swiftly-d47dcd7eae5d&sa=D&ust=1591639104560000)</span><span
class="c1">.  A major issue with these methods is their runtime
scalability. Force directed layout has quadratic or even cubic costs
with respect to graph size. This makes it impossible to render for large
complex graphs.</span>

<span class="c1"></span>

<span>Second, ODGI uses a rectangular Matrix view where the x-axis are
pangenome coordinates (see Sorting) and the y-axis are individual paths
(</span><span
class="c27">[https://github.com/vgteam/odgi/](https://www.google.com/url?q=https://github.com/vgteam/odgi/&sa=D&ust=1591639104560000)</span><span
class="c1">). The Matrix’s strength is in clarity for showing
presence/absence visualization.  It works at the single nucleotide level
and can extend to the full chromosome level (see Binning), this gives it
many of the scalability properties necessary to render thousands of
paths. ODGI bin has not been designed as an interactive visualization
and nonlinear links are nearly impossible to follow without zooming and
hyperlinks.</span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 65.33px;">![](images/image8.png)</span>

<span class="c1"></span>

<span>Third, Sequence Tubemap visualizes nodes containing sequence and
paths as a colored band which can visit each node </span><span
class="c21 c44">[(Beyer et al.
2019)](https://www.google.com/url?q=https://paperpile.com/c/GxsSdv/5R3XD&sa=D&ust=1591639104561000)</span><span>.
Tubemaps are very clear at communicating rearrangements and people can
follow a single path with very little introduction. However, it suffers
from scalability issues for rendering thousands of individuals. It uses
nodes for both linear SNP differences and non-linear rearrangements,
meaning that as the number of individuals
</span><span>increases</span><span class="c1">, fragmentation and
vertical stacking also increase linearly. For nonlinear ordering, paths
must be rendered above all nodes in between, creating undesirable
pileups. Sequence Tubemap could be made performant by only rendering
Edges: rendering which variants exist in the population without
rendering which individual has each variant. </span>

<span class="c1"></span>

<span class="c1">The efficiency of Sequence Tubemaps is also shown in
genomic rearrangements in humans by MoMI-G (Yokoyama et al. 2019). To
visualize genomic rearrangements in graphs, MoMI-G integrated modified
implementation of Sequence Tubemaps. Pangenome Schematics was inspired
by several ideas in MoMI-G , including the coordinate support for the
reference genome, different proportion mode for large-scale subgraphs,
and markers on distant genomic intervals. Examples of where Sequence
Tubemap scalability breaks down can be seen in Appendix 2.</span>

<span class="c1"> </span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 272.00px;">![](images/image17.png)</span>

<span class="c0">Human HLA regions in 12 individuals. It’s beginning to
get hard to visually track tubes in complex regions with only 12
individuals.</span>

<span class="c39 c21">Methods</span> {#h.v69z09e47p4h .c7}
====================================

<span class="c31 c21">Data Pipeline Implementation</span> {#h.84lkkgyjef4s .c24}
---------------------------------------------------------

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 718.41px; height: 162.67px;">![](images/image14.png)</span>

<span class="c0">This section describes how the tool works and relevant
technical details for implementation.</span>

### <span class="c17">Modules of the Graph Data Pipeline</span> {#h.jc2b5rd5ohk7 .c23}

<span>Pangenome Schematic Browser is based on a pipeline that takes GFA
Graph Genome files as input and provides a JBrowse2 browser as output
(github.com/graph-genome/pipeline). First, </span><span
class="c32">odgi</span><span> is used to read the graph into memory,
sort the nodes, and bin them into a JSON file. The bin size is set by
the user: large bins create small files with more information lost.
These bins are segmented into collinear Components by </span><span
class="c32">component\_segmentation</span><span> (github.com/graph-genome/component\_segmentation).
</span><span class="c32">HaploBlocker</span><span> identifies
recombination breakpoints and sorts rows by haplotypes
(github.com/tpook92/HaploBlocker). These JSON files are read into
</span><span class="c32">Schematize</span><span> and displayed in
JBrowse2 using React components (github.com/graph-genome/Schematize).
The ability to jump to a particular nucleotide index in an individual
uses a microservice built on an </span><span
class="c32">odgi</span><span class="c1"> compressed vector file.</span>

<span class="c1"></span>

<span class="c31 c21">Implementation of Pangenome Schematics (by Josiah)</span> {#h.1qmqi7nvezc3 .c24}
-------------------------------------------------------------------------------

<span class="c1">Our proposed method for visualising pangenomes combines
approaches used in ODGI bin Matrix and Sequence Tubemap and builds upon
them. Our approach is as follows: 1) Use a rectangular MSA to represent
those syntenic blocks present in the population that are not broken by
segregating structural rearrangements, using columns rather than colours
to represent SNPs. 2) Use colorful Links representing structural
rearrangements to join these MSA blocks (Components). 3) Minimise the
number of Links needed using gradient descent to sort the pangenome. 4)
Use color within the MSA to represent copy number variation and
inversions, or alternatively for annotations. 5) Allow users to hide
information they don’t require. 6) Enable zooming from nucleotides, to
gene regions, to whole chromosomes by binning of sequence content. 7)
Cluster related individuals by sorting the rows into haplotypes.</span>

### <span class="c17">Sorting the Graph</span> {#h.g15a8k2aolg0 .c23}

<span>Graph sorting imposes a single linear coordinate system on the
whole graph by determining an order to list Nodes. This is extremely
useful for implementation and navigation. The global coordinates do not
exactly match a reference genome or any other genome. There is a
separate method to convert Path coordinates to global coordinates
elsewhere. Thankfully, the graph genome is already mostly linear. From
an evolutionary standpoint, we start with a single individual with a
linear genome. </span><span>Deletions</span>^<span
id="cmnt_ref1">[[a]](#cmnt1)</span>^<span> and SNPs add more columns to
the matrix, but it is still collinear (syntenic). Inversions and
translocations introduce the first truly non-linear variation. The
</span><span class="c15">Edges </span><span>which mark a graph traversal
along a nonlinear connection are called </span><span
class="c15">Links</span><span>. These Links are a new concept introduced
for Pantograph.</span><span> The region between Links is the syntenic
region shared by all present individuals, called a </span><span
class="c15">Component</span><span>. </span>

<span class="c1"></span>

<span>Finding an ideal sort is a tricky problem addressed by
</span><span class="c44 c55">odgi sort</span><span class="c1">. The goal
is to place all syntenic variant Nodes next to each other, then the rare
few Links will bridge long distances across the pangenome to describe
the unique ordering of each individual genome. A bad sort results in too
many links and chromosomes scrambled together.</span>

### <span class="c17">Binning Nucleotides for Scale</span> {#h.as16dzku1nmx .c23}

<span>In order to be able to visualize the largest variation across a
gigabase genome, some noise reduction is required. Binning makes data
quantities viable for browsing, while zooming in is handled by
decreasing the bin width for greater and greater detail.
</span><span>Given a</span><span> sorted graph, the sequences of each
Node are laid out in order into a </span><span class="c15">Pangenome
Sequence</span><span>. This sequence is meaningless without the graph
since alternative variants are listed in order, rather than taking a
single consensus at each position. The pangenome sequence will be longer
than any </span><span>individual</span><span class="c1"> sequence since
it expands to contain variants and private insertions.  </span>

<span class="c1"></span>

<span>From this pangenome sequence, odgi creates </span><span
class="c15">Bins</span><span class="c1"> of fixed width (e.g. 100bp) by
binning together sets of bin width nucleotides at a time. Crucially,
this means that multiple nodes end up in one bin and one node can be
split across two bins. Bins allow us to describe generalization about a
genomic region across all individuals. A bin can be present or absent in
an individual, making large deletions visible. Bins have a coverage
value and an inversion value that is a floating point, because they are
the sum of many individual nucleotides that may be present, absent, or
inverted. This can all be visualized in a square grid for a quick
overview of a large number of individuals across sequence space of any
size. Notably, this approach differs slightly from gene presence/absence
matrices like PanTetris in that it does not require a gene annotation to
function. With an annotation, the two methods can be combined. Binning
allows us to zoom out in a consistent and performant way.  </span>

### <span class="c17">Pangenome Matrix depiction of Single Nucleotide Variants</span> {#h.fok4swg5ga94 .c23}

<span class="c1">In a typical MSA, SNPs are represented by the presence
of different colours in the same column. In a Pangenome Matrix (Matrix),
each variant has its own column and is shown as either present or absent
in each individual. In this binary representation of the multiple
sequences, SNPs, insertions, and deletions are all represented in the
same way. However, this approach is incapable of depicting nonlinear
structural rearrangements. We therefore break the matrix up into blocks,
called Components, where the ends of each Component correspond to the
break-points for inversions and translocations in the genome.</span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 285.23px; height: 114.33px;">![](images/image13.png)</span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 285.50px; height: 55.78px;">![](images/image25.png)</span>

### <span class="c17">Links to join Components </span> {#h.50fup892knji .c23}

<span>We use colored lines to show structural variations present in the
pangenome. These join different components in different ways for each
individual. We call these lines “Links”. A Link is an alternative Edge
representing a structural rearrangement that shows the order of matrix
components in each individual. Graph Genomes use edges for every kind of
variant \<REF\>. Our Component Segmentation software identifies the rare
few Edges that are nonlinear rearrangements and groups individuals
sharing the same structural rearrangement (</span><span
class="c27">[https://github.com/graph-genome/component\_segmentation](https://www.google.com/url?q=https://github.com/graph-genome/component_segmentation&sa=D&ust=1591639104564000)</span><span
class="c1">). If rearrangements are rare, one Component can contain
thousands of Graph Genome Nodes.  </span>

<span class="c1"></span>

<span class="c1">In order to show clearly which Link applies to which
individual, we introduce “Departure” and “Arrival” columns at the end of
each Component. Links are drawn with an arrow point on the Arrivals
side, and presence/absence of that particular Link is shown in the Link
Column below for each individual. There can be more than one Departure
or Arrival Column at the edges of one component, to show multiple
structural rearrangements at the same break point.</span>

<span class="c1"></span>

<span class="c1"></span>

<span class="c1"></span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 250.00px;">![](images/image27.png)</span>

<span class="c1">The browser has two affordances for following a
particular individual. The user can hover over an individual to
highlight the entire path of that individual. Each Link can be used to
jump the genome browser to the other side of the Link when the
corresponding Component is outside the viewport. </span>

<span class="c1"></span>

<span class="c1">As well as a detailed view where the exact sequence of
every individual can be traced, our approach also offers a more zoomed
out “Structure Variant Only” view, in which individual information is
hidden in favor of showing the frequency of different structural
variants within the pangenome. In this view there are no columns within
Components, and links are given a thickness proportional to the
frequency the rearrangement that they depict.</span>

<span class="c1"></span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 496.50px; height: 169.48px;">![](images/image3.png)</span>

<span class="c35">Structure Variant Only View: Each box is one
Component. Adjacent Components are connected by black Links. Alternative
Links are structural variants shown in various colors. Links can be
decorated with an allele frequency based on the number of individuals
that share the structural variant.</span>

------------------------------------------------------------------------

<span class="c6"></span>

<span class="c22 c15">TCCAA</span><span class="c13">---</span><span
class="c4">CTCTCTG</span><span class="c32 c22 c37">T</span><span
class="c4">GGTTCC</span><span class="c13">GGTT</span><span
class="c9">GCTAT</span><span class="c6">\*</span>

<span class="c22 c15">TCCAA</span><span class="c13">GGT</span><span
class="c4">CTCTCTG</span><span class="c32 c22 c37">T</span><span
class="c4">GGTTCC</span><span class="c13">----</span><span
class="c9">GCTAT</span><span class="c6">\*</span>

<span class="c22 c15">TCCAA</span><span class="c13">--</span><span
class="c13">-</span><span class="c4">CTCTCTG</span><span
class="c32 c22 c37">G</span><span class="c4">GGTTCC</span><span
class="c13">GG-T</span><span class="c9">GCTAT</span><span
class="c6">\*</span>

<span class="c22 c15">TCCAA</span><span class="c13">GGT</span><span
class="c4">CTCTCTG</span><span class="c32 c22 c37">A</span><span
class="c4">GGTTCC</span><span class="c13">----</span><span
class="c9">GCTAT</span><span class="c6">\*</span>

<span class="c22 c15">TCCAA</span><span class="c13">GGT</span><span
class="c4">CTCTCTG</span><span class="c32 c22 c37">T</span><span
class="c4">GGTTCC</span><span class="c13">GG-T</span><span
class="c9">GCTAT</span><span class="c22 c15">\*</span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 190.67px;">![](images/image4.png)</span>

<span class="c0">Schematic Layout for Graph Genomes. Top: The Five
aligned sequences that were used to generate the Graph with color coded
components. Bottom: Schematic showing all information available inside
of a graph genome: SNPs, indels, structural rearrangements, and copy
number variation. The last row of GGTT is colored more darkly because of
the two traversals of the same Component.</span>

<span class="c1"></span>

<span class="c22 c15">TCCAA---</span><span
class="c4">CTCTCTG</span><span class="c32 c22 c37">T</span><span
class="c4">GGTTCC</span><span class="c13">GGTT</span><span
class="c9">G</span><span class="c32 c34 c22">C</span><span
class="c9">AT</span><span class="c6">\*</span>

<span class="c22 c15">TCC-A</span><span class="c13">GGT</span><span
class="c4">CTCTCTG</span><span class="c32 c22 c37">T</span><span
class="c4">GGTTCC</span><span class="c13">----</span><span
class="c9">G</span><span class="c32 c34 c22">C</span><span
class="c9">AT</span><span class="c13">GGT</span><span
class="c6">\*</span>

<span class="c22 c15">TCCAA---</span><span
class="c4">CTCTCTG</span><span class="c32 c22 c37">G</span><span
class="c4">GGTTCC</span><span class="c13">GG-T</span><span
class="c9">G</span><span class="c32 c34 c22">T</span><span
class="c9">AT</span><span class="c13">GGT</span><span
class="c6">\*</span>

<span class="c22 c15">TCC-A</span><span class="c13">GGT</span><span
class="c4">CTCTCTG</span><span class="c32 c22 c37">A</span><span
class="c4">GGTTCC</span><span class="c13">----</span><span
class="c9">G</span><span class="c32 c34 c22">T</span><span
class="c9">AT</span><span class="c6">\*</span>

<span class="c22 c15">TCC-A</span><span class="c13">GGT</span><span
class="c4">CTCTCTG</span><span class="c32 c22 c37">T</span><span
class="c4">GGTTCC</span><span class="c13">GG-T</span><span
class="c9">G</span><span class="c32 c34 c22">T</span><span
class="c9">AT</span><span class="c6">\*</span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 174.67px;">![](images/image11.png)</span>

<span class="c35">Figure: A) Five example sequences in a multiple
sequence alignment. Similar sequences have been colored by hand to
indicate </span><span class="c35">rearrangements not shown</span>^<span
id="cmnt_ref2">[[b]](#cmnt2)</span><span
id="cmnt_ref3">[[c]](#cmnt3)</span><span
id="cmnt_ref4">[[d]](#cmnt4)</span><span
id="cmnt_ref5">[[e]](#cmnt5)</span>^<span class="c35"> in a multiple
sequence alignment. B) A Preview of a Pangenome Schematic showing all
the same variation but including the transpositions and duplications.
 SNPs, duplications, and rearrangements in five individuals.
</span><span class="c32">Every component reads from left to right; only
follow each Link once.  </span>

### <span class="c17">Inversion</span> {#h.mcrkzfi3mb24 .c23}

<span class="c1">Inversions are shown as an entire component row colored
in red for specific individuals. Inversions still use Arrival and
Departure columns the same but their sequence is interpreted as the
reverse complement of the listed pangenome sequence. The visualization
does not pick which strand to present a set of nodes, but graph
construction should place the majority of individuals on the plus
strand.</span>

<span class="c1"></span>

<span class="c22 c15">AGTA -----------</span><span
class="c4">TAG-</span><span class="c4">CTACG</span><span
class="c4">-</span><span class="c4">TAGCAT</span><span
class="c22 c15"> </span><span class="c9">T-AG</span><span
class="c22 c15"> </span><span class="c13">AATTA</span><span
class="c6">\*</span>

<span class="c22 c15">ACTA </span><span
class="c13 c32">T-ATT</span><span class="c22 c15"> </span><span
class="c9">T-AG</span><span class="c22 c15"> </span><span
class="c4 c32">ATGCTA</span><span class="c4 c32">-</span><span
class="c4 c32">CGTAG</span><span class="c4 c32">-CTA</span><span
class="c6">\*</span>

<span class="c22 c15">AGTA ----------</span><span
class="c22 c15">-</span><span class="c4">TAG-CTACG-TAGCAT</span><span
class="c22 c15"> </span><span class="c9">TTAG</span><span
class="c22 c15"> </span><span class="c13">AATTA</span><span
class="c6">\*</span>

<span class="c22 c15">ACTA </span><span
class="c13 c32">T-ATT</span><span class="c22 c15"> </span><span
class="c9">T-AG</span><span class="c22 c15"> </span><span
class="c4 c32">ATGCTA</span><span class="c4 c32">-</span><span
class="c4 c32">CGTAG</span><span class="c4 c32">-CTA</span><span
class="c6">\*</span>

<span class="c22 c15">AGTA ----------</span><span
class="c22 c15">-</span><span class="c4">TA-ACTAC-ATAGCAT</span><span
class="c22 c15"> </span><span class="c9">TTAG</span><span
class="c22 c15"> </span><span class="c13">AATTA</span><span
class="c6">\*</span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 210.67px;">![](images/image7.png)</span>

<span class="c35">Figure: Bottom: Inversions are red rows in the
inverted individuals that run the length of a Component. Insertions can
be inverted although the upstream is still on the left and downstream on
the right, the sequence content is interpreted as reverse complement.
The node AATTA would be TAATT in the inverted individuals. In this
example, we show an inversion (TTAG) nested inside a larger inversion
(center 3 Components) in order to show how Schematics handle complex
topology in many individuals. Top: A best effort MSA of the same 5
sequences.  MSA’s are not ideal for showing inversions (underlined) and
it’s impossible to use a pure linear ordering to place the flipped pink
and yellow sequences in inverted positions in this nested inversion.
 </span>

<span class="c1"></span>

<span class="c1"></span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 338.00px; height: 373.00px;">![](images/image29.png)</span>

<span class="c0">Figure: Real Data from B1phi1 Viral pangenome</span>

<span class="c1"></span>

<span class="c1"></span>

<span class="c1">Bin size as zoom level</span>

<span class="c1">Precomputable, could be static files</span>

<span class="c1">On the long run ideally: dynamic</span>

<span class="c1"></span>

<span>((I place this after visualization because viz is conceptually
possible without binning (1bp bins) but this is a great optimization and
transitions into queries and performance.))</span>

<span class="c31 c21">Annotation</span> {#h.bnzbmhlumpxl .c24}
---------------------------------------

<span class="c1">Annotation can be carried out as either a coloring mode
in every row of the matrix, or a rich graphic rendered by JBrowse2 and
placed in context of the pangenome. The advantage of using JBrowse2 is
that we’ll immediately have the ability to render any kind of
annotation. We do not wish to reimplement the wheel in displaying
different types of annotation: repeats, wiggles, ChIP, etc.</span>

<span class="c1"></span>

<span class="c1">Using coloring mode, each individual can have their own
independent annotation track. By default, all individuals are shown in
the Matrix. Individuals or groups can be toggled off in a control panel.
All annotations will be stretched to the same pangenome coordinate
system, allowing easy comparison. Placing annotation in one row does not
do a good job of showing overlapping annotations. More complex
annotations will need to be shown in a synchronized JBrowse panel.
 </span>

<span class="c1"></span>

<span class="c1"></span>

<span class="c31 c21">Haplotyping</span> {#h.pzvx2zoeg805 .c24}
----------------------------------------

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 512.20px; height: 328.87px;">![](images/image28.png)</span>

<span class="c0">Haploblocker Figure 5: Row sorting is based on
positions 10,000 on the x-axis. Haploblocks appear less coherent towards
the far left and right because the ideal row sort order changes over the
length of the genome.</span>

<span class="c0"></span>

<span>Individuals are row sorted and grouped into haplotypes according
to their local similarity to other individuals. Since haplotype
coherence drops with distance (see above) we’ll need some mechanism for
guiding the users through a row sorting change.  Row rearrangement
should be rare events, not every single component.  The boundary between
two different row orders can be inferred as the edge of a linkage block
and marked on the visualization as high level markup. </span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 718.00px; height: 58.33px;">![](images/image20.png)</span>

<span class="c1"></span>

<span class="c31 c21">RDF</span> {#h.7h122uykcnjf .c24}
--------------------------------

<span class="c1">Now we store the result of component-segmentation on
hand-made JSON format, which often loses annotation of what is stored on
JSON format, e.g. there is no named tuple, which makes it difficult to
reuse our pipeline of segmentation of pangenomic bins in various
applications. The standardization of pangenome format is necessary. RDF
is one of the popular ways in life science to store various formats of
annotations. In general, we can store all data in an RDF store. With the
pangenomic ontology, we can serialize the output of Component
segmentation as a turtle output. The output can be stored on the RDF
endpoint, which can be queried from Schematize. This means, we do not
have to put pre-built JSON format on a public folder, and we can easily
dispatch the input of Schematize.Our ultimate goal is enabling a
federalised query for retrieving subgraphs and annotations on the one
query, which means that we can completely relate topological graph and
annotation graph.</span>

<span class="c1"></span>

<span class="c1"></span>

<span class="c1"></span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 718.41px; height: 669.33px;">![](images/image1.png)</span><span
class="c1"> </span>

<span class="c1"></span>

<span class="c1"></span>

<span>Provided by </span><span
class="c27">[http://www.ldf.fi/service/rdf-grapher](https://www.google.com/url?q=http://www.ldf.fi/service/rdf-grapher&sa=D&ust=1591639104573000)</span><span>.
(I’m not satisfied with this figure; we need another tool to generate a
schema diagram of an RDF turtle.)</span>

<span class="c1"></span>

<span class="c1"></span>

<span class="c39 c21">Results</span> {#h.xhhkzckijy1 .c7}
====================================

<span class="c31 c21">Software Results</span> {#h.qqnfv04z7es6 .c24}
---------------------------------------------

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 718.41px; height: 524.00px;">![](images/image19.png)</span>

<span class="c0">Very preliminary results on an attempted alignment
between SARS and SARS-CoV2. Dark grey cells represent sequences present
at a locus for an individual. The upper right and lower left separation
indicates very little overlap between the two types of coronavirus. The
first component with a bright green Arrival Link is shared between all
SARS-ExoN1 and some SARS-CoV2 strains.</span>

<span class="c1"></span>

### <span class="c17">Haplotyping: Sparse Data is still an issue:</span> {#h.vtgshqb0q55m .c23}

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 630.70px; height: 198.95px;">![](images/image26.png)</span>

<span class="c0">Dense data from Maize SNPs.  This output is
gorgeous.</span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 663.30px; height: 209.70px;">![](images/image21.png)</span>

<span class="c35">Sparse bin data is... much less
informative</span><span class="c1">                </span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 588.89px; height: 143.60px;">![](images/image23.png)</span>

<span class="c0">7 Arabidopsis Individuals: Haplotyping from Graph is
possible, and will work better with more individuals.</span>

<span class="c1"></span>

<span class="c1"></span>

<span class="c21 c39">Tables</span> {#h.o3n7kwj8z3rj .c7}
===================================

------------------------------------------------------------------------

<span class="c1"></span>

<span class="c31 c21">List of Independent Software Projects</span> {#h.dtuntji3t82s .c24}
------------------------------------------------------------------

<span class="c1">Each of these projects adds a complementary piece to
the Graph Genome Browser. They can be developed separately to reduce
communication overhead and increase reusability. The Genome Browser will
work without most of these components, but with reduced
functionality.</span>

<span class="c1"></span>

1.  <span class="c27">[Component
    Segmentation](https://www.google.com/url?q=https://github.com/graph-genome/component_segmentation&sa=D&ust=1591639104575000)</span><span
    class="c1"> - Separating Matrix into Components from ODGI
    output</span>

<!-- -->

1.  <span class="c1">Josiah Seaman, Christian Kubica</span>

<!-- -->

2.  <span class="c1">Semantic Web = Spodgi, SPARQL for Ensembl
    Annotations </span>

<!-- -->

1.  <span class="c1">Jerven, Simon</span>
2.  <span>We need a graph which is annotated in Ensembl -\> BH19 yeast
    .gfa + [</span><span
    class="c27">[link](https://www.google.com/url?q=https://www.ebi.ac.uk/rdf/services/sparql?query%3D%250D%250APREFIX%2Bobo%253A%2B%253Chttp%253A%252F%252Fpurl.obolibrary.org%252Fobo%252F%253E%250D%250APREFIX%2Bskos%253A%253Chttp%253A%252F%252Fwww.w3.org%252F2004%252F02%252Fskos%252Fcore%2523%253E%2B%250D%250A%250D%250ASELECT%2BDISTINCT%2B%253Ftaxon%2B%253FprefLabel%2B%257B%250D%250A%2B%2B%255B%255D%2Bobo%253ARO_0002162%2B%253Ftaxon%2B.%250D%250A%2B%2B%253Ftaxon%2Bskos%253AprefLabel%2B%253FprefLabel%250D%250A%257D%250D%250A%26render%3DHTML%26limit%3D25%26offset%3D0%23loadstar-results-section&sa=D&ust=1591639104576000)</span><span
    class="c1">]</span>
3.  <span class="c1">Ensembl Annotations can be done later in the
    process (optional)</span>
4.  <span>Graph genome can be migrated out of JSON to RDF database
    containing component boundaries, links and, </span><span
    class="c27">[RDF data store](#h.i0hw8u8q4nfv)</span>

<!-- -->

3.  <span class="c27">[Pangenome
    Schematic](https://www.google.com/url?q=https://github.com/graph-genome/Schematize&sa=D&ust=1591639104577000)</span><span
    class="c1"> visualization built in React</span>

<!-- -->

1.  <span class="c1">Josiah Seaman, Toshiyuki, Simon</span>

<!-- -->

4.  <span class="c1">Path Index from ODGI (grab local context of graph,
    jump to region of choice)</span>

<!-- -->

1.  <span class="c1">Simon</span>
2.  <span
    class="c27">[\#29](https://www.google.com/url?q=https://github.com/graph-genome/Schematize/issues/29&sa=D&ust=1591639104577000)</span><span> </span>

<!-- -->

5.  <span class="c1">JBrowse2 Browser framework for navigation, data
    filtering, user access control, rendering metadata, etc.</span>

<!-- -->

1.  <span class="c1">Volunteers Needed, Rob Buels (JBrowse2 team)</span>

<!-- -->

6.  <span
    class="c27">[Sorting](https://www.google.com/url?q=https://github.com/vgteam/odgi/issues/37&sa=D&ust=1591639104578000)</span><span
    class="c1"> the Graph Genome to optimize linear view</span>

<!-- -->

1.  <span class="c1">Erik Garrison, Simon</span>

<!-- -->

7.  <span>Path Sorting into Haplotypes (</span><span
    class="c27">[Haploblocker](https://www.google.com/url?q=https://www.genetics.org/content/212/4/1045&sa=D&ust=1591639104578000)</span><span
    class="c1">)</span>

<!-- -->

1.  <span class="c1">Torsten Pook</span>
2.  <span class="c1">Identifying ideal minimal breakpoints in linkage
    blocks</span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 718.41px; height: 160.00px;">![](images/image10.png)</span>

<span class="c1"></span>

<span class="c31 c21">Grant information</span> {#h.qm5lzk8auw3h .c24}
----------------------------------------------

<span class="c1">Pangenome Schematic design and development research
were funded through the 1001 Genomes project under grant BBSRC
BB/S004661/1.</span>

<span class="c49">NBDC/DBCLS BioHackathon 2019 is supported by the
Integrated Database Project (Ministry of Education, Culture, Sports,
Science and Technology of Japan) and hosted by the National Bioscience
Database Center (NBDC) and the Database Center for Life Science
(DBCLS).</span>

<span class="c1">Computomics GmbH funded a second hackathon to implement
the data pipeline in November 2019.</span>

<span>TY’s work was funded in part by JSPS KAKENHI (grant numbers
</span><span class="c44 c56">16H06279</span><span class="c1"> and
19J21608). HM was supported by AMED under Grant Number
JP19kk0205014.</span>

<span class="c1">\<deNBI\></span>

<span class="c31 c21">Stakeholder Sign off</span> {#h.i6cz9mmti8qs .c24}
-------------------------------------------------

<span class="c15">Erik Garrison: Will this approach scale to the largest
datasets we have?</span>

<span class="c1">“the 1000 Genomes Project dataset contains 88 million
known human variants,which gives a density over the 3 billion base human
genome of about 34 bases per variant,and a comprehensive pangenome graph
with tens to hundreds of millions of elements”</span>

<span class="c1"></span>

<span class="c15">Paul Kersey: Meets</span><span> </span><span
class="c3">1001G Grant Objectives</span>

<span class="c1"></span>

<span class="c15">Computomics - Ted and Joerg</span>

<span class="c1">Diversity of data sources, simplicity of
visualization?</span>

<span class="c1">Jörg: I’d like to add another ‘project’, the
prerequisite to all this for complex (plant) genomes, namely the
generation of vg-formatted graphs. At least that we discuss about this
important step for us.</span>

<span class="c1">I was about to propose point 5. above, I see this as
the major usability function for biologists and for a broad audience to
use. So I would be most interested in this.</span>

<span class="c1">We should also discuss smart graphical possibilities
for annotations and other metadata of the samples</span>

<span>Minor points are representing heterozygosity and polyploidy
(several lines per sample)</span>

<span class="c44 c51"></span>

<span class="c15">Detlef Weigel</span>

<span class="c1">I’m happy with the specifications and signing off on
them!</span>

<span class="c1"></span>

<span class="c39 c21">Appendix for Technical Details and Planned Features</span> {#h.4ifsvps8c9nl .c7}
================================================================================

<span class="c31 c21">Semantic Representation of Knowledge and Genome Graphs</span> {#h.35ve8v2y236j .c24}
-----------------------------------------------------------------------------------

<span>The planned switch to using an RDF triple store for the graph
genome is also easily compatible with a host of other features.  Key
among those is “A System to Link Knowledge Graphs and Genome Graphs”
proposed in (</span><span class="c27">[Ten Community Recommendations for
Genome and Knowledge Graph Infrastructure
Elements](https://www.google.com/url?q=https://docs.google.com/document/d/1upX0m509Wy7AyMvDbif4V3OqZnTwq0mFBiQmVK0GBGk/edit&sa=D&ust=1591639104580000)</span><span
class="c1">)</span>

<span class="c1"></span>

<span>“Knowledge graphs can be represented as </span><span
class="c27">[hyper
graphs](https://www.google.com/url?q=https://en.wikipedia.org/wiki/Hypergraph&sa=D&ust=1591639104581000)</span><span
class="c1"> where nodes represent any kind of assertions (accession
number, date of collection, isolation source, etc.). Different types of
edges can express different relationships between those assertions.
“Genome Edges” represent genomes and include all the assertions that are
true for that genome. “Categorical Edges” allow grouping of nodes by
category, for example grouping all accession numbers in single edge.
“Relationship Edges” describe known relationships between assertions,
for example if a set of SNPs is correlated to a disease. Finally “Query
Edges” are constructed on the fly and represent a subset of assertions
that the user is interested in, for example “all the isolation dates
this year”.</span>

<span class="c1"></span>

<span class="c1">One can therefore construct a genome graph using the
genomes represented by edges that intersect any number of categorical,
relationship, and/or query edges. “</span>

<span class="c21 c31">Density Problem</span> {#h.feuk5zy9379p .c24}
--------------------------------------------

<span>As graphs become more complicated, the number of potential
connections grows exponentially, making the set of actual connections
increasingly sparsely distributed in small clusters. This leads
visualizations to quickly become 99.9% whitespace </span><span
class="c21 c44">[(Henry, Fekete, and McGuffin
2007)](https://www.google.com/url?q=https://paperpile.com/c/GxsSdv/jDBBF&sa=D&ust=1591639104581000)</span><span
class="c1">. In this paper we refer to this as the Density Problem.
Given N nodes and P paths, all possible connections are N\^2. The ODGI
bin Matrix is N \* P area, which is still sparse in the case of large P.
Draft genomes introduce many more paths than whole chromosome
assemblies.  </span>

<span class="c1"></span>

<span class="c1">Pangenome Schematics ameliorate the density issue in
three ways: 1) Space is allocated only for rows which are present in the
current viewport.  2) By selecting the “Vertical Compression” option,
each component hides any rows not present in that component.  This
feature causes paths to render in different rows across the full
viewport and is off by default.  3) The pixel height of each row is
adjustable, making it possible to accommodate \~700 rows in one
view.</span>

### <span class="c17">X-scaling: Proportionate Representation of Variants</span> {#h.u7qait1yey2 .c23}

<span class="c1">Rare variants are a major source of Density Problem
because a 10 bp private insertion in 1 individual out of 1,000 will
create 10 \* 999 = 9990 pixels of white space to accommodate the 10 new
color pixels that must be drawn.  </span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 718.00px; height: 154.00px;">![](images/image9.png)</span>

<span class="c35">Example of Density Problem: Erik Garrison’s ODGI
Matrix using Human Genome data.</span>

<span class="c1"></span>

<span class="c1">This can be fixed with a dynamically scaled x-axis. The
width of each sequence column is proportional to the percentage of the
population which has that variant i.e. the coverage of that column.
 This means that two exclusive columns carrying an allele at 50%
frequency will be 50% + 50% = 100% the width of one column.  A 10 bp
private insertion in 1,000 individuals will be 1/1,000th its expected
width of 1/100th of one highly conserved column.  This will need to be
rendered in vector graphics.  When zoomed in, one logical pixel cell is
multiple screen pixels.  Depending on zoom, some minor alleles will be
invisble (less than one screen pixel). The more common an allele is in a
population the more prominent it will be.</span>

<span class="c31 c21">Zooming to Whole Chromosome using Unrolling</span> {#h.284bhdxgy0zp .c24}
------------------------------------------------------------------------

<span class="c1">Unrolling is an operation where an instruction is
replaced by the output of that instruction.  For example, “It’s a small
world” (repeat five times) could be replaced with “It’s a small world,
It’s a small world, It’s a small world, It’s a small world, It’s a small
world”.  This is our main tool for decreasing topological complexity in
the displayed graph.  The main source of Link complexity originates from
cases where a single component is inserted into many different places.
 We can see each of these pairs of Edges as an instruction “insert X
here” which we can replace with an X column, with appropriate coverage
for each row.</span>

<span class="c1"></span>

<span class="c30">A-BCDCCEFGHI</span>

<span class="c16">AHB-D-CEFG-I</span>

<span class="c1"></span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 470.80px; height: 598.00px;">![](images/image18.png)</span>

<span class="c30">A-B</span><span class="c30 c38">C</span><span
class="c30">D</span><span class="c30 c53">CC</span><span
class="c30">EFG</span><span class="c30 c54">H</span><span
class="c30">I</span>

<span class="c30">A</span><span class="c30 c54">H</span><span
class="c30">B-D-</span><span class="c30 c38">C</span><span
class="c30">EFG-I</span>

<span class="c1">The above figure shows how the same end sequence can be
simplified topologically by unrolling one component into copies at each
site the component occurs.  The Edges are eliminated and the information
migrated to the Matrix while the only information lost is that Copy\#1
and Copy\#2 are related by sequence.  Notice at top H has coverage in
both rows, however at the bottom image, the two copies of H each only
have one cell filled.  The top figure has 7 Components, whereas the
bottom only has 3.  This could be simplified to 1 Component by unrolling
“C” into “CC”.  Since Edges define the boundaries between components,
unrolling eliminates edges and joins components.  Large components are
easy to scale to hundreds of megabases  because they can be treated like
an image and squished along the x-axis (this is called coverage
binning).</span>

<span class="c1"></span>

<span>Unrolling is a type of zoom that reduces complexity.  It is
triggered by a threshold for the size of insert that justifies an Edge.
 Any smaller insert will be unrolled.  The size threshold for unrolling
will be increased as the user zooms out, keeping the number of
components on the screen at a relatively stable number even as the
amount of sequence brought in increases by orders of magnitude.  Since a
set of Link columns is wider than the unrolled insert, there will be
some coordinate jittering and stuttering as we zoom out.  A more serious
concern is that this unrolling modifies the pangenome coordinates frame
that annotations are projected onto.  Meaning that annotations will also
see some reshuffling as the user zooms out.  When coloring cells by
annotation, this shuffling simply reflects the same annotations that
were already present.</span>

<span>Link Column Ordering</span>^<span id="cmnt_ref6">[[f]](#cmnt6)</span>^ {#h.affhxk1gcrr4 .c24}
----------------------------------------------------------------------------

<span class="c1">This section contains design details for developers for
edge cases with Link Columns in Components with multiple traversals.
 First, when interpreting a genome schematic, each Link is only followed
once, otherwise anything with a repeat would be an infinite loop.  Each
component has sequence content in the middle, arrivals (upstream Links)
on the left and departures (downstream Links) on the right.  Inversions
are read in the same direction, left to right but their sequence is
interpreted as the reverse complement of the whole component sequence.
 In order for this to work, inversion must be a criteria for splitting
of a Component.  Nested inversions are possible through the use of
Links. A whole Component Row must be either inverted or not inverted.
 In reality, using binning we get a decimal percentage of inversion per
bin e.g. 0.817 inversion.  This is due to a necessary lack of resolution
when binning over an entire genome.  For our criteria, an entire
component row must be either above 0.5 inversion (colored inverted) or
below 0.5 for the entire length.</span><span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 124.00px; height: 130.00px;">![](images/image30.png)</span>

##### <span class="c43">Link Ordering stacks from Inside Out</span> {#h.8vsibvy6oz2o .c29}

<span class="c1">When constructing a Matrix component, the sequence
content starts in the middle flanked by arrivals on the left and
departures on the right.  Each time a path traverses the component, a
pair of Link Columns is added to the outermost (far left and far right)
of the component.  Traversals read from the inside out.  Following these
rules, a single path that traverses the same edge multiple times would
create multiple Link Columns with redundant Edges of different colors.
 It is likely simpler to 1) reuse the same color and Edge in multiple
Link Columns or 2) collapse all traversals of an Edge into one Link
Column and assign it a copy number in the “coverage” metadata.  Both of
these compressions are lossy for duplications but not rearrangements.
 Which is the best implementation will depend on how repetitive the
input data is.  </span>

<span class="c1"></span>

<span class="c1">In our implementation, we use (1) because counting the
number of active cells in a particular row is their copy number.
 Visually, this means every Link Column is also a histogram of copy
number.  Traversals aren’t ambiguous given a column number when
following a Link (hyperlinked in the browser).  Vertically, this has the
same scalability as option (2) for the same reasons that Edge
visualization is better than Sequence Tubemap’s vertical Path
stacking.</span>

##### <span class="c43">Incompatible Link Column Orderings</span> {#h.xybba3bt3zqr .c29}

<span class="c1">A Link and Link Column is created when the first path
traverses that Edge.  Subsequent Paths that traverse the same Edge will
reuse the same column whose column order was determined by the first
Path.  It is conceivable that this will create cases where the
interpretation will put the traversal of paths in the wrong order. This
is a consequence of the lossy compression in favor of scalability. The
intention is that the majority of cases are lossless, but there will
always be some ambiguous cases when reusing the same visual
space.</span><span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 230.70px; height: 182.93px;">![](images/image6.png)</span>

##### <span class="c43">Ambiguous Variation in Copies</span> {#h.15m2cnx38dls .c29}

<span class="c1">The most prominent case of lossy compression is
sequence variation within a repeat.  Consider the last row in the figure
on the right.  The last individual has two traversals of the GGTT node.
 We can see that in one case the sequence reads GGT and the other reads
GGTT, but we will not be able to tell which is which from the
visualization. There was no apparent solution to this ambiguity that
does not sacrifice scalability.  Mouseover components will need to cover
these shortcomings.</span>

<span class="c1"></span>

<span>\
</span>

------------------------------------------------------------------------

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 98.20px; height: 110.00px;">![](images/image31.png)</span>

##### <span class="c43">The Implied Adjacent Column</span> {#h.goebwipy4i7q .c29}

<span class="c1">There is actually one more Link Column implied than
what is generally shown.  All Components are sorted to maximize
adjacency to their neighboring Component. Ideally, the most common Link
is the charcoal colored Adjacent Link between components.  In the
typical case, there is a single Adjacent Link Column that is shared
between the two adjacent Components. When one path has more than one
traversal of the same two components, additional Adjacent Columns have
to be added to reflect the increased copy number.  </span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 375.70px; height: 170.32px;">![](images/image16.png)</span>

<span class="c1">When an individual path does not use the Adjacent Link,
then the row coloring is left blank.  This coloring logic allows for
multiple traversals of the Adjacent Column and upholds the pattern that
the number of filled cells in the row is the number of total traversals
of the Component for that path.  </span>

<span class="c1"></span>

<span class="c1"></span>

<span class="c39 c21">COVID19 Thoughts</span> {#h.6wngi3qle2op .c7}
=============================================

<span>((Copied from manuscript))</span>

<span class="c15">Foundational Facts:</span>

<span class="c1"> We need to know more before we can choose the right
path.  Ben: There are a lot of people working on making primers better
and vaccines!  Getting plugged in with other people. Find a consortium.
Otherwise, it’s just adding to the noise.</span>

1.  <span class="c1">Sequence Diversity: of various strains: find areas
    that are conserved across all.  </span>

<!-- -->

1.  <span class="c1">How common are SNPs in the Pangenome?  </span>
2.  <span class="c1">1/100 or 1/1000 per year per site, almost all
    transmissions result in mutation. 300, 1kbp, 3kbp primer spacing.
    Strong evolutionary constraint. Proofreading, access to high
    mutation rates if allowed. HVR Hyper variable region (dark matter
    reads) - assemble graph from nanopore reads? SVs do exist, we have
    little raw seq data. SRA handful. Is the ref still capturing
    everything?  Need more de novo assemblies.  Why would you not align
    to graph? </span>
3.  <span class="c1">US strain initial branch is defined by 2 SNPs, not
    a lot of variation</span>
4.  <span class="c1">TODO: Find out more about existing COVID19 MSA and
    annotation</span>
5.  <span class="c1">Fact: test is only 85% sensitive. False negative
    tests might due to seq diversity.</span>

<!-- -->

2.  <span class="c1">Is the vaccine using one or multiple antigen
    targets?</span>

<!-- -->

1.  <span class="c1">TODO: Don’t know.</span>
2.  <span class="c1">This is what vaccine people do: let us help.</span>

<!-- -->

3.  <span class="c1">How many SARS and MERS genome assemblies are there?
     Needed for cross-species graph</span>
4.  <span class="c1">Is there a live updating MSA with Annotations
    aggregated from multiple sources?</span>

<!-- -->

1.  <span class="c1">“Tablet” microbio research. Live view of
    annotations?</span>

<span class="c1"></span>

<span class="c31 c21">Projects and Ways to Contribute</span> {#h.gd1wv5947c5h .c24}
------------------------------------------------------------

-   <span class="c1">PCR Primers for Tests</span>

<!-- -->

-   <span class="c1">Primers need to be pointing toward each other,
    meaning no intervening structural arrangements</span>

<!-- -->

-   <span class="c1">Will MSA show this?  Not fully if rearranged to
    another area.</span>

<!-- -->

-   <span class="c1">Pairwise alignment to target reference Primer areas
    seems sufficient to test for this, however that won’t immediately
    show SVs especially ones in the intervening target sequence.</span>

<!-- -->

-   <span class="c15">Vaccine Robustness Testing</span><span
    class="c1">:</span>

<!-- -->

-   <span class="c1">What can we do to help enable the development of a
    vaccine to be distributed to the population?  </span>
-   <span class="c27">[Imperial College Simulations and this
    thread](https://www.google.com/url?q=https://twitter.com/jeremycyoung/status/1239975682643357696&sa=D&ust=1591639104587000)</span><span
    class="c1"> make it look like only a vaccine will solve this
    problem.  It will just take way too long (years) to develop herd
    immunity through mitigating the number of active cases.</span>

<!-- -->

-   <span class="c15">Comparative Corona virus Graph Genome </span><span
    class="c1">- Ben</span>

<!-- -->

-   <span class="c1">Identify structures in common with highly
    pathogenic genomes</span>
-   <span class="c1">A new one will crop up in 5 years</span>
-   <span class="c1">Median age of death: 80 years</span>
-   <span class="c1">Project: HLA types in Human ⇒ corona mortality and
    infection</span>
-   <span class="c1">If there’s a COVID19 strain that looks more like
    MERS, that’s dangerous</span>

<!-- -->

-   <span class="c1">Eric: MERS is too far away.  We’d need to switch to
    protein sequences.</span>

<!-- -->

-   <span class="c1">SARS (not COVID): The fatality ratio is less than
    1% for people younger than 25, 6% for those aged 25 to 44, 15% for
    those aged 45 to 64, and more than 50% for people 65 or
    older.</span>

<!-- -->

-   <span class="c1">Epidemiology tracking with strains by grouping most
    related sequences together</span>

<!-- -->

-   <span class="c1">On the surface, this MSA should do fine at this.
     You may have a single diagnostic SNP for a strain source.  Depends
    on how much diversity exists.</span>
-   <span class="c1">HaploBlocker planned features are in this zone, but
    not done yet</span>
-   <span class="c1">The whole subject may be too after the fact.  Virus
    is everywhere except South America. Does the infection vector still
    matter at all?</span>
-   <span class="c1">Different strains may have different triage
    priorities for sickbeds</span>
-   <span class="c1">Identifying the most dangerous strains.  We can
    annotate in Graphs better than MSA.</span>

<!-- -->

-   <span class="c1">Data Accessibility</span>

<!-- -->

-   <span class="c1">Looks like it should be well covered by other
    people at Hackathon</span>
-   <span class="c1">We rely on this to create a full Graph
    Genome</span>
-   <span class="c1">Is a graph genome in any way more user friendly?
     Probably not since people are likely to be unfamiliar with them.
     </span>

<!-- -->

-   <span class="c1">I doubt we can win in user friendliness over
    browsers in development for 20 years.</span>

<!-- -->

-   <span class="c15">Idea</span><span>: We can set up public servers
    running </span><span class="c15">Pangenome Schematics </span><span
    class="c1">serving the latest Graph Genome</span>

<!-- -->

-   <span class="c1">If traffic becomes an issue, we post Docker
    container on GitHub for people to spin up their own.  GitHub
    certainly has the distribution capacity to do this.</span>

<!-- -->

-   <span class="c1">Collaboration Logistics: Assuming we want to do a
    development Hackathon, who do we recruit and what do we assign them
    to do?</span>

<!-- -->

-   <span>Javascript developers: there are a lot of these, </span><span
    class="c15">they don’t need bioinfo experience</span><span
    class="c1">.  Our team is not particularly strong here
    anyways</span>

<!-- -->

-   <span class="c27">[JBrowse2
    integration](https://www.google.com/url?q=https://github.com/graph-genome/jbrowse-components&sa=D&ust=1591639104589000)</span>
-   <span class="c1">Annotation rendering</span>
-   <span class="c1">Path position input widget</span>
-   <span class="c1">Zooming between bin sizes</span>

<!-- -->

-   <span class="c1">General Devops: </span>

<!-- -->

-   <span>Easier installation process for our </span><span
    class="c27">[pipeline](https://www.google.com/url?q=https://github.com/graph-genome/pipeline&sa=D&ust=1591639104590000)</span>
-   <span class="c1">Public cloud server setup and hosting</span>

<!-- -->

-   <span class="c1">Bioinformatics Logistics: background knowledge
    required</span>

<!-- -->

-   <span class="c1">Generate alignments and Graph Genome</span>
-   <span class="c15">Annotations:</span><span class="c1"> Start
    annotating the pangenome with up to date COVID19 knowledge</span>

<!-- -->

-   <span class="c3">Tips for Integrating Metadata into Genome Graphs
    and hosting all that:</span>

<!-- -->

-   <span
    class="c27 c15">[https://docs.google.com/document/d/1upX0m509Wy7AyMvDbif4V3OqZnTwq0mFBiQmVK0GBGk/edit?usp=sharing](https://www.google.com/url?q=https://docs.google.com/document/d/1upX0m509Wy7AyMvDbif4V3OqZnTwq0mFBiQmVK0GBGk/edit?usp%3Dsharing&sa=D&ust=1591639104591000)</span>

<!-- -->

-   <span class="c3">Please feel free to contribute.  </span>

<span class="c31 c21">Action Items</span> {#h.sk3y0nusxw2i .c24}
-----------------------------------------

1.  <span class="c1">Status email to current authors: permission for
    bioRxiv and recruiting developers</span>
2.  <span class="c1">Public Face: website and Software Documentation
    document </span>

<!-- -->

1.  <span class="c1">Scrape out uncompleted sections to create minimal
    paper version (MVP)</span>
2.  <span class="c1">DOI and be citable, link to GitHub team
    (Zenodo)</span>

<!-- -->

3.  <span class="c1">GitHub web hosting</span>

<!-- -->

1.  <span class="c1">Post paper on BioRxiv to be referenced on Twitter
    and for collab documentation</span>

<!-- -->

4.  <span class="c1">Survey authors who have time: graph construction,
    bio application</span>

<!-- -->

1.  <span class="c1">Developers are likely to be mostly outside our
    author’s list</span>

<!-- -->

5.  <span class="c1">Flesh out Issues on Github into milestones, much
    better documentation</span>
6.  <span class="c1">Announce call for developers</span>
7.  <span class="c1">Organize Pangenome Schematics Hackathon</span>

<!-- -->

1.  <span class="c1">COVID19 Graph Construction</span>
2.  <span class="c1">Public Server logistics for Schematize</span>
3.  <span class="c1">Develop Features</span>
4.  <span class="c1">Hackathon release to the Public</span>
5.  <span class="c1">Continue development</span>

<!-- -->

8.  <span class="c1">Add new content and features to the paper</span>
9.  <span>Update bioRxiv version</span>

<span class="c21">[Beyer, Wolfgang, Adam M. Novak, Glenn Hickey, Jeffrey
Chan, Vanessa Tan, Benedict Paten, and Daniel R. Zerbino. 2019.
“Sequence Tube Maps: Making Graph Genomes Intuitive to
Commuters.”](https://www.google.com/url?q=http://paperpile.com/b/GxsSdv/5R3XD&sa=D&ust=1591639104594000)</span><span
class="c21 c35">[Bioinformatics](https://www.google.com/url?q=http://paperpile.com/b/GxsSdv/5R3XD&sa=D&ust=1591639104594000)</span><span
class="c21">[ 35 (24):
5318–20.](https://www.google.com/url?q=http://paperpile.com/b/GxsSdv/5R3XD&sa=D&ust=1591639104594000)</span>

<span class="c21">[Eizenga, Jordan, and Adam M. Novak. 2020. “Precision
Pangenomics.”](https://www.google.com/url?q=http://paperpile.com/b/GxsSdv/Qfk7e&sa=D&ust=1591639104594000)</span><span
class="c21 c35">[Annual Reviews in Genomics and Human
Genetics](https://www.google.com/url?q=http://paperpile.com/b/GxsSdv/Qfk7e&sa=D&ust=1591639104594000)</span><span
class="c21">[.](https://www.google.com/url?q=http://paperpile.com/b/GxsSdv/Qfk7e&sa=D&ust=1591639104595000)</span>

<span class="c21">[Henry, Nathalie, Jean-Daniel Fekete, and Michael J.
McGuffin. 2007. “NodeTrix: A Hybrid Visualization of Social
Networks.”](https://www.google.com/url?q=http://paperpile.com/b/GxsSdv/jDBBF&sa=D&ust=1591639104595000)</span><span
class="c21 c35">[IEEE Transactions on Visualization and Computer
Graphics](https://www.google.com/url?q=http://paperpile.com/b/GxsSdv/jDBBF&sa=D&ust=1591639104595000)</span><span
class="c21">[ 13 (6):
1302–9.](https://www.google.com/url?q=http://paperpile.com/b/GxsSdv/jDBBF&sa=D&ust=1591639104595000)</span>

<span class="c21">[Liverpool, Layal. 2019. “Genetic Studies Have Missed
Important Gene Variants in African
People.”](https://www.google.com/url?q=http://paperpile.com/b/GxsSdv/WAaN&sa=D&ust=1591639104596000)</span><span
class="c21 c35">[New
Scientist](https://www.google.com/url?q=http://paperpile.com/b/GxsSdv/WAaN&sa=D&ust=1591639104596000)</span><span
class="c21">[, October 31,
2019.](https://www.google.com/url?q=http://paperpile.com/b/GxsSdv/WAaN&sa=D&ust=1591639104596000)</span><span
class="c21">[https://www.newscientist.com/article/2221957-genetic-studies-have-missed-important-gene-variants-in-african-people/](https://www.google.com/url?q=https://www.newscientist.com/article/2221957-genetic-studies-have-missed-important-gene-variants-in-african-people/&sa=D&ust=1591639104596000)</span><span
class="c21">[.](https://www.google.com/url?q=http://paperpile.com/b/GxsSdv/WAaN&sa=D&ust=1591639104596000)</span>

<span class="c21">[“NIH Clinical Trial of Investigational Vaccine for
COVID-19 Begins.” 2020. National Institutes of Health (NIH). March 16,
2020.](https://www.google.com/url?q=http://paperpile.com/b/GxsSdv/Yzln&sa=D&ust=1591639104597000)</span><span
class="c21">[https://www.nih.gov/news-events/news-releases/nih-clinical-trial-investigational-vaccine-covid-19-begins](https://www.google.com/url?q=https://www.nih.gov/news-events/news-releases/nih-clinical-trial-investigational-vaccine-covid-19-begins&sa=D&ust=1591639104597000)</span><span
class="c21">[.](https://www.google.com/url?q=http://paperpile.com/b/GxsSdv/Yzln&sa=D&ust=1591639104597000)</span>

<span class="c21">[Yokoyama, Toshiyuki T., and Masahiro Kasahara. 2020.
“Visualization Tools for Human Structural Variations Identified by
Whole-Genome
Sequencing.”](https://www.google.com/url?q=http://paperpile.com/b/GxsSdv/kVG2T&sa=D&ust=1591639104597000)</span><span
class="c21 c35">[Journal of Human
Genetics](https://www.google.com/url?q=http://paperpile.com/b/GxsSdv/kVG2T&sa=D&ust=1591639104597000)</span><span
class="c21">[ 65 (1):
49–60.](https://www.google.com/url?q=http://paperpile.com/b/GxsSdv/kVG2T&sa=D&ust=1591639104597000)</span>

<span class="c1"></span>

<span class="c1"></span>

<span class="c1"></span>

<span>Tutorial: Getting Started Using Pantograph</span>^<span id="cmnt_ref7">[[g]](#cmnt7)</span><span id="cmnt_ref8">[[h]](#cmnt8)</span><span id="cmnt_ref9">[[i]](#cmnt9)</span>^ {#h.gfoe51v9q6qs .c57}
====================================================================================================================================================================================

<span class="c1">Welcome to Pantograph Genome Browser.  </span>

### <span class="c17">Quick Start</span> {#h.cxp8x766vjqu .c23}

<span class="c1">If you already have familiarity with graph genomes,
there’s just \*\*\* things you need to know to interpret a Pantograph
visualization. If there are unfamiliar terms, keep reading for a more
detailed explanation. </span>

1.  <span class="c1">The graph nodes containing sequence are sorted left
    to right in their rough linear order. Alternative nodes are placed
    next to their upstream nodes.</span>
2.  <span class="c1">Deletions / insertions appear as columns that are
    blank in some individuals</span>
3.  <span class="c1">SNPs appear as a mostly blank column where
    individuals with the SNP have a cell filled in for the alternative
    allele.</span>
4.  <span class="c1"></span>

<span class="c1"></span>

### <span class="c17">Introduction</span> {#h.wwp18p1e3v7m .c23}

<span class="c1">This tool was designed to overcome several limitations
of existing techniques in order to communicate more information about
the biological reality of genetic diversity.  Pantograph’s main goals
are 1) Show any combination of genome rearrangements between individuals
2) show all sequence diversity in a reference-free global view. The left
to right x-axis of the browser is not a single reference genome
nucleotide position, but instead a pangenome union of all genetic
diversity within the species. You’ll be able to see the sequences of
specific individuals placed in the larger context of total genetic
diversity.  At the end of this tutorial you should be able to browse a
pangenome and translate what you see into biological insights.</span>

<span class="c1"></span>

### <span class="c17">An Introduction to Pangenome Graphs</span> {#h.1g0wv5cg4lm8 .c23}

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 718.41px; height: 404.00px;">![](images/image15.png)</span>

<span>Pangenome Sequence</span><span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 718.41px; height: 404.00px;">![](images/image5.png)</span>

### <span class="c17">Pangenome Matrix depiction of Single Nucleotide Variants</span> {#h.ld1jro4dszb1 .c23}

<span>Let’s start with the familiar territory of </span><span
class="c27">[Multiple Sequence
Alignments](https://www.google.com/url?q=https://www.ebi.ac.uk/Tools/msa/&sa=D&ust=1591639104600000)</span><span
class="c1"> (MSA). An MSA shows many individual sequences together by
inserting gaps in Individual A at the position where Individual B has
extra sequence. This means that each column of an MSA shows one
homologous base across all individuals. Of course, homology is inferred,
not known. We tweak this concept by introducing a new column for every
observed variant.</span>

<span class="c1"></span>

<span>In a Pangenome Matrix (Matrix), each variant has its own column
and is shown as either present or absent in each individual. In this
representation of the multiple sequences, SNPs, insertions, and
deletions are all represented in the same way. This allows you to read
off the sequence of any individual by reading the top “</span><span
class="c35">Pangenome</span><span> </span><span
class="c35">Sequence</span><span class="c1">” and skipping nucleotides
that are not present for that individual. </span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 285.23px; height: 114.33px;">![](images/image13.png)</span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 285.50px; height: 55.78px;">![](images/image25.png)</span>

### <span class="c17">Links to join Components </span> {#h.f2ffusg7fxt5 .c23}

<span>The Matrix is incapable of depicting nonlinear structural
rearrangements. We therefore break the matrix up into blocks, called
Components, where the ends of each Component correspond to the
break-points for inversions and translocations in the genome.  We use
colored lines to show structural variations present in the pangenome.
These join different components in different ways for each individual.
We call these lines “Links”. A Link is an alternative Edge representing
a structural rearrangement that shows the order of matrix components in
each individual. </span><span class="c46">(Graph Genomes use edges for
every kind of variant. Our Component Segmentation software identifies
the rare few Edges that are nonlinear rearrangements and groups
individuals sharing the same structural rearrangement (</span><span
class="c32 c46">[https://github.com/graph-genome/component\_segmentation](https://www.google.com/url?q=https://github.com/graph-genome/component_segmentation&sa=D&ust=1591639104601000)</span><span
class="c41">). If rearrangements are rare, one Component can contain
thousands of Graph Genome Nodes.)</span>

<span class="c1"></span>

<span>In order to clearly show which Link applies to which individual,
we introduce </span><span>“Departure” and “Arrival”</span>^<span
id="cmnt_ref10">[[j]](#cmnt10)</span>^<span class="c1"> columns at the
end of each Component. Links are drawn with an arrow point on the
Arrivals side, and presence / absence of that particular Link is shown
in the Link Column below for each individual. There can be more than one
Departure or Arrival Column at the edges of one component, to show
multiple structural rearrangements at the same break point. The rule for
reading multiple Links is that each individual will only follow each
Link at most once.</span>

<span class="c1"></span>

<span class="c1"></span>

<span class="c1"></span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 250.00px;">![](images/image27.png)</span>^<span
id="cmnt_ref11">[[k]](#cmnt11)</span>^

<span class="c0">Structure Variant Only View: Each box is one Component.
Adjacent Components are connected by black Links. Alternative Links are
structural variants shown in various colors. Links can be decorated with
an allele frequency based on the number of individuals that share the
structural variant.</span>

<span class="c0"></span>

<span>The Matrix containing sequence can be hidden using
</span><span>“Show Rearrangements Only” view, in which sequence
information is hidden in favor of showing the frequency of different
structural variants within the pangenome. The browser has two
affordances for following a particular individual. The user can hover
over an individual to highlight the entire path of that individual.
Links show non-linear connections between two components. Sometimes the
end of the Link corresponds to a component outside the viewport.
Clicking on a Link can be used to jump the genome browser to the
</span><span>other side of the Link </span>^<span
id="cmnt_ref12">[[l]](#cmnt12)</span>^<span class="c1">when the
corresponding Component is outside the viewport. </span>

<span class="c1"></span>

------------------------------------------------------------------------

<span class="c6"></span>

<span class="c22 c15">TCCAA</span><span class="c13">---</span><span
class="c4">CTCTCTG</span><span class="c32 c22 c37">T</span><span
class="c4">GGTTCC</span><span class="c13">GGTT</span><span
class="c9">GCTAT</span><span class="c6">\*</span>

<span class="c22 c15">TCCAA</span><span class="c13">GGT</span><span
class="c4">CTCTCTG</span><span class="c32 c22 c37">T</span><span
class="c4">GGTTCC</span><span class="c13">----</span><span
class="c9">GCTAT</span><span class="c6">\*</span>

<span class="c22 c15">TCCAA</span><span class="c13">--</span><span
class="c13">-</span><span class="c4">CTCTCTG</span><span
class="c32 c22 c37">G</span><span class="c4">GGTTCC</span><span
class="c13">GG-T</span><span class="c9">GCTAT</span><span
class="c6">\*</span>

<span class="c22 c15">TCCAA</span><span class="c13">GGT</span><span
class="c4">CTCTCTG</span><span class="c32 c22 c37">A</span><span
class="c4">GGTTCC</span><span class="c13">----</span><span
class="c9">GCTAT</span><span class="c6">\*</span>

<span class="c22 c15">TCCAA</span><span class="c13">GGT</span><span
class="c4">CTCTCTG</span><span class="c32 c22 c37">T</span><span
class="c4">GGTTCC</span><span class="c13">GG-T</span><span
class="c9">GCTAT</span><span class="c22 c15">\*</span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 190.67px;">![](images/image4.png)</span>^<span
id="cmnt_ref13">[[m]](#cmnt13)</span>^

<span class="c0">Schematic Layout for Graph Genomes. Top: The Five
aligned sequences that were used to generate the Graph with color coded
components. Bottom: Schematic showing all information available inside
of a graph genome: SNPs, indels, structural rearrangements, and copy
number variation. The last row of GGTT is colored more darkly because of
the two traversals of the same Component.</span>

<span class="c1"></span>

<span class="c22 c15">TCCAA---</span><span
class="c4">CTCTCTG</span><span class="c32 c22 c37">T</span><span
class="c4">GGTTCC</span><span class="c13">GGTT</span><span
class="c9">G</span><span class="c32 c34 c22">C</span><span
class="c9">AT</span><span class="c6">\*</span>

<span class="c22 c15">TCC-A</span><span class="c13">GGT</span><span
class="c4">CTCTCTG</span><span class="c32 c22 c37">T</span><span
class="c4">GGTTCC</span><span class="c13">----</span><span
class="c9">G</span><span class="c32 c34 c22">C</span><span
class="c9">AT</span><span class="c13">GGT</span><span
class="c6">\*</span>

<span class="c22 c15">TCCAA---</span><span
class="c4">CTCTCTG</span><span class="c32 c22 c37">G</span><span
class="c4">GGTTCC</span><span class="c13">GG-T</span><span
class="c9">G</span><span class="c32 c34 c22">T</span><span
class="c9">AT</span><span class="c13">GGT</span><span
class="c6">\*</span>

<span class="c22 c15">TCC-A</span><span class="c13">GGT</span><span
class="c4">CTCTCTG</span><span class="c32 c22 c37">A</span><span
class="c4">GGTTCC</span><span class="c13">----</span><span
class="c9">G</span><span class="c32 c34 c22">T</span><span
class="c9">AT</span><span class="c6">\*</span>

<span class="c22 c15">TCC-A</span><span class="c13">GGT</span><span
class="c4">CTCTCTG</span><span class="c32 c22 c37">T</span><span
class="c4">GGTTCC</span><span class="c13">GG-T</span><span
class="c9">G</span><span class="c32 c22 c34">T</span><span
class="c9">AT</span><span class="c6">\*</span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 174.67px;">![](images/image11.png)</span>

<span class="c35">Figure: A) Five example sequences in a multiple
sequence alignment. Similar sequences have been colored by hand to
indicate </span><span class="c35">rearrangements not shown</span>^<span
id="cmnt_ref14">[[n]](#cmnt14)</span><span
id="cmnt_ref15">[[o]](#cmnt15)</span><span
id="cmnt_ref16">[[p]](#cmnt16)</span><span
id="cmnt_ref17">[[q]](#cmnt17)</span>^<span class="c35"> in a multiple
sequence alignment. B) A Preview of a Pangenome Schematic showing all
the same variation but including the transpositions and duplications.
 SNPs, duplications, and rearrangements in five individuals.
</span><span class="c32">Every component reads from left to right; only
follow each Link once.  </span>

### <span class="c17">Inversion</span> {#h.2axt6ki06g61 .c23}

<span class="c1">Inversions are shown as an entire component row colored
in red for specific individuals. Inversions still use Arrival and
Departure columns the same but their sequence is interpreted as the
reverse complement of the listed pangenome sequence. The visualization
does not pick which strand to present a set of nodes, but graph
construction should place the majority of individuals on the plus
strand.</span>

<span class="c1"></span>

<span class="c22 c15">AGTA -----------</span><span
class="c4">TAG-</span><span class="c4">CTACG</span><span
class="c4">-</span><span class="c4">TAGCAT</span><span
class="c22 c15"> </span><span class="c9">T-AG</span><span
class="c22 c15"> </span><span class="c13">AATTA</span><span
class="c6">\*</span>

<span class="c15 c22">ACTA </span><span
class="c13 c32">T-ATT</span><span class="c22 c15"> </span><span
class="c9">T-AG</span><span class="c22 c15"> </span><span
class="c4 c32">ATGCTA</span><span class="c4 c32">-</span><span
class="c4 c32">CGTAG</span><span class="c4 c32">-CTA</span><span
class="c6">\*</span>

<span class="c22 c15">AGTA ----------</span><span
class="c22 c15">-</span><span class="c4">TAG-CTACG-TAGCAT</span><span
class="c22 c15"> </span><span class="c9">TTAG</span><span
class="c22 c15"> </span><span class="c13">AATTA</span><span
class="c6">\*</span>

<span class="c22 c15">ACTA </span><span
class="c13 c32">T-ATT</span><span class="c22 c15"> </span><span
class="c9">T-AG</span><span class="c22 c15"> </span><span
class="c4 c32">ATGCTA</span><span class="c4 c32">-</span><span
class="c4 c32">CGTAG</span><span class="c4 c32">-CTA</span><span
class="c6">\*</span>

<span class="c22 c15">AGTA ----------</span><span
class="c22 c15">-</span><span class="c4">TA-ACTAC-ATAGCAT</span><span
class="c22 c15"> </span><span class="c9">TTAG</span><span
class="c22 c15"> </span><span class="c13">AATTA</span><span
class="c6">\*</span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 210.67px;">![](images/image7.png)</span>

<span class="c35">Figure: Top: A best effort MSA of the same 5 sequences
with two nested inversions.  MSA’s are not ideal for showing inversions
(underlined) and it’s impossible to use a pure linear ordering to place
the flipped pink and yellow sequences in inverted positions. Bottom:
Inversions are red rows in the inverted individuals that run the length
of a Component. Insertions can be inverted although the upstream is
still on the left and downstream on the right, the sequence content is
interpreted as reverse complement. The node AATTA would be TAATT in the
inverted individuals. In this example, we show an inversion (TTAG)
nested inside a larger inversion (center 3 Components) in order to show
how Schematics handle complex topology in many individuals.  </span>

<span class="c0"></span>

<span class="c1"></span>

### <span class="c17">Allele Frequency Histogram</span> {#h.tn769zovmtrj .c23}

<span class="c1">To see the proportion of individuals with a variant,
enable “Allele Frequency Histogram”. In this view, each component hides
any rows not present in that component.  This feature causes paths to
render in different rows across the full viewport and is off by default.
The height of color edges on each component represents how many paths
the edge has.</span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 718.41px; height: 138.67px;">![](images/image24.png)</span>

<span class="c0">Figure: Allele Histogram on real data from B1phi1 Viral
pangenome</span>

### <span class="c17">Bin Size as Zoom Level</span> {#h.cms6z782tzfn .c23}

<span>Because the whole genome is too long to show in one view, modern
genome browsers support zooming in/out. </span><span>The
</span><span>Pangenome Sequence can be longer than the whole genome
sequence as a number of variants embedded in the pangenome graph grows.
Therefore, the e</span><span>xisting graph genome browsers have
struggled with this issue. We explicitly define the zoom level as bin
width on the pantograph pipeline so that you can choose bin width
arbitrarily on building a pangenome. The following two figures show how
the zoom level works. When bin width is 1, all nucleotide sequences are
shown on the top of Pangenome Sequence. You can see the entire
nucleotide sequence, but it usually won’t fit on the screen. Zooming out
is done by selecting a larger bin width. For example. the image below is
set to 4 nucleotides per column. Nucleotide will not be shown but a
wider range of Pangenome Sequence is visible in the browser. If there
are links across a component, component\_segmentation bundles all links
in the component and moves them to the start or end of the component.
Notice that short variants tend to be compressed as the bin width
becomes wider. So, you can focus on larger rearrangements when you set
larger bin width. </span>

<span class="c1"></span>

<span class="c1"></span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 718.00px; height: 291.20px;">![](images/image2.png)</span>

<span class="c0">Figure: SARS-CoV-b data with bin width = 1</span>

<span class="c1"></span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 718.00px; height: 294.20px;">![](images/image22.png)</span>

<span class="c0">Figure: SARS-CoV-b data with bin width = 4</span>

### <span class="c17">Example of SARS and SARS-CoV2</span> {#h.piaq867orivb .c23}

<span>So far, we described how insertion, deletion and inversion are
shown in the Pantograph. Now, we move into the real-world example of
SARS and SARS-CoV2. The figure below shows the attempted alignment
between SARS and SARS-CoV2. This shows sequenced SARS-CoV2 genomes seem
to have longer common sequence since most paths present on the same
component (caveat: one component includes several bins here), while the
upper right and lower left separation indicates very little overlap
between the two types of coronavirus. Interestingly,
“sars-bat\_MG772933” genome has shared sequences with either SARS-CoV2
or SARS-ExoN1. Pantograph Browser provides an insight about how genome
sequences are shared or divergent between samples on Pangenome
Sequence.</span>

<span
style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 718.41px; height: 524.00px;">![](images/image19.png)</span>^<span
id="cmnt_ref18">[[r]](#cmnt18)</span>^

<span>Very preliminary results on an attempted alignment between SARS
and SARS-CoV2. Dark grey cells represent sequences present at a locus
for an individual. The upper right and lower left separation indicates
very little overlap between the two types of coronavirus. The first
component with a bright green Arrival Link is shared between all
SARS-ExoN1 and some SARS-CoV2 strains.</span>

<div class="c14">

<span id="cmnt1">[[a]](#cmnt_ref1)</span><span class="c1">What about the
insertions?</span>

</div>

<div class="c14">

<span id="cmnt2">[[b]](#cmnt_ref2)</span><span class="c1">In this
document, another representation where the rearrangements (and other
scenarios) are explicit would be helpful to compare the same situation
in different ways.</span>

</div>

<div class="c14">

<span id="cmnt3">[[c]](#cmnt_ref3)</span><span class="c1">MSA format
doesn't have a convention for showing a rearrangement.  But you can see
the GGT colored pink listed in the MSA at 3 different positions.  In the
schematic (B), the rearrangements are shown using the colored
arrows.</span>

</div>

<div class="c14">

<span id="cmnt4">[[d]](#cmnt_ref4)</span><span class="c1">I meant a
representation where you could see the rearranged "biological"
chromosomes in the same situation showed in the MSA, to make explicit
this to someone less accustomed to reading these images. However, it
depends on the readers of this specification document, maybe I'm
exaggerating.</span>

</div>

<div class="c14">

<span id="cmnt5">[[e]](#cmnt_ref5)</span><span class="c1">We could
definitely benefit from a more zoomed out view to make it clear the same
technique could be applied to chromosome or nucleotides.</span>

</div>

<div class="c14">

<span id="cmnt6">[[f]](#cmnt_ref6)</span><span class="c1">Figures in
this section are out of date.</span>

</div>

<div class="c14">

<span id="cmnt7">[[g]](#cmnt_ref7)</span><span class="c1">We should
clarify, that we are actually visualizing a pangenome of a variation
graph. We do not tell anything about how such a graph is build. Which is
fine. But people must be somehow aware of the underlying
structure.</span>

</div>

<div class="c14">

<span id="cmnt8">[[h]](#cmnt_ref8)</span><span class="c1">Also, it seems
to me that the audience already has some bioinformatics experience. What
about non-academic people? Do we want anybody to understand what is
going on? If we advertise this as a COVID-19 genome browser, there might
be people taking a look who don't have that kind of knowledge.</span>

</div>

<div class="c14">

<span id="cmnt9">[[i]](#cmnt_ref9)</span><span class="c1">For the first
comment, I agree that an explanation of the underlying structure is
needed. I also recommend adding caveats that the visualization
definitely depends on the way to build graphs. For example, the
similarity between paths is based on the alignment scores and threshold.
(Therefore, the region where no alignments are reported does not
necessarily mean no sequence homology.)</span>

</div>

<div class="c14">

<span id="cmnt10">[[j]](#cmnt_ref10)</span><span class="c1">Show them in
the Figure.</span>

</div>

<div class="c14">

<span id="cmnt11">[[k]](#cmnt_ref11)</span><span class="c1">TODO:
Replace with Screenshot!</span>

</div>

<div class="c14">

<span id="cmnt12">[[l]](#cmnt_ref12)</span><span class="c1">Explain this
better.</span>

</div>

<div class="c14">

<span id="cmnt13">[[m]](#cmnt_ref13)</span><span class="c1">I like this
mockup but it's problematic that it shows Component borders that are not
implemented in Pantograph.  Consider generating a schematic.json test
file and rendering this in Schematize.</span>

</div>

<div class="c14">

<span id="cmnt14">[[n]](#cmnt_ref14)</span><span class="c1">In this
document, another representation where the rearrangements (and other
scenarios) are explicit would be helpful to compare the same situation
in different ways.</span>

</div>

<div class="c14">

<span id="cmnt15">[[o]](#cmnt_ref15)</span><span class="c1">MSA format
doesn't have a convention for showing a rearrangement.  But you can see
the GGT colored pink listed in the MSA at 3 different positions.  In the
schematic (B), the rearrangements are shown using the colored
arrows.</span>

</div>

<div class="c14">

<span id="cmnt16">[[p]](#cmnt_ref16)</span><span class="c1">I meant a
representation where you could see the rearranged "biological"
chromosomes in the same situation showed in the MSA, to make explicit
this to someone less accustomed to reading these images. However, it
depends on the readers of this specification document, maybe I'm
exaggerating.</span>

</div>

<div class="c14">

<span id="cmnt17">[[q]](#cmnt_ref17)</span><span class="c1">We could
definitely benefit from a more zoomed out view to make it clear the same
technique could be applied to chromosome or nucleotides.</span>

</div>

<div class="c14">

<span id="cmnt18">[[r]](#cmnt_ref18)</span><span class="c1">Need to
replace to new one.</span>

</div>

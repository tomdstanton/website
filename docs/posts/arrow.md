---
date: 2026-12-07
slug: columnar-bioinformatics
title: Biology Isn’t Messy - Your File Formats Are
description: How bioinformatics got trapped in 1979, why data science went columnar, and why microbial genomics belongs in contiguous arrays.
categories:
  - Opinion
tags:
  - Bioinformatics
  - Data analytics
---

## An `ORIGIN` Story

In 1979, a small group of physicists at Los Alamos National Laboratory noticed a problem.
DNA sequencing was starting to take off, and the handful of published sequences scattered across scientific journals
needed a central home.

![Walter Goad](https://www.researchgate.net/profile/Bruno-Strasser/publication/51214024/figure/fig3/AS:276476915142664@1442928641655/Walter-Goad-in-front-of-a-terminal-accessing-the-GenBank-database-circa-1983-Goad_Q320.jpg){ align=right }
/// caption
    attrs: {style: "float: right; margin: 0 0 1rem 15px; max-width: 320px;"}

**Fig. 1**: Walter Goad in front of a terminal accessing the GenBank database circa 1983 (Walter B. Goad Papers, American Philosophical Society, via Strasser[^1]).
///

Led by Walter Goad, the team built the Los Alamos Sequence Database, the direct ancestor of [GenBank][genbank-wiki],
to collect those sequences and make them easy to share for comparative analysis[^1][^2][^3].
Given the era, they made a completely reasonable design choice: they made the format **human-readable**.
In 1979, sequence data was scarce and precious. A scientist could literally print a GenBank record out on fanfold paper,
lay it on a desk, and inspect a gene by eye. Every feature, qualifier, and coordinate was formatted like a neat little
text dossier meant to be read from top to bottom by a human being.

Fast-forward nearly fifty years, and whole-genome sequencing has quietly turned microbial genomics into a massive
big-data field. We are no longer inspecting a few dozen genes on a desk; we are running comparative analyses across
hundreds of thousands of bacterial genomes. Nobody is eyeballing a terabyte of GenBank files. Yet almost every
representation of biological entities we use today is still built around the assumption that a human might want to read
it.

Here is the real irony: physics outgrew its 1970s habits, while biology kept them. When high-energy physics hit its own
big-data wall at CERN in the 1990s, physicists abandoned sequential text records and built [ROOT][root-wiki][^4][^5][^6],
effectively inventing columnar big-data storage a decade before Silicon Valley. Astronomy is going through the same migration right now,
moving petabyte-scale survey catalogues off [FITS][fits-wiki] (its own 1979 format built around 80-character Fortran punch cards[^7]) in favour of Apache [Parquet][parquet-wiki] and
[Arrow][arrow-wiki][^8].

Bioinformatics accidentally kept the wrong souvenir from Los Alamos. We inherited the 1979 printout format, and
completely missed the contiguous, array-oriented memory model that actually made scientific computing fast.
Worse, we’ve spent decades convincing ourselves that we have to live with slow, nested, pointer-chasing objects because
"biology is just too messy and [jagged][jagged-wiki] for flat arrays."

---

It isn’t. Biology is **predictable**. It’s our _file formats_ that are a mess.

## The Myth of "[Jagged][jagged-wiki]" Biology

If you ask why bioinformatics hasn’t adopted the flat, columnar data structures that run the rest of modern data
science, you’ll usually hear the same defence: "Biology is just too messy."
On the surface, it sounds reasonable. Genomes have variable-length contigs, different numbers of genes per contig,
overlapping features, and sprawling, semi-structured annotations. Compared to a neat financial ledger of timestamps and
floats, biology looks [jagged][jagged-wiki] and irregular.

But that messiness is an illusion. We are confusing our representations of biology with biology itself.
A GenBank record or the infamous ninth column of a GFF3 file looks chaotic because it was designed as a human-readable,
record-oriented text dump. When traditional libraries like [Biopython][biopython-wiki] parse these files, they mirror that exact
structure in memory. You end up with a [SeqRecord][seqrecord-docs] object containing a list of [SeqFeature][seqfeature-docs] objects, each holding a
FeatureLocation object and a dictionary of string qualifiers. It’s a deeply nested, pointer-chasing hierarchy, not
because biology demands it, but because the file format dictated it.

Strip away the 1979 text wrapper, and biology at the fundamental level is remarkably predictable. Microbial genomics
isn’t a pile of bespoke, irregular snowflakes; it is massive, homogeneous stacks of identical biological entities.
When you think of biology as stacked entities of the same type, forcing it into contiguous arrays stops feeling like a
hack, it feels completely **natural**:

<div class="grid cards horizontal" markdown>

-   :lucide-vector-polygon:{ .lg .middle } __Coordinates and intervals__

    ---

    Every gene, CDS, or promoter has a start, an end, and a strand. That doesn’t need a million tiny Python objects;
	it’s just three contiguous arrays of integers.

-   :lucide-dna:{ .lg .middle } __Sequences__

    ---

	Even variable-length DNA or protein sequences aren’t truly "[jagged][jagged-wiki]" in memory. They are simply a
    single, flat byte buffer paired with an integer offset array marking where each sequence begins and ends.
    (Not coincidentally, this is the exact layout Apache [Arrow][arrow-wiki] uses for variable-length strings.)

-   :lucide-chevrons-left-right-ellipsis:{ .lg .middle } __Relationships__

    ---

    A contig "containing" genes doesn’t require a `Contig` object holding a Python list of `Gene` objects.
	It’s just a flat integer index array mapping each `gene_id` to its `contig_id`.

</div>

This is the [Structure-of-Arrays][array-wiki] (SoA) model, and the best part is that it aligns directly with how we actually compute
on biology.

Think about the questions you ask in microbial genomics. You almost never load 10,000 bacterial genomes to inspect
every single attribute of one specific gene. Instead, you ask questions across populations of entities: What is the
GC content of all coding sequences? Which genes overlap these coordinates? Translate every ORF longer than 300 base
pairs.

When your data is trapped in record-oriented objects, answering those questions means jumping all over memory to pluck
one field out of millions of individual structs. When your data is stacked into contiguous [NumPy][numpy-wiki] or [Arrow][arrow-wiki] arrays, the
exact numbers you need are already sitting side-by-side in RAM.

You aren't distorting biology to make the CPU happy, you’re finally modelling biology the way you actually query it.

!!! example theme

    === "Traditional (Array-of-Structs / Nested Python Objects)"

        ``` markdown
        Scattered across heap memory — CPU chases pointers just to read `start` & `end`:

		  SeqRecord
		   └── features: [ ptr_0, ptr_1, ptr_2, ... ]
							 │      │
			   ┌─────────────┘      └───────────────────────┐
			   ▼                                            ▼
		  ┌─────────────────────────┐                  ┌─────────────────────────┐
		  │ SeqFeature #0           │   (heap jump)    │ SeqFeature #1           │
		  │  ├─ loc ──► (120, 890)  │                  │  ├─ loc ──► (950, 1840) │
		  │  ├─ strand: +1          │                  │  ├─ strand: -1          │
		  │  └─ quals ──► {dict...} │                  │  └─ quals ──► {dict...} │
		  └─────────────────────────┘                  └─────────────────────────┘
        ```

    === "Columnar (Structure-of-Arrays / Contiguous [NumPy][numpy-wiki] & [Arrow][arrow-wiki] Buffers)"

        ``` markdown
        Flat, tight blocks in RAM — CPU streams straight through with SIMD:

		  starts:      [  120 |  950 | 2100 | 3450 | ... ]  (int64)
		  ends:        [  890 | 1840 | 2990 | 4120 | ... ]  (int64)
		  strands:     [   +1 |   -1 |   +1 |   +1 | ... ]  (int8)
		  contig_ids:  [    0 |    0 |    0 |    1 | ... ]  (int32)

		  seq_bytes:   [ A T G C C A T G A A T G T T ... ]  (uint8 flat buffer)
		  seq_offsets: [    0 |    9 |   14 |  ... ]        (int64 boundaries)
        ```

## Why the Rest of Data Science Went Columnar

If the [SoA/columnar][array-wiki] model is so much faster, why did it take the rest of data science until the last decade to standardise
on it? The short answer is that hardware forced their hand.
For the past twenty years, CPU clock speeds and core counts have massively outpaced RAM bandwidth[^9]. Modern processors
are absurdly fast at math, but they spend a shocking amount of time sitting idle, waiting for data to arrive from main
memory.

When you use a traditional [Array-of-Structs][array-wiki] layout, like a Python list of [SeqRecord][seqrecord-docs] objects, you are actively fighting
your CPU. To calculate the average length of 100,000 genes, the processor has to chase pointers all over the heap,
pulling entire objects (and all their irrelevant string qualifiers) into the precious [L1 and L2 caches][cache-wiki] just to read two
integers.

Switching to contiguous, columnar arrays flips that bottleneck on its head. Because same-type values sit side-by-side
in RAM, the CPU’s hardware prefetcher can predict exactly what you need next, keeping the cache saturated. Better yet,
it unlocks [SIMD][simd-wiki] (Single Instruction, Multiple Data) vectorisation, allowing a single CPU instruction to crunch through
four, eight, or sixteen numbers in a single clock cycle.

In mainstream data science, this realisation played out in three distinct waves:

<div class="grid cards horizontal" markdown>

-   :lucide-hard-drive:{ .lg .middle } __1. Disk First (The [Parquet][parquet-wiki] Era)__

    ---

    Inspired by Google’s 2010 [Dremel][dremel-wiki] paper[^10], big-data engineering moved away from row-based CSVs and
    JSON toward columnar disk formats like Apache [Parquet][parquet-wiki]. Storing data by column allowed massive
    compression and "column pruning", if a query only needed two columns out of fifty, the engine never even read the
    other forty-eight off disk.

-   :lucide-braces:{ .lg .middle } __2. The Serialization Tax__

    ---

    Once disk I/O got fast, a new bottleneck appeared. Teams realised they were spending up to 80% of their CPU cycles
    just deserializing columnar [Parquet][parquet-wiki] files back into row-oriented Python, Java, or R objects in
    memory, and then re-serializing them every time data crossed a language boundary[^11].

-   :lucide-bow-arrow:{ .lg .middle } __3. The Apache [Arrow][arrow-wiki] Moment__

    ---

    In 2016, Apache [Arrow][arrow-wiki] solved this by standardising the in-memory columnar layout across languages.
    Instead of copying and converting data between a database engine, C++, Rust, and Python, systems simply pass a
    memory pointer to the exact same contiguous buffers. Zero-copy interoperability was born.

</div>

Paired with the rise of Rust and tooling like PyO3, this created the modern data science stack we see today, tools like
[Polars][polars-wiki] and [DuckDB][duckdb-wiki][^12]. The winning formula is now obvious: keep data in flat, [Arrow][arrow-wiki]-compatible columnar buffers, write
blistering-fast, memory-safe compute kernels in Rust, and expose a clean, ergonomic API to Python with zero
serialization overhead.

---

Data science solved its big-data problem by aligning its memory model with modern hardware. Sequence bioinformatics, meanwhile,
largely watched from the sidelines.

## Why Bioinformatics Got Left Behind

If the columnar model is so obviously superior, why is most of the field still running on row-based text
parsers and pointer-chasing scalar objects? It isn’t because bioinformaticians don’t care about performance.
It’s because the field is weighed down by three decades of ecosystem gravity.

Almost every foundational format in genomics: [FASTA][fasta-wiki], [FASTQ][fastq-wiki], [SAM/BAM][sam-wiki], [VCF][vcf-wiki], [GFF3][gff-wiki], [GenBank][genbank-wiki], is line-oriented or record-oriented. They were built for sequential streaming and gzip compression, not random columnar
access. Because every upstream assembler and downstream annotator expects these exact formats, adopting a columnar
layout introduces friction at the boundaries of every pipeline.

To be fair, pockets of biology *did* get the memo. Single-cell transcriptomics and human statistical genetics moved early onto dense matrix and array stores ([AnnData][anndata-docs], [Zarr][zarr-wiki], [Hail][hail-site], [TileDB][tiledb-site]), and read-alignment compression actually went columnar on disk over a decade ago with [CRAM][cram-wiki][^13]. Yet even [CRAM][cram-wiki] proves the point: the moment you read an alignment through [htslib][sam-tools], those neat columnar blocks are hydrated straight back into row-oriented C structs, one read at a time. Across day-to-day sequence and annotation analysis, and **especially** microbial comparative genomics, row-by-row records are still the default currency.

Bioinformatics grew up on university HPC clusters, chaining standalone C and C++ binaries
([samtools][sam-tools], [bedtools][bed-tools], [bcftools][bcf-tools], [awk][awk-wiki]) together with Unix pipes (`|`).
That workflow is brilliant for
modularity, but it enforces a strictly row-oriented mental model: stream one text record at a time through `stdin` and
`stdout`, parsing and re-parsing strings at every step. In-process, shared-memory columnar buffers require a completely
different way of thinking about pipelines.

In tech, companies spend millions shaving milliseconds off data pipelines because it directly slashes their cloud bills,
which is why industry funded tools like [Parquet][parquet-wiki], [Arrow][arrow-wiki], and [Polars][polars-wiki]. In academia, grants fund biological discoveries,
not boring data-engineering infrastructure. A PhD student building a new microbial genomics tool will naturally reach
for [Biopython][biopython-wiki] because it gets the paper published. If the code is slow, the standard academic fix isn’t rethinking the
memory layout, it’s throwing more HPC nodes at the problem, or shelling out to a compiled C binary via subprocess.

For a long time, that *status quo* was "good enough." When you are analysing fifty bacterial genomes, parsing GenBank
files in Python is mildly annoying. When you are analysing fifty thousand, it becomes a wall.

The good news is that the tide is finally starting to turn. Over the last couple of years, a small vanguard of Rust-
and [Arrow][arrow-wiki]-backed projects has started proving that modern data-oriented architecture belongs in genomics. Tools like
[polars-bio][polars-bio-repo][^14] (for out-of-core genomic interval operations), [oxbow][oxbow-docs][^15], and [biobear][biobear-repo] (for scanning standard NGS formats
directly into [Arrow][arrow-wiki] batches) are showing order-of-magnitude speedups and massive memory reductions over traditional
Python libraries.

---

The shift *is* happening, and it’s **long** overdue.

## Further reading

 - [Wes McKinney][wes-wiki] (author of [Pandas][pandas-wiki]) has some fantastic (and self-deprecating) blog posts about this topic:
    - [Apache Arrow and the “10 Things I Hate About pandas”](https://wesmckinney.com/blog/apache-arrow-pandas-internals/)
    - [Apache Arrow: A Cross-language Development Platform for In-memory Data](https://wesmckinney.com/transcripts/2018-07-11-scipy-apache-arrow-development-platform)
    - And in his book [Python for Data Analysis](https://amzn.to/3DyLaJc): [The Importance of Contiguous Memory](https://wesmckinney.com/book/advanced-numpy#numpy_contiguousness)
 - [Ritchie Vink][rich-blog] (author of [Polars][polars-wiki]) has also written about this in the famous blog post: [I wrote one of the fastest DataFrame libraries](https://pola.rs/posts/i-wrote-one-of-the-fastest-dataframe-libraries/#arrow-memory-format)
 - [Zubair Khalid: Pandas vs Polars for Genomics](https://www.zubairkhalid.com/knowledge/bioinformatics/pandas-vs-polars-genomics)

## References

[^1]:
    [Strasser BJ. The experimenter's museum: GenBank, natural history, and the moral economies of biomedicine. *Isis*. 2011 Mar;102(1):60-96. doi: 10.1086/658657.](https://doi.org/10.1086/658657)
[^2]:
    [Burks C, Fickett JW, Goad WB, Kanehisa M, Lewitter FI, Rindone WP, Swindell CD, Tung CS, Bilofsky HS. The GenBank nucleic acid sequence database. *Comput Appl Biosci*. 1985 Dec;1(4):225-33. PMID: 3880345.](https://pubmed.ncbi.nlm.nih.gov/3880345/)
[^3]:
    [Bilofsky HS, Burks C, Fickett JW, Goad WB, Lewitter FI, Rindone WP, Swindell CD, Tung CS. The GenBank genetic sequence databank. *Nucleic Acids Res*. 1986 Jan 10;14(1):1-4. doi: 10.1093/nar/14.1.1.](https://doi.org/10.1093/nar/14.1.1)
[^4]:
    [Brun R, Rademakers F. ROOT - An Object-Oriented Data Analysis Framework. *Nucl Instrum Methods Phys Res A*. 1997;389(1-2):81-86. doi: 10.1016/S0168-9002(97)00048-X.](https://doi.org/10.1016/S0168-9002(97)00048-X)
[^5]:
    [Blomer J, Canal P, Naumann A, Piparo D. Evolution of the ROOT Tree I/O. *EPJ Web Conf*. 2020;245:02030. doi: 10.1051/epjconf/202024502030.](https://doi.org/10.1051/epjconf/202024502030)
[^6]:
    [Hahnfeld J, Blomer J, Kollegger T. Aggregating Columnar Data on Cluster File Systems. In: *Computational Science – ICCS 2026*. Lecture Notes in Computer Science, vol 16784. Springer, Cham; 2026. doi: 10.1007/978-3-032-29924-6_6.](https://doi.org/10.1007/978-3-032-29924-6_6)
[^7]:
    [Thomas B, Jenness T, Economou F, Greenfield P, Hirst P, Berry DS, Bray E, Gray N, Muna D, Turner J, et al. Learning from FITS: Limitations in use in modern astronomical research. *Astron Comput*. 2015;12:133-145. doi: 10.1016/j.ascom.2015.01.009.](https://doi.org/10.1016/j.ascom.2015.01.009)
[^8]:
    [Čaplar N, Beebe W, Branton D, Campos S, Connolly A, Delucchi M, Malanchev K, McGuire G, Mandelbaum R, et al. Using LSDB to enable large-scale catalog distribution, cross-matching, and analytics. *arXiv* [Preprint]. 2025. arXiv:2501.02103. doi: 10.48550/arXiv.2501.02103.](https://doi.org/10.48550/arXiv.2501.02103)
[^9]:
    [Wulf WA, McKee SA. Hitting the memory wall: implications of the obvious. *ACM SIGARCH Comput Archit News*. 1995;23(1):20-24. doi: 10.1145/216585.216588.](https://doi.org/10.1145/216585.216588)
[^10]:
    [Melnik S, Gubarev A, Long JJ, Romer G, Shivakumar S, Tolton M, Vassilakis T. Dremel: interactive analysis of web-scale datasets. *Commun ACM*. 2011;54(6):114-123. doi: 10.1145/1953122.1953148.](https://doi.org/10.1145/1953122.1953148)
[^11]:
    [McKinney W. Apache Arrow and the "10 Things I Hate About pandas". *wesmckinney.com*. 2017 Sep 21.](https://wesmckinney.com/blog/apache-arrow-pandas-internals/)
[^12]:
    [Raasveldt M, Mühleisen H. DuckDB: an Embeddable Analytical Database. In: *Proceedings of the 2019 International Conference on Management of Data (SIGMOD '19)*. ACM; 2019. p. 1981-1984. doi: 10.1145/3299869.3320212.](https://doi.org/10.1145/3299869.3320212)
[^13]:
    [Fritz MHY, Leinonen R, Cochrane G, Birney E. Efficient storage of high throughput DNA sequencing data using reference-based compression. *Genome Res*. 2011 May;21(5):734-740. doi: 10.1101/gr.114819.110.](https://doi.org/10.1101/gr.114819.110)
[^14]:
    [Wiewiórka M, Khamutou P, Zbysiński M, Gambin T. polars-bio—fast, scalable, and out-of-core operations on large genomic interval datasets. *Bioinformatics*. 2025 Dec;41(12):btaf640. doi: 10.1093/bioinformatics/btaf640.](https://doi.org/10.1093/bioinformatics/btaf640)
[^15]:
    [Abdennur N, Manz T. Oxbow: breaking out of bioinformatic data silos with Apache Arrow. *abdenlab/oxbow*.](https://github.com/abdenlab/oxbow)

[polars-bio-repo]: https://github.com/biodatageeks/polars-bio
[oxbow-docs]: https://oxbow.readthedocs.io/en/latest/api/python.html
[biobear-repo]: https://github.com/wheretrue/biobear
[fits-wiki]: https://en.wikipedia.org/wiki/FITS
[arrow-wiki]: https://en.wikipedia.org/wiki/Apache_Arrow
[parquet-wiki]: https://en.wikipedia.org/wiki/Apache_Parquet
[pandas-wiki]: https://en.wikipedia.org/wiki/Pandas_(software)
[polars-wiki]: https://en.wikipedia.org/wiki/Polars_(software)
[duckdb-wiki]: https://en.wikipedia.org/wiki/DuckDB
[awk-wiki]: https://en.wikipedia.org/wiki/AWK
[bcf-tools]: https://samtools.github.io/bcftools/
[sam-tools]: https://www.htslib.org/
[bed-tools]: https://bedtools.readthedocs.io/en/stable/
[root-wiki]: https://en.wikipedia.org/wiki/ROOT
[genbank-wiki]: https://en.wikipedia.org/wiki/GenBank
[fasta-wiki]: https://en.wikipedia.org/wiki/FASTA_format
[fastq-wiki]: https://en.wikipedia.org/wiki/FASTQ_format
[sam-wiki]: https://en.wikipedia.org/wiki/SAM_(file_format)
[vcf-wiki]: https://en.wikipedia.org/wiki/Variant_Call_Format
[gff-wiki]: https://en.wikipedia.org/wiki/General_feature_format
[cram-wiki]: https://en.wikipedia.org/wiki/CRAM_(file_format)
[zarr-wiki]: https://en.wikipedia.org/wiki/Zarr_(data_format)
[anndata-docs]: https://anndata.readthedocs.io/
[hail-site]: https://hail.is/
[tiledb-site]: https://www.tiledb.com/
[wes-wiki]: https://en.wikipedia.org/wiki/Wes_McKinney
[rich-blog]: https://www.ritchievink.com/
[simd-wiki]: https://en.wikipedia.org/wiki/SIMD
[dremel-wiki]: https://en.wikipedia.org/wiki/Dremel_(software)
[cache-wiki]: https://en.wikipedia.org/wiki/Cache_hierarchy#Multi-level_cache
[array-wiki]: https://en.wikipedia.org/wiki/AoS_and_SoA
[jagged-wiki]: https://en.wikipedia.org/wiki/Jagged_array
[numpy-wiki]: https://en.wikipedia.org/wiki/NumPy
[biopython-wiki]: https://en.wikipedia.org/wiki/Biopython
[seqrecord-docs]: https://biopython.org/wiki/SeqRecord
[seqfeature-docs]: https://biopython.org/docs/1.76/api/Bio.SeqFeature.html

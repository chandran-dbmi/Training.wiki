[FASTA format](https://en.wikipedia.org/wiki/FASTA_format)

![](https://linsalrob.github.io/ComputationalGenomicsManual/SequenceFileFormats/images/crAssphageDNA.png)

FASTA format is a text-based format for representing nucleotide and amino acid sequences.  The first line of a sequence is the header, denoted by a `>`.  The header usually contains the name of the organism or sequence.  The following line contains the sequence itself, with each base or AA represented by a letter.

[FASTQ format](https://en.wikipedia.org/wiki/FASTQ_format)

![](https://www.drive5.com/usearch/manual/fastq_fig.jpg)

FASTQ is a format is usually what is delivered from the sequencing lab, containing the reads from sequencing.  It is a text-based format similar to FASTA.  It contains the same header (with the read ID) and nucleotide sequence (of the particular read), but following the sequence line is a delimiter line, and following that is a line containing the quality information of the base from the sequencing.  Quality is denoted by an ASCII character corresponding to a PHRED score.

[SAM format](https://en.wikipedia.org/wiki/SAM_(file_format))

![](https://www.samformat.info/images/sam_format_annotated_example.5108a0cd.jpg)

SAM format is a text-based format containing biological sequences and the information pertaining to its alignment to a reference genome.  The alignment information comes in the form of position, mapping quality, and Concise Idiosyncratic Gapped Alignment Report (CIGAR) string.

[BAM format](https://genome.sph.umich.edu/wiki/BAM#:~:text=The%20BAM%20Format%20is%20a%20binary%20format%20for%20storing%20sequence%20data.&text=The%20corresponding%20SAM%20Format%20can,to%20contain%20the%20same%20information.)

BAM format is the information contained in SAM format in binary.  As the BAM is compressed, it is much smaller than its corresponding SAM file. 
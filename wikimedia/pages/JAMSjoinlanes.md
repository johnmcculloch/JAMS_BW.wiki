Illumina sequencing platforms which have more than one lane per flow cell, or multiple flow cells, will typically spew out fastq files per lane, per read, rather than a pair of fastqs per sample. The output for a single sample might look like this:

```
Prefix_S10_L001_R1_001.fastq.gz
Prefix_S10_L002_R1_001.fastq.gz
Prefix_S10_L003_R1_001.fastq.gz
Prefix_S10_L004_R1_001.fastq.gz
Prefix_S10_L001_R2_001.fastq.gz
Prefix_S10_L002_R2_001.fastq.gz
Prefix_S10_L003_R2_001.fastq.gz
Prefix_S10_L004_R2_001.fastq.gz
```

However, as input, JAMSalpha takes only two files for paired-end reads, a forward read (R1) file and a reverse read (R2) file. The four lanes for R1 have to be concatenated into a single fastq file, as must the four lanes for R2. Furthermore, when downloading an entire run from [Illumina's BaseSpace](https://basespace.illumina.com) platform these single-lane fastq.gz files are embedded down into deep multi-level directory structures making it a hassle to concatenate reads for an entire project.

JAMS's joinlanesIlluminaBaseSpaceProject script will make this process easier. Given a path to a downloaded BaseSpace run, it will find sequencing reads and concatenate them accordingly, generating either two files per sample (Sample_R1.fastq and Sample_R2.fastq), or a gzipped tarball containing the two aforementioned concatenated reads (Sample_reads.tar.gz). 

`joinlanesIlluminaBaseSpaceProject -o /path/to/downloaded/BaseSpace/project -d /path/to/destination -t`

This will loop though all samples found in the origin (-o) and copy concatenated read tarballs to the destination folder (-d). The prefix used for each sample will be the first syllable before the first underscore to occur in each filename for each sample in BaseSpace. If you are not happy with these prefix names, you can supply a tab-separated file with mappings for switching prefixes, by passing to joinlanesIlluminaBaseSpaceProject with flag -s:

`joinlanesIlluminaBaseSpaceProject -o /path/to/downloaded/BaseSpace/project -d /path/to/destination -t -s substitutionmap.tsv`

The substitution map is a simple tsv file with one substituion per line in the format `oldname[TAB]newname`, where "oldname" is the first syllable before the first underscore to occur in each filename for each sample in BaseSpace. So using a substitutionmap.tsv with
`Prefix    S10Day8F`
on the original BaseSpace files:

```
Prefix_S10_L001_R1_001.fastq.gz
Prefix_S10_L002_R1_001.fastq.gz
Prefix_S10_L003_R1_001.fastq.gz
Prefix_S10_L004_R1_001.fastq.gz
Prefix_S10_L001_R2_001.fastq.gz
Prefix_S10_L002_R2_001.fastq.gz
Prefix_S10_L003_R2_001.fastq.gz
Prefix_S10_L004_R2_001.fastq.gz
```

will yield a tarball named `S10Day8F_reads.tar.gz`, which can be used for JAMSalpha and contains the files:
```
S10Day8F_R1.fastq
S10Day8F_R2.fastq
```

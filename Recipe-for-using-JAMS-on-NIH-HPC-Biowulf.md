## Recipe for using JAMS on NIH HPC Biowulf

Assuming you have installed a working version of JAMS, this "recipe", or generic pipeline to analyze sequencing data using JAMS should be useful for most objectives.

## JAMSalpha
When running JAMSalpha on Biowulf you must be on a node with the R module loaded, as the executable is in R.

### Input
JAMSalpha needs three inputs:
* A sequencing input

Sequencing reads must be in fastq format. They can be either gzipped or not, JAMS will autodetect. Reads can be either paired or unpaired reads. **Only one pair of fastqs (for paired-end libraries) or a single fastq file (for a single-end library) per sample can be used as input.** If you have multiple files for each read _coming from a single library_, as for instance 

* A JAMS-formatted database
* Instructions on what to do with the sample


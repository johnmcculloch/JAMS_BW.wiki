# JAMS - Just a Microbiology System

## The version in this repository is for use on [NIH HPC](https://hpc.nih.gov) systems only. A version for generic Linux systems is coming out soon.

JAMS is a package in R for processing "microbiology" sequencing data. This means you can use it, for instance, for the following applications:

- Shotgun metagenomic data
- Shotgun metatranscriptomic data
- Whole genome sequencing of bacterial isolates
- Bacterial isolate transcriptomics

To get useful results from microbiological sequencing, JAMS will handle the two phases of an analysis which are:

1. Determining the quantity and qualities of both taxonomic and functional information **within** a sample;

2. Determining statistical differences **between** samples.

These two phases are dealt with with two separate command-line executables which run on Linux systems with R. [JAMSalpha](https://github.com/johnmcculloch/JAMS_BW/wiki/JAMSalpha) takes as input sequencing reads or contigs for a single sample and yields, in addition to a report, a single file (samplename.jams) pertaining to that sample. Statistical analysis **between** samples can then be achieved with using the JAMSbeta executable to generate heatmaps, relative abundance plots, ordination plots and comparative alpha diversity plots, among others.

                                                                 JAMSalpha                                                                  |                                                                 JAMSbeta
:-----------------------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------------------:
[![](https://github.com/johnmcculloch/JAMS_BW/wiki/wikimedia/JAMSalphaDoodle.png)](https://github.com/johnmcculloch/JAMS_BW/wiki/JAMSalpha) | [![](https://github.com/johnmcculloch/JAMS_BW/wiki/wikimedia/JAMSbetaDoodle.png)](https://github.com/johnmcculloch/JAMS_BW/wiki/JAMSbeta)

## Instructions on [how to install JAMS on Biowulf can be found here.](https://github.com/johnmcculloch/JAMS_BW/wiki/Installing_JAMS_on_Biowulf)

| ![](https://github.com/johnmcculloch/JAMS_BW/wiki/wikimedia/JAMSlogo.png) | ![](https://github.com/johnmcculloch/JAMS_BW/wiki/wikimedia/JAMSwords.png) |
| ---- | ---- |

## The version in this repository is for use on [NIH HPC](https://hpc.nih.gov) systems only. A version for generic Linux systems is coming out **VERY SOON** but the meantime, feel free to check out the [JAMS preprint](https://www.biorxiv.org/content/10.1101/2023.03.03.531026v1).

## A video explanation of the overall functioning of JAMS is now publicly available through the National Cancer Institute's Bioinformatics Training and Education Program (BTEP) and can be accessed here --> [JAMS_BW BTEP video](https://cbiit.webex.com/cbiit/ldr.php?RCID=3c90c9d8f035e3872e73ef543670b272)

JAMS is a package in R for processing microbiology sequencing data. This means you can use it, for instance, for the following applications:

- Shotgun metagenomic data
- Shotgun metatranscriptomic data
- Whole genome sequencing of bacterial isolates
- Bacterial isolate transcriptomics

To get useful results from microbiological sequencing, JAMS splits the two phases of an analysis which are:

1. Determining the quantity and qualities of both taxonomic and functional information **within** a sample;

2. Determining statistical differences **between** samples.

These two phases are dealt with with two separate command-line executables which run on Linux systems with R. [JAMSalpha](https://github.com/johnmcculloch/JAMS_BW/wiki/JAMSalpha) takes as input either sequencing reads or contigs for a single sample and yields, in addition to a report, a single file (samplename.jams) pertaining to that sample. Statistical analysis **between** samples can then be achieved with using the [JAMSbeta](https://github.com/johnmcculloch/JAMS_BW/wiki/JAMSbeta) executable to generate heatmaps, relative abundance plots, ordination plots and comparative alpha diversity plots, among others.

| JAMSalpha | JAMSbeta |
| :---------------------------------------------: | :---------------------------------------------: |
| [<img src="https://github.com/johnmcculloch/JAMS_BW/wiki/wikimedia/JAMSalpha_updateddoodle.png">](https://github.com/johnmcculloch/JAMS_BW/wiki/JAMSalpha) | [<img src="https://github.com/johnmcculloch/JAMS_BW/wiki/wikimedia/JAMSbeta_updatedoodle.png">](https://github.com/johnmcculloch/JAMS_BW/wiki/JAMSbeta) |


## Instructions on [how to install JAMS on Biowulf can be found here.](https://github.com/johnmcculloch/JAMS_BW/wiki/JAMS2_recipe_and_best_practices)

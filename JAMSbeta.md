**JAMSbeta** allows for the comparison of microbiome samples previously analyzed by [JAMSalpha](https://github.com/johnmcculloch/JAMS_BW/wiki/JAMSalpha) . The JAMSalpha script will have yielded, for each microbiome sample, a .jams file. JAMSbeta can take several .jams files as input, and together with metadata describing the characteristics of each sample, will generate heatmaps, ordination plots and spreadsheets with the comparative statistics pertaining to the samples in the project.

| Curating reasonable metadata for JAMSbeta
| ------------------------------------------------------------------------------
| ![](https://github.com/johnmcculloch/JAMS_BW/wiki/wikimedia/metadata_doodle.png)

Metadata is information describing the characteristics of each sample. JAMSbeta can accept metadata either as an OpenOffice (Excel) spreadsheet (.xlsx), or as tab separated text files (.tsv). There are a few rules for JAMS-format metadata. Metadata fed to JAMS actually comprises of two sets of information:
1. A phenotype table (phenotable)

This a table mapping sample names to their characteristics. **Sample names must match their .jams files prefixes.** On the phenotable they must  
2. A phenotype class description table (phenolabels)

This is simply
**JAMSbeta** allows for the comparison of microbiome samples previously analyzed by [JAMSalpha](https://github.com/johnmcculloch/JAMS_BW/wiki/JAMSalpha). The JAMSalpha script will have yielded, for each sample, a .jams file. JAMSbeta can take several .jams files as input (from any combination of JAMSalpha runs), and together with metadata describing the characteristics of each sample, will generate a .RData session to be further interrogated with the JAMS plotting suite. This streamlined input allows for the mixing and matching of .jams files from different JAMSalpha sessions (which is pretty useful for meta-analysis).

| Curating reasonable metadata for JAMSbeta
| ------------------------------------------------------------------------------
| ![](https://github.com/johnmcculloch/JAMS_BW/wiki/wikimedia/metadata_doodle.png)

Metadata is information describing the characteristics of each sample. JAMSbeta can accept metadata either as a [LibreOffice](https://www.libreoffice.org/) (Excel) spreadsheet (.xlsx), or as tab separated text files (.tsv). There are a few rules for JAMS-format metadata.
1. A phenotype table (phenotable)

This a table mapping sample names to their characteristics. **Sample names must match their .jams files prefixes.** On the phenotable the list of sample prefixes must be under a column named "Sample". All other columns should contain any other metadata. There must be at least a Sample column and one other column, however as far as a maximum, there can be as many columns necessary or desired. The columns should all have unique names but can be named anything. Please refrain from using spaces and special characters within the metadata.  The **nature** of the data contained in each column is described in the _phenolabels_ table (see below).


| Example of a "phenotable" table |
| :-------------------: |
| ![](https://github.com/johnmcculloch/JAMS_BW/wiki/wikimedia/JAMSbeta_metawithjams.pdf) |
<p align="center">
   <i> If using a spreadsheet application such as <a href="www.libreoffice.org">LibreOffice</a> or Excel, note that phenotable is on Sheet1 and phenolabels is on Sheet2 of the same spreadsheet
   </i>
</p>

Running JAMSbeta on your .jams files paired with metadata will create an R session workspace image containing a panoply of R objects which can be used <i> ad hoc </i> for making tailored plots and analyses by the user.

Additionally, a series of standard plots in the form of relative abundance heatmaps and ordination plots can be automatically generated to guide the user in creating customized publication-quality plots.

The simple one-liner will create an .RData file in the output folder and yield PDF files containing several kinds of plots.

```bash
JAMSbeta -p NameOfProject -x metadata.xlsx -y /path/to/jamsfiles -o /path/to/output/directory -k -f -d

##Launch the swarm
swarm -g 1000 -t 72 --partition=largemem --module R --time=6:00:00 -f JAMSbeta.swarm
```

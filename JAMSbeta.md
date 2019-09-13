**JAMSbeta** allows for the comparison of microbiome samples previously analyzed by [JAMSalpha](https://github.com/johnmcculloch/JAMS_BW/wiki/JAMSalpha) . The JAMSalpha script will have yielded, for each microbiome sample, a .jams file. JAMSbeta can take several .jams files as input, and together with metadata describing the characteristics of each sample, will generate heatmaps, ordination plots and spreadsheets with the comparative statistics pertaining to the samples in the project.

| Curating reasonable metadata for JAMSbeta
| ------------------------------------------------------------------------------
| ![](https://github.com/johnmcculloch/JAMS_BW/wiki/wikimedia/metadata_doodle.png)

Metadata is information describing the characteristics of each sample. JAMSbeta can accept metadata either as a [LibreOffice](https://www.libreoffice.org/) (Excel) spreadsheet (.xlsx), or as tab separated text files (.tsv). There are a few rules for JAMS-format metadata. Metadata fed to JAMS actually comprises of two sets of information:
1. A phenotype table (phenotable)

This a table mapping sample names to their characteristics. **Sample names must match their .jams files prefixes.** On the phenotable the list of sample prefixes must be under a column named "Sample". All other columns can contain any other metadata. There can be however many columns necessary or desired. The columns can be named anything. The **nature** of the data contained in each column is described in the _phenolabels_ table (see below).

2. A phenotype class description table (phenolabels)

This is simply a table explaining what **kind** of data is in each phenotable column. Column names from the phenotable must be under a column named "Var_label", and the data class must be described in the "Var_type" column opposite. There must be a **single column with the sample prefixes**, and it must be named "Sample" on "Var_label" and described as "Sample" on "Var_type". Other columns can be named anything, and be described as one of three categories:

| Var_type | Description |
| :--------: | :----------- |
| discrete | Classes in this column are discrete, i.e. belong to distinct, non-continuous categories, such as belonging to a group, such as "cage", "health status", "day", etc. |
| continuous | The column contains numeric data which is continuous, i.e. can be interpolated between values, such as concentrations, measurements, volumes, etc. |
| subsettable | A subsettable column is necessarily a column with **discrete** data, but JAMS will be able to subset the data by each class within that column. |
| Sample | There must be a **single column with the sample prefixes**, and it must be named "Sample" on "Var_label" and described as "Sample" on "Var_type" |

| Example of a "phenotable" table | Example of a "phenolabels" table |
| :-------------------: | :-------------------: |
| ![](https://github.com/johnmcculloch/JAMS_BW/wiki/wikimedia/metadata_phenotable.png) | ![](https://github.com/johnmcculloch/JAMS_BW/wiki/wikimedia/metadata_phenolabels.png)|

<p align="center">
   <i> If using a spreadsheet application such as <a href="www.libreoffice.org">LibreOffice</a> or Excel, note that phenotable is on Sheet1 and phenolabels is on Sheet2 of the same spreadsheet
   </i>
</p>

Running JAMSbeta on your .jams files paired with metadata will create an R session workspace image containing a panoply of R objects which can be used <i> ad hoc </i> for making tailored plots and analyses by the user.

Additionally, a series of standard plots in the form of relative abundance heatmaps and ordination plots can be automatically generated to guide the user in creating customized publication-quality plots.

The simple one-liner will create an .RData file in the output folder and yield PDF files containing several kinds of plots.
```
JAMSbeta -p NameOfProject -x metadata.xlsx -y /path/to/jamsfiles -o /path/to/output/directory -k -f -d
```

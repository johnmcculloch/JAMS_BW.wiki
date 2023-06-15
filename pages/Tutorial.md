# Tutorials #
## Isolates from NCBI

On your **local** computer, which has JAMS [installed](https://github.com/johnmcculloch/JAMS_BW/wiki/Installing_JAMS_on_Biowulf) and up-to-date, launch an R session and load JAMS. We will be using the make_metadata_from_taxtable function to retrieve all of the information from NCBI of the taxa we want (which in this case is everything within the family Muribaculaceae).

```R
library(JAMS)
make_metadata_from_taxtable(taxlvlinterest = "Family", taxainterest = "f__Muribaculaceae", nobs = TRUE, assembly_upto = NULL, metadatafn = "Muribaculaceae_GenBank.xlsx")
```
Exit R and you should now have an Excel file that looks like the following:
 ![](https://github.com/johnmcculloch/JAMS_BW/wiki/wikimedia/Isolate_Excel.png)

Log onto your **HPC** and copy the assembly
column into a list. This list will give JAMS the NCBI GCA accession assembly numbers we want it to download:

```bash
##Make a new folder where you typically perform analysis. For me on Biowulf that is my data folder.

cd /data/$USER/Muribaculaceae_JAMS
##Enter in your copied GCA numbers, then save and exit nano
nano GCA.list

##Enter these GCA number from the Excel
GCA_001688845.2
GCA_002201515.1
GCA_003024845.1
GCA_003024855.1
GCA_004792675.1
GCA_004793655.1
GCA_009856815.1
GCA_016696845.1
GCA_910573945.1
GCA_910574925.1
GCA_910576605.1
GCA_002159585.1
GCA_002159555.1
GCA_003024805.1
GCA_910575715.1
GCA_910573965.1
GCA_003024925.1
GCA_003024815.1
GCA_004793735.1
GCA_004803915.1
GCA_004803695.1
GCA_004766125.1
GCA_004803935.1
GCA_005304985.1
GCA_008728965.1
GCA_009696565.1
GCA_009676955.1

##Check the number of lines with the command below.
wc -l GCA.list
##Expected number of lines below
27
```
Now we are ready to create our JAMSalpha swarm. Depending on the size of the database you have (mine is 179Gb) it is recommended to **not** run JAMSalpha interactively, but rather launch a swarm:

```bash
##Get on an interactive session
sinteractive --mem=16G --cpus-per-task=8 --gres=lscratch:50

##Source your bash profile
~/.bash_profile

##Load your JAMS conda environment
getjams

##Load module R on biowulf
module load R

##Make JAMS swarm file
JAMSmakeswarm -a GCA.list -A isolate -H none -d /path/to/JAMSdb -s MuribaculaceaeJAMS.swarm

##Check to make sure everything is in order with your swarm. Output should look like what is printed below:
head -n 2  MuribaculaceaeJAMS.swarm

JAMSalpha -a GCA_001688845.2 -d /path/to/JAMSdb -A isolate -o /data/$USER/Muribaculaceae_JAMS -H none -p GCA001688845
JAMSalpha -a GCA_002201515.1 -d /path/to/JAMSdb -A isolate -o /data/$USER/Muribaculaceae_JAMS -H none -p GCA002201515

##Now Launch the swarm file
swarm -g 246 -t 56 --time 22:00:00  --module R,samtools --logdir logfiles/ -f MuribaculaceaeJAMS.swarm
```


Take note, **DO NOT** launch more than 40 JAMSalpha for **isolates** at one time. We have 27 so our swarm is fine as above.

Now, have a tea and check back in 2 hours. After your job finishes, you should have the following for each sample:

1. A folder containing all the JAMSalpha files pertaining to the sample. This folder is named by the sample prefix followed by JAMS (ex: GCA001688845_JAMS)
2. A tarball of the JAMSalpha sample folder described above, named by the prefix followed by JAMS.tar.gz (ex: GCA001688845_JAMS.tar.gz)
3. A .jams file, which is the only file that must be used for beta-analysis using the JAMSbeta executable (ex: GCA001688845.jams)
4. A .log file, which contains information about the job and the commands ran (ex: GCA001688845_JAMS.log)
5. A pdf file with the complete report for the JAMSalpha analysis [(ex: GCA001688845_JAMSalpha_report.pdf)](https://github.com/johnmcculloch/JAMS_BW/wiki/wikimedia/GCA001688845_JAMSalpha_report.pdf).
6. An Excel file with all information (functional and taxonomical) related to the sample [(ex: GCA001688845_feature_tables.xlsx)](https://github.com/johnmcculloch/JAMS_BW/wiki/wikimedia/GCA001688845_feature_tables.xlsx)


```bash
##Will list the files for the sample GCA001688845:
ls GCA001688845*

GCA001688845_feature_tables.xlsx    
GCA001688845.jams  
GCA001688845_JAMSalpha_report.pdf
GCA001688845_JAMS.log   
GCA001688845_JAMS.tar.gz    
GCA001688845_JAMS


##Let's take a look into our GCA001688845_JAMS folder
tree -a GCA001688845_JAMS


GCA001688845_JAMS
├── blast.out
├── GCA001688845_16SrRNA.fna
├── GCA_001688845.2.fasta
├── GCA001688845_assemblystats.rds
├── GCA001688845_contigsdata.rds
├── GCA001688845_contigs.fasta
├── GCA001688845_featuredata.rds
├── GCA001688845_featuredose.rds
├── GCA001688845_interproscanoutput.rds
├── GCA001688845_LKTdose.rds
##Contains the project information
├── GCA001688845_projinfo.rds
##All files from PROKKA analysis (see https://github.com/tseemann/prokka for help)
├── GCA001688845_PROKKA
│   ├── GCA001688845.bed
│   ├── GCA001688845.err
│   ├── GCA001688845.faa
│   ├── GCA001688845.ffn
│   ├── GCA001688845.fna
│   ├── GCA001688845.fsa
│   ├── GCA001688845.gbk
│   ├── GCA001688845.gff
│   ├── GCA001688845.log
│   ├── GCA001688845.sqn
│   ├── GCA001688845.tbl
│   ├── GCA001688845.tsv
│   └── GCA001688845.txt
├── GCA001688845_taxa_16S_cons.rds
├── GCA001688845_TNF_contigs.rds
├── GCA001688845_TNF_features.rds
├── GCA001688845_ucobias.rds
├── iprocommand.txt
##This RData session will allow you to explore any intermediate objects created during JAMSalpha.
└── .RData

```

Our JAMSalpha run has been successful. Time to launch JAMSbeta. First, we need to copy the metadata file we generated earlier from our local computer to our HPC:

```bash
rsync -azvh Muribaculaceae_GenBank.xlsx /your/supercomputer/address:/data/$USER/Muribaculaceae_JAMS
```

Now it's time to launch our JAMSbeta:

```bash
##Get on an interactive session
sinteractive --mem=16G --cpus-per-task=8 --gres=lscratch:50

##Source your bash profile
~/.bash_profile

##Load your JAMS conda environment
getjams

##Load module R on biowulf
module load R

##Change into our analysis directory
cd /data/$USER/Muribaculaceae_JAMS

##Create the following JAMSbeta within nano
nano IsolateJAMSbeta.swarm

##Put this into nano
JAMSbeta -p MuribaculaceaeGenBank -x Muribaculaceae_GenBank.xlsx -y /data/$USER/Muribaculaceae_JAMS -n LKT,Product,ECNumber,Pfam,Interpro,resfinder,PRINTS,GO

##Exit nano and launch the swarm file
swarm -g 1000 -t 72 --partition=largemem --module R --time=6:00:00 -f IsolateJAMSbeta.swarm
```

After your JAMSbeta session has finished, you should have a .RData session. We can use the JAMSbeta plotting functions to make an assortment of plots and explore our dataset. Copy this R session onto your local computer and open an R session:

```bash
rsync -azvh /your/supercomputer/address:/data/$USER/Muribaculaceae_JAMS/.RData $HOME/Muribaculaceae_JAMS/

cd $HOME/Muribaculaceae_JAMS/

##Open an R session (or R studio at your own risk)
R
```



```R
library(JAMS)

##Let's explore which analysis we have completed within our list of JAMS-styled SummarizedExperiment objects for each analysis.
names(expvec)

##Which is expected given our input for -n in our JAMSbeta command above
[1] "LKT"       "ECNumber"  "Product"   "Pfam"      "PRINTS"    "Interpro"
[7] "GO"        "resfinder"

##Let's take a closer look at our Product SummarizedExperiment
expvec$Product

class: SummarizedExperiment
dim: 1925 27
metadata(4): TotalBasesSequenced TotalBasesSequencedinAnalysis analysis
  ctable
assays(2): BaseCounts GeneCounts
rownames(1925): hypothetical protein TonB-dependent receptor P3 ...
  tRNA-Val(gac) tRNA-Val(aac)
rowData names(2): Accession Description
colnames(27): GCA001688845 GCA002201515 ... GCA009696565 GCA009676955
colData names(18): Sample assembly_accession ... Isolate_Genus
  Isolate_LKT

##Export the informatin above into Excel with the following:
export_expvec_to_XL(expvec=expvec, usefulexp= "Product", filename="Muribaculaceae_Product.xlsx")


## Lets explore our pheno object which consists of the phenotable portion of our metadata. This information should be the same as the colData for our expvec$Product

head(pheno)

```
The command above should give us the following output:

![](https://github.com/johnmcculloch/JAMS_BW/wiki/wikimedia/pheno_example.png)

Our pheno contains the metadata information related to our samples, and we can utilize the object to explore the metadata variables available, subset when only certain variable are wanted, etc.

Let's move onto plotting with the JAMSplotting functions.

First, we can explore our data with an ordination plot. The algorith we will be using is tUMAP, 

```R


### Lets make an ordination plot with our Product analysis using all of our samples
##  First open a pdf

pdf("Muribaculaceae_Species_Analysis.pdf", paper = "a4r")

##  Then use the JAMS plot ordination function (See documenation for more help if needed)


plot_Ordination(ExpObj = expvec$Product, applyfilters = NULL, assay_for_matrix = "BaseCounts", algorithm = "tUMAP", distmethod = "bray", compareby = "NCBI_LKT", colourby = "Isolate_Genus", shapeby = "NCBI_LKT", use_letters_as_shapes = TRUE, textby = "infraspecific_name", ellipseby = NULL, dotsize = 2, permanova = TRUE, plotcentroids = FALSE, highlight_centroids = TRUE, show_centroid_distances = FALSE, grid = FALSE, forceaspectratio = 1)

dev.off()




plot_relabund_heatmap(ExpObj = expvec$Product, hmtype = "exploratory",
    samplesToKeep = NULL, featuresToKeep = NULL,
    assay_for_matrix = "GeneCounts",
    applyfilters = NULL, featcutoff = NULL, GenomeCompletenessCutoff = NULL, PPM_normalize_to_bases_sequenced = TRUE, scaled = FALSE,
    subsetby = NULL, compareby = NULL, showonlypbelow = NULL, ntop = 80,
    colcategories = c("Isolate_Genus", "NCBI_LKT"),
    splitcolsby = NULL, ordercolsby = NULL, textby = "infraspecific_name",
    cluster_samples_per_heatmap = FALSE, cluster_features_per_heatmap = FALSE,
    label_samples = TRUE, cluster_rows = TRUE, max_rows_in_heatmap = 80, maxnumheatmaps = NULL, no_underscores = TRUE,
    showGram = FALSE, show_GenomeCompleteness = TRUE,
    addtit = "Showing only top 80 gene differences")


pdf("PA_Muribaculaceae_Species_Analysis.pdf", paper = "a4r")


subset(pheno, Isolate_Genus %in% c("g__Muribaculum","g__Paramuribaculum"))$Sample -> intestinalesamps
subset(pheno, Isolate_LKT %in% c("LKT__s__Muribaculum_intestinale","LKT__s__Paramuribaculum_intestinale"))$Sample -> intestinalesamps


        plot_relabund_heatmap(ExpObj = expvec$GO, hmtype = "exploratory",
            samplesToKeep = intestinalesamps, featuresToKeep = NULL, hmasPA = TRUE,
            assay_for_matrix = "GeneCounts",
            applyfilters = NULL, featcutoff = NULL, GenomeCompletenessCutoff = NULL, PPM_normalize_to_bases_sequenced = TRUE, scaled = FALSE,
            subsetby = NULL, compareby = NULL, showonlypbelow = NULL, ntop = 800,
            colcategories = c("Taxa"),
            splitcolsby = NULL, ordercolsby = NULL, textby = NULL,
            cluster_samples_per_heatmap = FALSE, cluster_features_per_heatmap = FALSE,
            label_samples = TRUE, cluster_rows = FALSE, max_rows_in_heatmap = 80, maxnumheatmaps = NULL, no_underscores = TRUE,
            showGram = FALSE, show_GenomeCompleteness = TRUE,
            addtit = "Showing only top 80 gene differences")



        plot_relabund_heatmap (ExpObj = NULL, glomby = NULL, hmtype = NULL, samplesToKeep = NULL, featuresToKeep = NULL, subsetby = NULL, compareby = NULL, invertbinaryorder = FALSE, hmasPA = FALSE, threshPA = 0, ntop = NULL, splitcolsby = NULL, cluster_column_slices = TRUE, column_split_group_order = NULL, ordercolsby = NULL, cluster_samples_per_heatmap = TRUE, cluster_features_per_heatmap = FALSE, colcategories = NULL, textby = NULL, label_samples = TRUE, cluster_rows = TRUE, max_rows_in_heatmap = 50, applyfilters = "light", featcutoff = NULL, GenomeCompletenessCutoff = NULL, discard_SDoverMean_below = NULL, maxl2fc = NULL, minl2fc = NULL, fun_for_l2fc = "geom_mean", adj_pval_for_threshold = FALSE, showonlypbelow = NULL, showpval = TRUE, showroundedpval = TRUE, showl2fc = TRUE, showGram = FALSE, show_GenomeCompleteness = TRUE, addtit = NULL, assay_for_matrix = "BaseCounts", normalization = "relabund", asPPM = TRUE, PPM_normalize_to_bases_sequenced = FALSE, scaled = FALSE, cdict = NULL, maxnumheatmaps = NULL, numthreads = 1, statsonlog = FALSE, ignoreunclassified = TRUE, returnstats = FALSE, class_to_ignore = "N_A", no_underscores = FALSE)


dev.off()
```

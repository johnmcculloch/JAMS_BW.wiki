# JAMSbeta Tutorial #
## Example data included in the JAMS package

On your **local** computer, ensure you have the latest version of the JAMS R package:

If this is your first installation of JAMS, do this:
```bash
mkdir -p $HOME/bin
cd $HOME/bin
git clone https://github.com/johnmcculloch/JAMS_BW.git
cd JAMS_BW
#Make a nice cup of tea whilst you wait for the command below to finish installing JAMS
./JAMSinstaller_BW --install
```

If you have the JAMS R package installed already and want to only update it, just git pull and relaunch the installer:
```bash
cd $HOME/bin/JAMS_BW
git pull
./JAMSinstaller_BW --install
```

After following the above, you should now be able to launch an R session and write
```R
library(JAMS)
```
and the package JAMS will load onto your R session.

Now, let's load the example data:
```R
data(expvec_MR50)
# The "expvec_MR50" object is a named list with each element containing a JAMS analysis space.
# Check which analysis spaces are available, for example LKT (taxonomy), Product (gene annotation), ECNumber (Enzymes), GO (Gene Ontology), etc.
names(expvec_MR50)

#It is useful to extract the sample metadata into a standalone object for inspection.
#We'll call the metadata contained in the SummarizedExperiment objects "pheno".
pheno <- as.data.frame(colData(expvec_MR50$LKT))
```

Have a look at the structure of the metadata. The column names of the dataframe represent which samples belong to which intervention group and which timepoint, as illustrated below:
| MR50 sample dataset structure
| ------------------------------------------------------------------------------
| ![](https://github.com/johnmcculloch/JAMS_BW/wiki/wikimedia/MR50_design.png)

### Let's start plotting!
Tip: The most practical way of obtaining publication-quality plots using the JAMS package is to dump plots to a pdf file with landscape orientation like so:
```R
pdf("My_plot_name.pdf", paper = "a4r")
#[Call one or more JAMS plotting function here]
dev.off()
```



#### Ordination plots
Let's start off by plotting all samples on a main ordination plot and see where they fall
```R
pdf("Main_Ordination_plot.pdf", paper = "a4r")

plot_Ordination(ExpObj = expvec_MR50[["LKT"]], subsetby = NULL, applyfilters = "moderate",
algorithm = "tUMAP", distmethod = "bray", compareby = "Treatment", connectby = NULL, connection_orderby = NULL,
colourby = "Treatment", shapeby = "Timepoint", use_letters_as_shapes = FALSE,
textby = "Timepoint_days", ellipseby = NULL, dotsize = 2.5, permanova = TRUE,
plotcentroids = FALSE, grid = FALSE, forceaspectratio = 1)

dev.off()
```
[Main_Ordination_plot.pdf](../wiki/pdfs/Main_Ordination_plot.pdf)

In order to better evaluate how the microbiomes evolve over time after treatment, we can use the "subsetby" argument to generate multiple plots, one for each timepoint. Furthermore, we can put everything in a loop and plot using different analysis spaces.

```R
pdf("Example_Ordination_plots.pdf", paper = "a4r")
#Because plot_Ordination is ggplot2 based, don't forget to print() when using a for loop.
for (anal in names(expvec_MR50)){
    print(plot_Ordination(ExpObj = expvec_MR50[[anal]], subsetby = "Timepoint_days", applyfilters = "moderate",
    algorithm = "tUMAP", distmethod = "bray", compareby = "Treatment", connectby = NULL, connection_orderby = NULL,
    colourby = "Treatment", shapeby = "Vancomycin_used", use_letters_as_shapes = FALSE, textby = "Mouse_number",
    ellipseby = NULL, dotsize = 2.5, permanova = TRUE,
    plotcentroids = TRUE, highlight_centroids = TRUE, show_centroid_distances = TRUE,
    grid = FALSE, forceaspectratio = 1, addtit = paste("Analysis space:", anal)))
}
dev.off()
```
[Example_Ordination_plots.pdf](../wiki/pdfs/Example_Ordination_plots.pdf)



#### Alpha diversity plots
The alpha diversity measures of samples can be easily obtained by using the plot_alpha_diversity function. Putting it in a loop will generate a plethora of useful information regarding alpha diversity.

```R
pdf("Example_Alpha_diversity_plots.pdf", paper = "a4r")
for (anal in names(expvec_MR50)){
    print(plot_alpha_diversity(ExpObj = expvec_MR50[[anal]], measures = c("Observed", "Chao1", "InvSimpson", "GeneCount"),
    stratify_by_kingdoms = TRUE, glomby = NULL, samplesToKeep = NULL, featuresToKeep = NULL,
    subsetby = "Timepoint_days", compareby = "Treatment", compareby_order = c("none", "vancomycin", "vancomycin+neomycin"),
    colourby = NULL, shapeby = NULL, fillby = NULL, pairby = NULL, connectby = NULL,
    facetby = NULL, wrap_facet = FALSE, overlay_boxplot = FALSE,
    addtit = paste("Analysis space:", anal), signiflabel = "p.format", returnstats = FALSE))
}
dev.off()
```
[Example_Alpha_diversity_plots.pdf](../wiki/pdfs/Example_Alpha_diversity_plots.pdf)



#### Heatmaps
Whilst ordination plots give an idea of the overall feature profile similarity between samples, they say nothing about which features are significantly different across sample groups. For investigating this, we can use the plot_relabund_heatmap function.

For a "comparative" heatmap, p-values will be calculated between groups found in the metadata column name passed to the "compareby" argument. Note that in the example below, we are using a loop with comparison first by Treatment group then by Vancomycin_used groups. Also, the next nested loop will set whether the feature relative abundances should be scaled or not for plotting on the heatmap. Finally we are doing all this for every analysis space present in the SummarizedExperiment object list (expvec).

```R
pdf("Example_Heatmaps.pdf", paper = "a4r")
for (anal in names(expvec_MR50)){
    for (cmp in c("Treatment", "Vancomycin_used")){
        for (sca in c(FALSE, TRUE)){
            plot_relabund_heatmap(ExpObj = expvec_MR50[[anal]], glomby = NULL, hmtype = "comparative",
            samplesToKeep = NULL, featuresToKeep = NULL,
            applyfilters = "moderate", featcutoff = NULL, GenomeCompletenessCutoff = NULL, PPM_normalize_to_bases_sequenced = TRUE,
            scaled = sca,
            subsetby = "Timepoint", compareby = cmp, invertbinaryorder = TRUE, showonlypbelow = 0.05, adj_pval_for_threshold = TRUE, ntop = NULL,
            colcategories = c("Treatment", "Vancomycin_used", "Neomycin_used"),
            splitcolsby = cmp, ordercolsby = NULL, textby = "Mouse_number",
            cluster_samples_per_heatmap = TRUE, cluster_features_per_heatmap = TRUE,
            label_samples = TRUE, cluster_rows = TRUE, max_rows_in_heatmap = 60, maxnumheatmaps = 1, no_underscores = TRUE,
            showGram = TRUE, show_GenomeCompleteness = TRUE,
            addtit = paste("Analysis space:", anal))
        }
    }
}
dev.off()
```
[Example_Heatmaps.pdf](../wiki/pdfs/Example_Heatmaps.pdf)


From the example above, you may have noticed that for the "Product" analysis space (primary functional annotation of individual genes in the metagenome), there are way too many features that cross the threshold of significance. This is expected, as gene relative abundance is a reflection of the relative abundance of the bacterial species which bear these genes.

Perhaps a more informative test would be to look at gene presence/absence across samples. For this, we set assay_for_matrix = "GeneCounts", and hmtype = "PA", so we can get a heatmap of number of genes present/absent with a p-value calculated using Fisher's exact test yieling also an odds ratio:

```R
#Because we only want to compare two groups, get a vector with the relevant sample names. This vector object can then be passed to samplesToKeep in any JAMS plotting function.

Samples_None_Vanco <- subset(pheno, Treatment %in% c("none", "vancomycin"))[]$Sample

pdf("Example_Gene_Presence_Absence_Heatmap.pdf", paper = "a4r")
    plot_relabund_heatmap(ExpObj = expvec_MR50[["Product"]], glomby = NULL,
    assay_for_matrix = "GeneCounts", hmtype = "PA",
    samplesToKeep = Samples_None_Vanco, featuresToKeep = NULL,
    applyfilters = NULL, featcutoff = NULL, GenomeCompletenessCutoff = NULL, PPM_normalize_to_bases_sequenced = TRUE,
    scaled = FALSE,
    subsetby = "Timepoint", compareby = cmp, invertbinaryorder = FALSE, showonlypbelow = 0.05, adj_pval_for_threshold = FALSE, ntop = NULL,
    colcategories = c("Treatment", "Vancomycin_used", "Neomycin_used"),
    splitcolsby = "Vancomycin_used", column_split_group_order = c("Not_Used", "Used"), ordercolsby = NULL, textby = "Mouse_number",
    cluster_samples_per_heatmap = TRUE, cluster_features_per_heatmap = TRUE,
    label_samples = TRUE, cluster_rows = TRUE, max_rows_in_heatmap = 60, maxnumheatmaps = 1, no_underscores = TRUE,
    showGram = FALSE, show_GenomeCompleteness = TRUE,
    addtit = NULL)
dev.off()
```
[Example_Gene_Presence_Absence_Heatmap.pdf](../wiki/pdfs/Example_Gene_Presence_Absence_Heatmap.pdf)


Notice that in the example above, on Day 56, the feature "2-methylcitrate dehydratase" is conspicuously absent in the vancomycin used group. We can find out which LKTs are responsible for the presence of this gene in samples. We can use the plot_relabund_features function to plot a boxplot of this exact feature (2-methylcitrate dehydratase) across sample groups and then stratify these into the contributing taxa for only this specific functional feature.

```R
pdf("Example_Functional_Boxplot.pdf", paper = "a4r")
    plot_relabund_features(ExpObj = expvec_MR50[["Product"]], glomby = NULL,
    samplesToKeep = subset(pheno, Timepoint_days == "56")[]$Sample,
    featuresToKeep = "2-methylcitrate dehydratase",
    subsetby = NULL, compareby = "Treatment", compareby_order = c("none", "vancomycin", "vancomycin+neomycin"),
    fillby = NULL, shapeby = NULL, facetby = NULL, wrap_facet = FALSE, overlay_boxplot = FALSE,
    applyfilters = NULL, adjustpval = FALSE, PPM_normalize_to_bases_sequenced = TRUE, stratify_by_taxlevel = "LKT",
    log2tran_main_plot = FALSE, log2tran_strat_plot = TRUE, maxnumtaxa = 25, horizontal = TRUE, plot_points_on_taxonomy = TRUE)
dev.off()
```
[Example_Functional_Boxplot.pdf](../wiki/pdfs/Example_Functional_Boxplot.pdf)

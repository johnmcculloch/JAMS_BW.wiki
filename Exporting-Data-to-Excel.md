> [!WARNING]
> Using this function without setting explicit filtering or feature cutoffs means no features are filtered. For taxonomic data this will include a large amount of low-confidence features. Use with caution.

# Overview

JAMS allows you to perform a comprehensive array of statistical analyses and plotting, from the JAMS2-compatible SummarizedExperiment objects (expvec). Accordingly, we recommend that you perform your analysis in-house with the provided functions in this package. However, if you must obtain a counts table in a spreadsheet format, we **strongly** encourage you to utilize the `export_expvec_to_XL` function, which will safely export the SummarizedExperiment objects to an Excel spreadsheet. This function will ensure that unfiltered noise or un-normalized values are not inadvertently exported, confusing analysis.



What this function does is:
1. Takes your expvec (or a single SEobj) and runs it through `filter_experiment` internally using whatever filtering settings you've specified. 
2. Detects which assay tables are present in the results and exports each one as its own Excel page within the same file.
3. Exports the feature table for each analysis space as an additional tab in your Excel file.
4. Prepends a Metadata tab with your sample-level colData (Optional).

<br>

## Example

```export_expvec_to_XL(SEobj = expvec$ConsolidatedGenomeBin, filename = NULL, applyfilters = "light", normalization = c("relabund", "clr"),PPM_normalize_to_bases_sequenced = TRUE, includemetadata = TRUE, returncounts = FALSE)```

You should obtain with this a single Excel file with filtered features with BaseCounts (raw) on a tab, relative abundance (PPM) on another, and CLR transform in another.

<br>

## Output Structure

Each assay is exported as its own tab, named `<AnalysisSpace>`_`<AssayName>` (e.g., LKT_PPM, LKT_GenomeCompleteness).  A `<AnalysisSpace>`_featuretable tab is also exported for each analysis space, containing row annotation data.

> Tab naming note: "ConsolidatedGenomeBin" is automatically abbreviated to "CGB" in tab names and all tab names are truncated to 29 characters due to Excel character limits.

<br>

## Function Arguments
| Argument | Default | Description |
|----------|---------|-------------|
| `expvec` | `NULL` | List of JAMS-style SummarizedExperiment objects |
| `expvec_analysis_spaces` | `NULL` | Name(s) of SE objects to export; if NULL, exports all |
| `SEobj` | `NULL` | Single SE object. If passed, expvec is ignored |
| `filename` | `NULL` | Output Excel filename; auto-generated if NULL |
| `samplesToKeep` | `NULL` | Samples to retain |
| `featcutoff` | `NULL` → `c(0,0)` | Min relative abundance filter (PPM, % of samples) |
| `GenomeCompletenessCutoff` | `NULL` → `c(0,0)` | Min genome completeness filter (%, % of samples) |
| `applyfilters` | `NULL` | Shorthand filter preset: "light", "moderate", or "stringent". Custom values can be input in `featcutoff` and `GenomeCompletenessCutoff` |
| `normalization` | `c("relabund", "clr")` | Normalization method. `"relabund"` for PPM, `"clr"` for CLR-transformed, or both. |
| `PPM_normalize_to_bases_sequenced` | `TRUE` | Normalize non-taxonomic features to total bases sequenced |
| `includemetadata` | `TRUE` | Include a metadata tab in the Excel file |
| `returncounts` | `FALSE` | If TRUE, also returns the data as an R object |



<br>

## Filtering Presets
### Taxonomic Analysis Spaces
| Preset | featcutoff | GenomeCompletenessCutoff | minl2fc |
|--------|-------------|---------------------------|-----------|
| "light" | c(50, 5) | c(5, 5) | 1 |
| "moderate" | c(250, 15) | c(10, 5) | 1 |
| "stringent" | c(2000, 15) | c(30, 10) | 2 |

### Functional Analysis Spaces
| Preset | featcutoff | minl2fc |
|--------|-------------|-----------|
| "light" | c(0, 0) | 1 |
| "moderate" | c(5, 5) | 1 |
| "stringent" | c(50, 15) | 2.5 |


<br>
<br>


## Changes from previous versions
1. `asPPM` has been removed. Replace `asPPM = TRUE` with `normalization = "relabund"` for PPM, or `normalization = "clr"` for CLR-transformed values. If you were using `asPPM = FALSE` to obtain raw counts, please note that BaseCounts are now exported automatically as their own tab - no argument is needed.
2. `usefulexp` was renamed to `expvec_analysis_spaces`. This will not trigger an error, but will output the wrong data. Please ensure you are using `expvec_analysis_spaces`.
3. `PctFromCtgscutoff` was removed. Anyone explicitly passing this will get an error.  

<br>

> [!NOTE]
> Further documentation for this function can be obtained by entering the command `?export_expvec_to_XL` into your R terminal with the JAMS library loaded.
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

Now, let's load the example data and extract the metadata:
```R
data(expvec_MR50)
class(expvec_MR50)
names(expvec_MR50)

#We'll call the metadata contained in the SummarizedExperiment objects "pheno".
pheno <- as.data.frame(colData(expvec_MR50$LKT))
```

Have a look at the structure of the metadata. The column names of the dataframe represent which samples belong to which intervention group and which timepoint, as illustrated below:
| MR50 sample dataset structure
| ------------------------------------------------------------------------------
| ![](https://github.com/johnmcculloch/JAMS_BW/wiki/wikimedia/MR50_design.png)

### Let's start plotting

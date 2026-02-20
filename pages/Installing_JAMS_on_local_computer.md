# [WARNING]
> **This page is deprecated and no longer maintained.** You may find this page useful for context, or installing previous versions of JAMS. For current installation and usage instructions, please see the [JAMS2 Recipe and Best Practices](https://github.com/johnmcculloch/JAMS_BW/wiki/JAMS2_recipe_and_best_practices) page.



***
&nbsp;

&nbsp;

&nbsp;

## How to get JAMS running on your Local computer
JAMS_BW assumes basic knowledge of Unix and R, so please seek help if you need so before continuing.

JAMS on a local computer is intended for analysis of JAMSbeta .RData generated from an HPC, **NOT for launching either JAMSalpha or JAMSbeta**. We are not responsible for any ill-fated consequences which stem from deviations.

Please Note: **JAMS does not support Windows operating systems**. You will need either a Mac or Linux machine to continue.

1) First make sure your OS is up-to-date.

2) Next we are going to install a [package manager](https://github.com/conda-forge/miniforge#mambaforge). Follow the hyperlink above and install the correct version of Mambaforge for your OS. Open a terminal and find where mamba installed to. Run the file and complete the installation as such below:
```bash
./Mambaforge-/your/OS/here.sh
```

3) Install R with mamba

```bash
mamba install R
```

4) Install [JAMS](https://github.com/johnmcculloch/JAMS_BW)


```bash
cd $HOME
mkdir bin
cd bin
git clone https://github.com/johnmcculloch/JAMS_BW.git
cd JAMS_BW
#Make a nice cup of tea whilst you wait for the command below.
./JAMSinstaller_BW --install
```

After following the above, you should now be able to launch an R session and write
```R
library(JAMS)
```
and the package JAMS will load onto your R session. To analysis a JAMSbeta .RData, be sure to load the JAMS package before attempting to use any of the JAMS plotting functions. 

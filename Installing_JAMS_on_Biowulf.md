# [WARNING]
> **This page is deprecated and no longer maintained.** You may find this page useful for context, or installing previous versions of JAMS. For current installation and usage instructions, please see the [JAMS2 Recipe and Best Practices](https://github.com/johnmcculloch/JAMS_BW/wiki/JAMS2_recipe_and_best_practices) page.


***
&nbsp;



## How to get JAMS running on your Biowulf account
JAMS_BW assumes basic knowledge of Unix, Biowulf and R, so please see the [Biowulf tutorial](https://hpc.nih.gov/docs/userguide.html) and an [R tutorial](https://cran.r-project.org/doc/contrib/Paradis-rdebuts_en.pdf) for help before attempting installation and use.


Hop on to an interactive node for installation:
```bash
sinteractive --mem=32G --cpus-per-task=8 --gres=lscratch:20
```

Git or pull clone JAMS_BW

```bash
mkdir -p $HOME/bin
cd $HOME/bin
git clone https://github.com/johnmcculloch/JAMS_BW.git
```

Create this folder in your data folder
```bash
mkdir -p /data/$USER/rlibs
```

Add this to your .bash_profile
```bash
echo 'export R_LIBS=/data/$USER/rlibs' >> $HOME/.bash_profile
```

Install the JAMS_BW package using Biowulf's R (as this is an R package)

```bash
module load R
cd $HOME/bin/JAMS_BW
./JAMSinstaller_BW --install
module unload R
```

Install conda on Biowulf if you don't have it already:
```bash
source $HOME/.bash_profile
cd /data/$USER
export TMPDIR=/lscratch/$SLURM_JOB_ID
##Getting conda, skip this if you already have conda
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh -p /data/$USER/conda -b
rm Miniconda3-latest-Linux-x86_64.sh
#Source your conda
source /data/$USER/conda/etc/profile.d/conda.sh

##Create your jams conda environment
conda create --no-channel-priority -c conda-forge -c bioconda -n jams prokka kraken2 spades trimmomatic bowtie2 seqtk bedops sra-tools samtools megahit bedtools bedops=2.4.39 metabat2

```

Now add these lines to your $HOME/.bash_profile on Biowulf (because who is going to type it each time)

```bash
#Source your bash profile
$HOME/.bash_profile
export R_LIBS=/data/$USER/rlibs

#Now each time you want the jams environment type: getjams

alias getjams='source /data/$USER/conda/etc/profile.d/conda.sh; conda activate jams'
```
## Download JAMSdb

Download a JAMS-formatted database to your /data/
$USER folder on Biowulf.

Check out the [JAMSalpha](https://github.com/johnmcculloch/JAMS_BW/wiki/JAMSalpha.md) page if you'd like another database other than the most recent database.

BE ADVISED THAT THIS WILL TAKE ~200 GB OF SPACE SO YOU NEED AT LEAST DOUBLE THAT TO DOWNLOAD AND THEN EXTRACT.

```bash
##Make a directory for your database and wget it
mkdir -p /data/$USER/JAMSdb
cd /data/$USER/JAMSdb
wget https://hpc.nih.gov/~mccullochja/JAMSdb202212.tar.gz
wget https://hpc.nih.gov/~mccullochja/JAMSdb202212.tar.gz.md5

#Check download is ok
md5sum JAMSdb202212.tar.gz

#If ok, extract the folder
tar -zxvf JAMSdb202212.tar.gz
```
## Test installation

So now that you've gotten everything, so far... so, let's test our installation with a swarm and exit the interactive session. Check out [JAMSalpha](https://github.com/johnmcculloch/JAMS_BW/wiki/JAMSalpha.md) for help if you can't tell what all the options are in our test swarm!

```bash
#Get off the interactive session
exit
#Make our test swarm
echo 'JAMSalpha -g SRR18970152 -d /data/$USER/JAMSdb/JAMSdb202201 -p StaphTest -A isolate -n -b 100000000' > JAMStest.swarm
#VERY IMPORTANT activate conda for JAMS BEFORE swarm launching
getjams
module load R
##Okay now its safe to launch
#You can set your partition as you wish, however that's up to you
swarm -g 246 -t 56 --time 22:00:00  --module R,samtools -f  JAMStest.swarm
```

Well wasn't that fun! After the swarm has run and finished, you should have gotten a jams file StaphTest.jams, a pdf with a report and a tarball for the entire folder.

As a general rule for launching your alpha swarms use the following command

# When launching JAMSalpha use:
```bash
##always get your JAMS conda environment before launching!
getjams
module load R
swarm -g 246 -t 56 --time 22:00:00  --module R,samtools  --partition ccr,norm --logdir logfiles/ --maxrunning 15 -f JAMS.swarm
```

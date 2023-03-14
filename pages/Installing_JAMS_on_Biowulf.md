## How to get JAMS running on your Biowulf account

Hello BAdger


Get on an "old" node - to install everything is more stable if compiled on the oldest hardware:
```bash
sinteractive --mem=32G --cpus-per-task=8 --constraint=x2650 --gres=lscratch:20
```

Git or pull clone JAMS_BW
```bash
mkdir -p $HOME/bin
cd $HOME/bin
git clone https://github.com/johnmcculloch/JAMS_BW.git
```
Add this to your .bash_profile
```bash
mkdir -p /data/$USER/rlibs
echo 'export R_LIBS=/data/$USER/rlibs' >> $HOME/.bash_profile
```

Install the R package using Biowulf's R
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
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh -p /data/$USER/conda -b
rm Miniconda3-latest-Linux-x86_64.sh
source /data/$USER/conda/etc/profile.d/conda.sh
conda create --no-channel-priority -c conda-forge -c bioconda -n jams prokka kraken2 spades trimmomatic bowtie2 seqtk sra-tools samtools megahit bedtools bedops=2.4.39 metabat2
```

Now add these lines to your $HOME/.bash_profile on Biowulf
```bash
echo alias getjams=\'source /data/$USER/conda/etc/profile.d/conda.sh\; conda activate jams\' >> $HOME/.bash_profile
```

Download a JAMS-formatted database to your /data/
$USER folder on Biowulf.

BE ADVISED THAT THIS WILL TAKE ~100 GB OF SPACE SO YOU NEED AT LEAST DOUBLE THAT TO DOWNLOAD AND THEN EXTRACT.

```bash
mkdir -p /data/$USER/JAMSdb
cd /data/$USER/JAMSdb
wget https://hpc.nih.gov/~mccullochja/JAMSdb202201.tar.gz
wget https://hpc.nih.gov/~mccullochja/JAMSdb202201.tar.gz.md5

#Check download is ok
md5sum JAMSdb202201.tar.gz

#If ok, extract the folder
tar -zxvf JAMSdb202201.tar.gz
```

#Test with launching this on a swarm:
``` bash
echo 'JAMSalpha -g SRR18970152 -d /data/$USER/JAMSdb/JAMSdb202201 -p StaphTest -A isolate -n -b 100000000' > JAMStest.swarm

#When launching use:
getjams

swarm -g 246 -t 56 --time=6:00:00 --module R --partition=norm,ccr --gres=lscratch:400 -f JAMStest.swarm
```

After the swarm has run and finished, you should have gotten a jams file StaphTest.jams, a pdf with a report and a tarball for the entire folder.

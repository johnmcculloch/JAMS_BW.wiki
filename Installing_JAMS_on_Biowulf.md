## How to get JAMS running on your Biowulf account

JAMS is an R package, however, it relies on several bioinformatics tools for tasks such as assembling reads, aligning to a host-species genome and getting taxonomic classification of contigs. All non-R dependencies for running JAMS are on [Linuxbrew](https://docs.brew.sh/Homebrew-on-Linux). To get Linuxbrew installed safely on your Biowulf account (without yielding software conflicts or overflowing your quota), follow the steps below:

```
#Get on a node, because some dependencies will get compiled from source.
sinteractive --mem=16G --cpus-per-task=8

#Symlink the linuxbrew folder from your /home to your /data, or else your home folder will fill up pretty quickly
cd $HOME
mkdir -p /data/`whoami`/.linuxbrew
ln -s /data/`whoami`/.linuxbrew $HOME/.linuxbrew

#load modules needed
module load gcc/8.2.0

#Install Brew
sh -c "$(curl -fsSL https://raw.githubusercontent.com/Linuxbrew/install/master/install.sh)"

#mv .linuxbrew /data/`whoami`/

#Install JAMS dependencies
brew tap brewsci/bio
brew install git wget pigz sratoolkit trimmomatic bowtie2 megahit spades kraken2 bedtools bedops prokka

#Be patient.
```

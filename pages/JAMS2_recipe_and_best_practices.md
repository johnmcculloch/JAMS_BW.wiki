# How to get JAMS running on your Biowulf account
JAMS_BW assumes basic knowledge of Unix, Biowulf and R, so please see the [Biowulf tutorial](https://hpc.nih.gov/docs/userguide.html) and an [R tutorial](https://cran.r-project.org/doc/contrib/Paradis-rdebuts_en.pdf) for help before attempting installation and use.

## Install the JAMS R package and other dependencies via conda

Hop on to an interactive node  for installation:
```bash
sinteractive --mem=16G --cpus-per-task=8 --constraint=x2680 --gres=lscratch:50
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

Run this line to add this to your .bash_profile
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
conda create --no-channel-priority -c conda-forge -c bioconda -n jams prokka kraken2 spades trimmomatic bowtie2 seqtk bedops sra-tools samtools megahit bedtools bedops=2.4.39 checkm2=1.0.2

```
Note: MetaBAT2 is a non-negotiable dependency for JAMS versions > 2.0.0. However, via conda, I was unable to resolve packaging it with checkm2. So, on Biowulf, when running JAMS alpha, we use Biowulf modules R and metabat as dependencies. These are the only two modules which are supposed to be loaded when launching a JAMSalpha run.

Now add these lines to your $HOME/.bash_profile on Biowulf (because who is going to type it each time)

```bash
#Source your bash profile
source $HOME/.bash_profile
export R_LIBS=/data/$USER/rlibs

#Now each time you want the jams environment type: getjams
alias getjams='source /data/$USER/conda/etc/profile.d/conda.sh; conda activate jams'
```


## Download JAMSdb

Download a JAMS-formatted database to your /data/$USER folder (or other desired path) on Biowulf.

BE ADVISED THAT THIS WILL TAKE ~200 GB OF SPACE SO YOU NEED AT LEAST DOUBLE THAT TO DOWNLOAD AND THEN EXTRACT.

```bash
#Make a directory for your database and wget it
#Change the destination folder accordingly, as wished. If you are going to run JAMSalpha with a group of users or collaborators, then a single database for the entire group is the best option for curtailing disk storage use. In that case, make sure everyone can read from that folder.

#Create folder
mkdir -p /data/$USER/JAMSdb
#Download JAMS-formatted databases
cd /data/$USER/JAMSdb
wget https://hpc.nih.gov/~mccullochja/JAMSdb202501_196Gb.tar.gz
wget https://hpc.nih.gov/~mccullochja/JAMSdb202501_196Gb.tar.gz.md5

#Check download is ok
md5sum JAMSdb202501_196Gb.tar.gz

#If ok, extract the folder
tar -zxvf JAMSdb202501_196Gb.tar.gz

#If multiple users will be accessing, make sure that everyone using the database has reading permissions.
chmod -R 755 /data/$USER/JAMSdb/
```

## Test that a metagenomic sample will go through.
```bash
#Make a test swarm
mkdir /data/$USER/jamstest
cd /data/$USER/jamstest
echo "JAMSalpha -g SRR16168917 -o /data/$USER/jamstest -d /data/$USER/JAMSdb/JAMSdb202501 -p JAMS2metagenomeTest -A metagenome -H human" > JAMStest.swarm

#VERY IMPORTANT activate conda for JAMS BEFORE swarm launching
getjams
module load R
module load metabat
#Now launch the swarm
swarm -g 246 -t 56 --time 22:00:00  --module R,metabat,sratoolkit --gres=lscratch:400 -f JAMStest.swarm

#Follow the jobid submission to its conclusion. If you obtain a .jams file, a project .tar.gz file, a pdf report and a project folder with the SRR16168917 prefix, then you have jams. Read the .log file generated to check all is OK or to figure out why the sample did not go through.
```

## Recipe and good practices for processing shotgun metagenomic projects on Biowulf

### Points to consider before you start

1. Intermediate JAMSalpha files take up space. The JAMSbankit script included in JAMS is instrumental in keeping files organized and compressed as to not squander invaluable storage space with redundant or uncompressed files. Create a single JAMS archive folder and then bank JAMSalpha outputs to subfolders within this folder.
2. Use unique prefix names for your samples. This way, there will be less of a chance of two or more different samples bearing the same prefix. Plus, you can bank them all to the same JAMSarchive folder and then just point JAMSbeta to that root folder for fishing out the correct relevant .jams files. 😫 Did the sequencing facility send you fastqs with nondescript prefix names, such as SampleA, SampleB and SampleC? No worries. JAMS has a solution. Read ahead.
3. Do you have a folder with hundreds of fastqs which you wish to put through JAMSalpha? Renaming the prefixes would be laboursome and lead to confusion. You can build swarms tailored to your needs using JAMSmakeswarm, a script for generating the perfect swarm for your project which you can then launch safely and seamlessly on Biowulf.

Let's see how this works in practice. What I do to keep organization at a maximum and disk storage within reasonable levels, is to always output JAMSalpha runs to the same location from which I then bank to my JAMSarchive. This way, all the launching commands for all projects are virtually identical. Batches of around 50 to 100 samples at a time can be banked when finished, purging heavy intermediate files and keeping your storage lean.

First, some housekeeping: determine your JAMSalpha output temporary folder and JAMS archive folder, if you haven't already done so.
```bash
#Make a folder to hold the intermediate JAMSalpha runs, which will later be banked to the archive. Change the path as desired, accordingly. If you have a plethora of projects, you may want to create subfolders for each project within this root temporary folder, but that's not required unless you will be launching swarms pertaining to different projects in parallel (ill advised).

mkdir -p /data/$USER/JAMSoutputs/JAMSalpha

#Make a folder to hold the banked outputs from your JAMSalpha runs. Subfolders for each project within this root JAMS archive folder are highly encouraged. Also, importantly, it is a very good idea to bank JAMSalpha outputs grouped by JAMS database used. This way it is easier to track which sample files were generated with which version, as time progressess and new JAMS databases are released or built by yourself.

mkdir -p /data/$USER/JAMSarchive/JAMSdb202501

#If you'd like to create subfolders for each main project, then do so. Remember you can always add subfolders for new projects later, as the years progress.
mkdir /data/$USER/JAMSarchive/JAMSdb202501/MySuperProject
#etc...

```

With the organizational framework set, it is most convenient to build a swarm from a folder which contains your fastqs:
```bash
#Let's say all your fastqs are on or downstream of /path/to/fastqs. Use JAMSmakeswarm to point to that folder and ALL fastqs within that folder will be included in the swarm. We will discuss how to curtail to desired samples or how to rename prefixes on the next examples in this box.

#Get on a node and load the JAMS dependencies. When launching swarms on Biowulf, the state of the interactive session is inherited by the swarm, so it is important you do so.
sinteractive --mem=8G --cpus-per-task=8 --gres=lscratch:20
#After you get a node, source your .bash_profile, as this will enable the alias for getting the conda dependencies and everything will fall into place.
source $HOME/.bash_profile
#Load the conda JAMS environment
getjams
#Load the R module on Biowulf
module load R

#Make a swarm file to use for launching JAMSalpha runs:
JAMSmakeswarm -r /path/to/fastqs -o /data/$USER/JAMSoutputs/JAMSalpha -n -H human -A metagenome -d /data/$USER/JAMSdb/JAMSdb202501 -s JAMSalphaProjectA.swarm

#This will generate a text file called JAMSalphaProjectA.swarm with one JAMSalpha instruction per line, which can be launched as a swarm
#BEFORE launching this swarm. Inspect it with cat or more. Are the number of samples (lines) correct? Are the absolute paths computed fine? Are the sample prefixes generated reasonable?
```

If used as in the example above, JAMSmakeswarm will analyze _**all**_ fastq or fastq.gz files found _downstream_ of the path passed to -r and build a JAMSalpha instruction for each. It will analyse the fastq file name to determine if it is paired, and if the naming convention is Illumina NextSeq, MiSeq or NovaSeq and obtain the prefix name before the "_S*" portion of an Illumina conventionally named file. This means that anything before that will become the prefix, including any portions with underscores.

Although this *will* work for JAMS, *it is bad practice*, so may I please, please convince you to avoid underscores within prefixes. Make your life easy, if you avoid underscores within prefixes, or prefixes starting with numbers, JAMS and you will be able to deal with the results much, much more safely. Do yourself a favour and for the dignity of your clients and colleagues, **use reasonable prefixes**.

When choosing prefixes, bear this in mind:
All files output by JAMSalpha for this sample will bear this prefix. JAMS sample prefixes **must be unique** when comparing between samples using JAMSbeta, so choose your prefixes wisely. Prefixes can, strictly speaking, be of any length of characters, but please be reasonable. Prefixes between 10 and 35 characters in length are ideal. Prefixes cannot start with numbers and non-alphanumeric characters must be avoided. Although underscores (_) or hyphens (-) could be used within a prefix, please do not fall to the temptation because, why run the risk of some downstream problem, and because the useful scripts which come with JAMS were written with strictly alphanumeric prefixes in mind. So if you want to use these scripts to make your life simpler, then please, only alphanumeric characters in your prefixes. See the table below to aid you in sample prefix choice.


| Prefix | Quality |  Comments |
| :--------: | :----------- | :----------- |
|JB50B5Z3dna202212 | Good | Starts with a letter; enough length to be non-redundant within an archive; no underscores or crazy characters; parseable if needed.
|Sample1| Bad | Non-discriminatory across different projects/cohorts. Which experiment doesn’t have a Sample1?
|5638482739| Terrible | Starts with a number; continues with a number; ends with a number; looks like the pizza shop phone number.
|s25-16D| Mediocre | Will go through JAMSalpha, but do you really need the dash? Better to replace it with a lowercase letter to s25g16D. |
 |group_B_patient_26_day_sixteen@12:00pm_from_second_run_this_week! | Atrocious | Too long and non-alpha numeric characters galore. You are unnecessarily looking for trouble.
|S16|Bad|Although it will go through JAMSalpha with no issues whatsoever, the probability that you will have another sample named S16 again in the next few months is non-trivial. Better to lengthen the prefix by appending some tag regarding the project number, or date, or something  such as: S16dnaAD03Dec2016

Ok, then, so what to do if you have fastqs that have unreasonable prefixes themselves? After all, it's not _your_ fault that these files have bad prefixes. Unless you, yourself, built the librares and filled out the Illumina Sample Sheet on the sequencing machine, in which case, I have no sympathy for you.

Not to worry. JAMSmakeswarm makes it trivial and safe to change prefixes from fastq files to JAMSalpha outputs in a breeze.

When building a swarm, you can pass either a .tsv file with old_prefix to new_prefix using the -t argument, or a spreadsheet .xlsx file with the -x argument. Or, you can use the -b argument to prepend a string to the original fastq prefix, and/or the -z argument to append a string to the prefix. So, for example, by using JAMSmakeswarm ... -b Forest -z BatchA ..., a sample whose fastq file name is "284D2_S1_L001_R1_001.fastq.gz", will have its JAMS output prefix become Forest284D2BatchA. Much safer. Note that when using JAMSbeta, the metadata for this sample must contain "Forest284D2BatchA" in the Sample column.

Another tip for building swarms is to limit swarm files to about 100 samples each. Although you can launch as many JAMSalpha runs you'd like, it is good practice to launch up to, say, 100 at a time and then bank the results from your /data/$USER/JAMSoutputs/JAMSalpha folder to your /data/$USER/JAMSarchive/JAMSdb202501/MySuperProject folder to keep storage on Helix down, and check for any systemanit inconsistencies you may not have foreseen.

If your fastq folder contains several hundreds of pairs of fastqs, then JAMSmakeswarm can split the output .swarm file into sections of up to n lines by passing a numeric value to the -l argument. So, JAMSmakeswarm ... -l 100 ... will ensure that all samples found in the folder passed to -r will be split into swarm files (numbered consecutively) up to 100 lines long.

Now that you have a swarm file (or files), it is imperative THAT YOU INSPECT THEM BEFORE LAUNCHING THE SWARM. Just cat or more the files, and check if everything makes sense. Is the output (-o) appropriate? Is the host species set correctly? Are did you include (or omit) InterProScan analysis with -n? Please note that since JAMS > 2.0.0, -n on JAMSalpha will now INCLUDE InterProScan analysis, whereas before, -n was used to omit InterProScan. This means the default is to **NOT** include InterProScan on a JAMSalpha analysis. Now, if you do not add -n to your JAMSalpha command, you will not have InterProScan. 

Very well, all looking ok, we are ready to launch the swarm with the JAMSalpha instructions.

At this point, you should be on a node, with the conda JAMS environment loaded and module R loaded. If not, then do that, see aforementioned.

## Launch the JAMSalpha swarm

### When launching JAMSalpha use:
```bash
##always get your JAMS conda environment before launching!
getjams
module load R

#As an extra point of organization, I like to route all the swarm log files to a single folder which is less cluttered. 
mkdir logfiles
swarm -g 246 -t 56 --time 22:00:00  --module R,metabat  --logdir logfiles/ --maxrunning 15 -f JAMSalphaProjectA.swarm
```

***IMPORTANT INFORMATION: If you are using InterProScan (-n) on your JAMSalphas, due to queuing of swarms on the quick partition launched by the interproscan module of Biowulf, it is PARAMOUNT to limit the number of JAMSalpha jobs running at the same time (in parallel) to 15. Please note the use of --maxrunning 15 on the swarm launch command above.***
If you are not running InterProScan, then you do not need to cap the maximum number of parallel JAMSalpha runs to 15, they will be picked up by slurm according to its algorithmic priorities.

Keep an eye on the swarm with "sjobs" and "jobload". Once all the sub-jobs with the jobid you were given have terminated, you are ready to bank your samples to the archive using the JAMSbankit script. This will free up all space used by the unwanted intermediate files still on your system.

If you do not have too many files on your output folder, you can bank your outputs to the archive on an interactive session. If you have more than, like, 20, I would strongly recommend creating a single line swarm file with the JAMSbankit instruction, and launch that on a standalone swarm. If you are on an interactive session and you run JAMSbankit, moving and deleting these heavy files may take a while. If you lose your connection for some reason, _you may end up losing files and data, it may be a pain to find out what went askew._ Make your life easy and launch it as a standalone job.


```bash
##always get your JAMS conda environment before launching any JAMS script
getjams
module load R

#You can simulate what JAMSbankit will do on an interactive session. This is a good idea, as it will just do a dry run and report what samples have complete outputs (go) and which are no-go. You can visually inspect commands to be executed before anything is moved or deleted by using the -s option on JAMSbankit. This will simulate (not execute) banking.

cd /data/$USER/JAMSoutputs/JAMSalpha
JAMSbankit --simulate --origin /data/$USER/JAMSoutputs/JAMSalpha --destination /data/$USER/JAMSarchive/JAMSdb202501/MySuperProject --move --chmod 755 --deleteJAMSfolder

#If all looks reasonable, then you can create a .swarm text file with the above command but ommitting --simulate, and run that on a quick node.
echo "JAMSbankit --origin /data/$USER/JAMSoutputs/JAMSalpha --destination /data/$USER/JAMSarchive/JAMSdb202501/MySuperProject --move --chmod 755 --deleteJAMSfolder" > bankthem.swarm

swarm -g 2 -t 2 --partition=quick --module R -f bankthem.swarm
```

When this runs, all your samples that ran completely will have been transferred to the archive. Any samples which, for whatever reason, did not go through, will still appear as a folder on your --origin (/data/$USER/JAMSoutputs/JAMSalpha) folder. Inspect the associated JAMS log files for each botched sample to ascertain what went wrong, and relaunch the samples on a subsequent JAMSalpha swarm. 


## JAMS Local Installation

For installing JAMS to examine results on your local computer with JAMSbeta, please refer to [this installation page](https://github.com/johnmcculloch/JAMS_BW/wiki/Installing_JAMS_on_local_computer)
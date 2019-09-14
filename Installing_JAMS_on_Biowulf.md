## How to get JAMS running on your Biowulf account

JAMS is an R package, however, it relies on several bioinformatics tools for tasks such as assembling reads, aligning to a host-species genome and getting taxonomic classification of contigs. All non-R dependencies for running JAMS are on [Linuxbrew](https://docs.brew.sh/Homebrew-on-Linux). To get Linuxbrew installed safely on your Biowulf account (without yielding software conflicts or overflowing your quota), follow the steps below. If you already have Linuxbrew working on your Biowulf session you can skip this part.

```
#Get on a node, because some dependencies will get compiled from source. Also, we have found that installing JAMS while on a x2650 node makes it more compatible across other Biowulf node types.
sinteractive --mem=16G --cpus-per-task=8 --constraint=x2650

#Symlink the Linuxbrew folder from your /home to your /data, or else your home folder will fill up pretty quickly
cd $HOME
mkdir -p /data/$USER/.linuxbrew
ln -s /data/$USER/.linuxbrew $HOME/.linuxbrew

git clone https://github.com/Homebrew/brew ~/.linuxbrew/Homebrew
mkdir ~/.linuxbrew/bin
ln -s ../Homebrew/bin/brew ~/.linuxbrew/bin
eval $(~/.linuxbrew/bin/brew shellenv)
```

It is recommended that your own R be installed on your Biowulf account via Linuxbrew, and that that be used rather than the R module via "module load R". So, before installing JAMS, install R on your Biowulf account by doing:
```
#Get on an interactive session if you are not already on one.
sinteractive -c 8 --mem=16G --constraint=x2650

#Install R
brew tab brewsci/bio
brew update
brew install gcc@8 libxml2 R
```

Once this is done and you can install stuff on Biowulf via Linuxbrew, then clone this repository to your $HOME/bin folder. If you do not have a $HOME/bin folder, create one and add it to your $PATH. For the time being JAMS will be installed using an R script, which will create symlinks for the JAMS executables in your $HOME/bin folder.

```
mkdir -p $HOME/bin
cd $HOME/bin
git clone https://github.com/johnmcculloch/JAMS_BW.git 
```

At this point, we are ready to install JAMS by running the JAMSinstaller_BW script. This can either be done interactively, **after loading the R module**, or by launching a swarm. The latter might be more advisable as the script will install **all** R package and Linuxbrew dependencies, and that may take longer or not quite so long based on which packages might already be on your Biowulf. 

Below are recipes for both methods, so choose one only.

```
#Swarm-based method for installing JAMS. This method will continue to install JAMS even if you log off.
#create a one-liner swarm
echo "$HOME/bin/JAMS_BW/JAMSinstaller_BW --install" > installJAMS.swarm

#launch the swarm with reasonable resources
swarm -g 32 -t 8 --time 6:00:00 --partition=norm --module R -f installJAMS.swarm

#ALTERNATIVELY, YOU CAN DO THIS:
#Interactive method. This method requires you to stay on the session until JAMS has finished installing.
cd $HOME/bin/JAMS_BW
./JAMSinstaller_BW --install
```

By the time the installing script has finished, it should have created symlinks to the executables:

[JAMSalpha](https://github.com/johnmcculloch/JAMS_BW/wiki/JAMSalpha)

JAMSbeta

joinlanesIlluminaBaseSpaceProject

makeswarmJAMS

bootstrapswarm

bankit

## Fast test
You can quickly test JAMSalpha by running an isolate on GenBank with the code:
```
sinteractive --cpus-per-task=32 --mem=50G
JAMSalpha -d /path/to/JAMSdb -a GCA_000969225.1 -H none -A isolate -n -p FCFHV36
```
This should yield the standard JAMSalpha output for the full genome of _Staphylococcus aureus_ strain FCFHV36 to the current directory in around 10-15 minutes.

## Upgrading JAMS
To upgrade JAMS once newer versions have been pushed to GitHub, simply do the following:
```
module load R
cd $HOME/bin/JAMSBW
git pull
R
```
Then, within R, install the package locally. You will most likely get prompted as to which dependencies you would like to update. Avoid updating package openssl. I find an installation will usually stall on openssl and the latest version is not a _sine qua non_ for JAMS.

```
> devtools::install()
```
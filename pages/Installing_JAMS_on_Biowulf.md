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

#Include the linuxbrew bins in your $PATH
echo 'export PATH=$HOME/.linuxbrew/bin:$PATH' >> $HOME/.bash_profile
echo 'export PATH=$HOME/.linuxbrew/sbin:$PATH' >> $HOME/.bash_profile
echo 'export MANPATH=$HOME/.linuxbrew/share/man:$MANPATH' >> $HOME/.bash_profile
echo 'export INFOPATH=$HOME/.linuxbrew/share/info:$INFOPATH' >> $HOME/.bash_profile
```

It is recommended that your own R be installed on your Biowulf account via Linuxbrew, and that that be used rather than the R module via "module load R". So, before installing JAMS, install R on your Biowulf account by doing:
```
#Get on an interactive session if you are not already on one.
sinteractive -c 8 --mem=16G --constraint=x2650

#Install R
brew tap brewsci/bio
brew update
brew install --force-bottle fontconfig pango
brew install gcc@8 libxml2 hdf5 xml2
brew install R
```

Once this is done and you can install stuff on Biowulf via Linuxbrew, then clone this repository to your $HOME/bin folder. If you do not have a $HOME/bin folder, create one and add it to your $PATH. For the time being JAMS will be installed using an R script, which will create symlinks for the JAMS executables in your $HOME/bin folder.

```
mkdir -p $HOME/bin
cd $HOME/bin
git clone https://github.com/johnmcculloch/JAMS_BW.git
```

At this point, we are ready to install JAMS by running the JAMSinstaller_BW script. This has to be done interactively.

```
#Interactive method. This method requires you to stay on the session until JAMS has finished installing.
cd $HOME/bin/JAMS_BW
./JAMSinstaller_BW --install
```

By the time the installing script has finished, it should have created symlinks to the executables:

[JAMSalpha](https://github.com/johnmcculloch/JAMS_BW/wiki/pages/JAMSalpha)

[JAMSbeta](https://github.com/johnmcculloch/JAMS_BW/wiki/pages/JAMSbeta)

JAMSmakeswarm

JAMSbankit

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
#Get on an interactive session if you are not already on one.
sinteractive -c 8 --mem=16G --constraint=x2650
cd $HOME/bin/JAMSBW
git pull
./JAMSinstaller_BW --install
```

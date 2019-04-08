## How to get JAMS running on your Biowulf account

JAMS is an R package, however, it relies on several bioinformatics tools for tasks such as assembling reads, aligning to a host-species genome and getting taxonomic classification of contigs. All non-R dependencies for running JAMS are on [Linuxbrew](https://docs.brew.sh/Homebrew-on-Linux). To get Linuxbrew installed safely on your Biowulf account (without yielding software conflicts or overflowing your quota), follow the steps below. If you already have Linuxbrew working on your Biowulf session you can skip this part.

```
#Get on a node, because some dependencies will get compiled from source.
sinteractive --mem=16G --cpus-per-task=8

#Symlink the Linuxbrew folder from your /home to your /data, or else your home folder will fill up pretty quickly
cd $HOME
mkdir -p /data/$USER/.linuxbrew
ln -s /data/$USER/.linuxbrew $HOME/.linuxbrew

#Install Brew by pasting this command. Follow the instructions that come up on your screen
sh -c "$(curl -fsSL https://raw.githubusercontent.com/Linuxbrew/install/master/install.sh)"

#Paste this as to add Linuxbrew to your $PATH
test -d ~/.linuxbrew && eval $(~/.linuxbrew/bin/brew shellenv)
test -d /home/linuxbrew/.linuxbrew && eval $(/home/linuxbrew/.linuxbrew/bin/brew shellenv)
test -r ~/.bash_profile && echo "eval \$($(brew --prefix)/bin/brew shellenv)" >>~/.bash_profile
echo "eval \$($(brew --prefix)/bin/brew shellenv)" >>~/.profile

```

Once this is done and you can install stuff on Biowulf via Linuxbrew, then clone this repository to your $HOME/bin folder. If you do not have a $HOME/bin folder, create one and add it to your $PATH. For the time being JAMS will be installed using an R script, which will create symlinks for the JAMS executables in your $HOME/bin folder.

```
mkdir -p $HOME/bin
cd $HOME/bin
git clone https://github.com/johnmcculloch/JAMS_BW.git 
```
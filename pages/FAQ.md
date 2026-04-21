# Questions asked so frequently we decided to write them down...

### Is JAMS up-to-date?

Yes, updates to the JAMS package typically occur at least once a week, if not more. Be sure to **always** `git pull` and run `devtools::install()` in R to keep up-to-date with the newest JAMS version *before* you start an analysis. Occasionally, a new bash dependency might be added, which will require you to run the [JAMSinstaller](https://github.com/johnmcculloch/JAMS_BW/wiki/Installing_JAMS_on_Biowulf) for help `./JAMSinstaller_BW --install`. Make sure you keep your package installer, software, and computer up-to-date to ensure a seemless JAMS installation and up-keep.

Now let's discuss the database...

We will curate a new database with all genomes of Bacteria, Archaea, Fungi, Viruses and Protozoa, along with human and mouse genomes, **every six months** on average. If you need a new database sooner, *fear not* JAMS has you covered. You can curate the database yourself (or to create a custom database), however, this requires, at the moment, 10 Tb of memory (which increases as NCBI increases) with the handy-dandy function JAMSbuildk2db (please see documentation for help).

### Will there be a windows version?
No. If you insist on using windows you will need to use virtual box, but really folks, reconsider your operating system choices...


### What is PPM and why we use it?
PPM stands for Parts Per Million and is the number of bases spanning our features of interest (gene or LKT) in within one sample divided by the total number of bases within one sample.



For instance we may have something that looks like this for the `Gene Counts per Sample:`

| ECNumber |Sample 1 |  Sample 2 |
| :--------: | :----------- | :----------- |
|EC 1.7.2.1|1|1|
|EC 1.7.2.2| 2|1|

Then we might have something like this for `PPM:`

| ECNumber |Sample 1 |  Sample 2 |
| :--------: | :----------- | :----------- |
|EC 1.7.2.1|1|13|
|EC 1.7.2.2| 7|1|


Now how did we get here? First we need to look at the `TOTAL number of bases for each sample` that we have:


| Sample | Number of Bases |
| :--------: | :----------- |
|Sample 1 |1633668512|
|Sample 2 | 2168789886|

Now we need the `number of bases per sample for the feature we are interested in`:


| ECNumber |Sample 1 |  Sample 2 |
| :--------: | :----------- | :----------- |
|EC 1.7.2.1|1892|28038|
|EC 1.7.2.2| 10844|2137|

To calculate PPM, we divide our number of bases for each feature by the number of total bases in the sample and multiply by 1,000,000. For instance in Sample 1 for EC 1.7.2.1, we perform `1892/1633668512 * 1E6 ` which gives us 1 PPM.

As you can see from the example above, when we just look at the number of features (genes or LKT), we assume that these features are the same across all samples. Therefore, while it might appear that we have the same proportion of our feature within our samples (according to Genecounts), when we look at PPM we can see that this is quite a different story as we can see for EC 1.7.2.1. In summation, we recommend using PPM to investigate features, unless one only wants to explore the Presence/Absence of a feature.


#### Your JAMS failed before it even begins? Check here for some common errors
* JAMSalpha requires an HPC, so are you running JAMSalpha on an HPC? If not, please hop onto one and try again.

* Does your JAMSalpha have all of the needed information (sequencing input, database, etc.)? Go ahead and double check.

* Have you checked your .log output and any error files your HPC generated? Do so and see below if you still need help!

* Have you loaded the jams conda environment before launching your swarm? If not, please enter the command `getjams` and try again.

* Have you loaded the correct modules in your Biowulf session before launching a job? If not, please do `module load R` and `module load metabat` prior to launching a swarm job.

* Have you included the module R and module samtools within your swarm launching commands? If not, please include `--module R,samtools` and launch your swarm again. Check the installation script for some help if needed.

* Launching a bunch of JAMS? Either break up the initial JAMS swarm input to only a couple of lines (15-20 at most) which you can do with the [JAMSmakeswarm](https://github.com/johnmcculloch/JAMS_BW/wiki/JAMSmakeswarm) or include a line within your swarm run to `run 15-20 at a time` at most. Make sure all of the reads you want are also where you are directing your JAMS to!

* Not enough memory to load everything into your R session? Remember that the JAMS database will consume `at least 192 Gb` of memory, so add an appropriate amount or the swarm will crash. At the moment, we recommend `246Gb for JAMSalpha and 1000Gb for JAMSbeta`.

## JAMSmakeswarm

JAMSmakeswarm is a one-liner script that creates your [JAMSalpha](https://github.com/johnmcculloch/JAMS_BW/wiki/JAMSalpha) lauching script, so you don't need to waste time manually creating the swarm.


Similar to [JAMSalpha](https://github.com/johnmcculloch/JAMS_BW/wiki/JAMSalpha), JAMSmakeswarm requires a sequencing input, a path to your JAMS-formatted database, and information pertaining to what you want done with the sample.

#### Sequencing Input

For reads:
```bash
JAMSmakeswarm -r /path/to/readsfolder -d /path/to/JAMSdb
```
For SRA:
```bash
JAMSmakeswarm -g SRA_accessions.list -d /path/to/JAMSdb
```

For GCA:
```bash
JAMSmakeswarm -a GCA_accessions.list -d /path/to/JAMSdb
```

#### Additional Sample Information
**Filtering host from sequences**

For mouse:
```bash

JAMSmakeswarm -H mouse ...
```
For No host:
```bash
JAMSmakeswarm -H none ...
```
For Lemur catta:
```bash
JAMSmakeswarm -H 9447 ...
```

**Set a different analysis type**


For metagenome:
```bash
JAMSmakeswarm -A metagenome ...
```
For metatranscriptome:

```bash
JAMSmakeswarm -A metatranscriptome ...
```
For isolate:
```bash
JAMSmakeswarm -A isolate ...
```
For isolate RNAseq:
```bash
JAMSmakeswarm -A isolaternaseq ...
```
**Add Metabat2 to analysis**

For Metabat2:
```bash
JAMSmakeswarm -m ...
```
**Split JAMS swarm**

For 15 JAMSalpha per file:
```bash
JAMSmakeswarm -l 15 ...
```
**Classify unassembled reads**

For classification of unassembled reads:
```bash
JAMSmakeswarm -q ...
```

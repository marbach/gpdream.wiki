[[Description|Inferelator#wiki-Description]]  
[[Running Inferelator on GP-DREAM|Inferelator#wiki-GP-DREAM-usage]]  
[[Command-line usage|Inferelator#wiki-Command-line-usage]]  
[[License|Inferelator#wiki-License]]  
[[How to cite|Inferelator#wiki-How-to-cite]]  
[[Contact|Inferelator#wiki-Contact]]  

<a name='Description'/>
## Description

The Inferelator pipeline combines three methods using a resampling approach:
  1. Median-corrected z-scores (MCZ), which ranks edges based on a z-score derived from TF-deletion data
  1. Time-lagged CLR (tlCLR), an extension of CLR (see above) to time-series data
  1. The Inferelator, which learns dynamics as well as topology using a linear ODE model constrained by Lasso

**Options**  

* `data_file` [required]  
Text file with the expression data using the DREAM Challenge format (see [[File Formats]])
* `reg_file`  
Text file with the list of regulators (see [[File Formats]]). Default: all genes are potential regulators.
* `meta_file`  
Text file with the meta information for the experiments (see [[File Formats]]). Default: all experiments are considered steady-state.
* `num_pred`  
Cutoff for number of edges to be included in the output file (no cutoff: -1).
* `inf_max_reg`  
The maximum number of regulators for each target gene (default: either 30 or the number of regulators specified in `reg_file`, whichever is smaller)
* `n_boots`  
The number of bootstraps to perform (increase for improved performance, runtime scales linearly)
* `tau`  
The time scale in which regulatory interactions take place (default: 10; same units as in the chip_features file). A value of about one half of the average time series delta_T is reasonable. This param has no effect on steady state experiments.
* `num_processors`  
Number of processors used (runtime drops linearly). At most two processors can be used on GP-DREAM, more processors can be used when running the module locally.

**Notes**  

Median-corrected z-scores (MCZ) and time-lagged CLR (tlCLR) can only be used if a `meta_file` is given that includes TF-deletion or time series experiments.

<a name='GP-DREAM-usage'/>
## Running Inferelator on GP-DREAM

Simply [log in to GP-DREAM](http://dream.broadinstitute.org/gp/pages/login.jsf) and launch the module through the web interface (see [[Getting started]]).

Additional information: [[Runtime & memory limits]]

<a name='Command-line-usage'/>
## Command-line usage

This section describes how the module can be run locally as a standalone command-line tool (no need to install GenePattern).

**Requirements**: R

The Inferelator module is a collection of R scripts that you can run in your favorite R environment. Here, we describe the command-line usage with Rscript.

**Command**  
`Rscript <libdir>runInf.R --path_to_scripts <libdir> --data_file <file> [--reg_file <file>] [--meta_file <file>] [--num_pred <count>] [--inf_max_reg <max>] [--n_boots <n>] [--tau <tau>] [--num_processors <n>]`

Options are described above. `--path_to_scripts` gives the path to the module source directory.

<a name='License'/>
## License
TBD

<a name='How-to-cite'/>
## How to cite

Please cite the following paper when using this module for your work:
* [**DREAM4: Combining genetic and dynamic information to identify biological networks and dynamical models**](http://dx.plos.org/10.1371/journal.pone.0013397). Greenfield A, Madar A, Ostrer H, Bonneau R. _[PLoS One](http://dx.plos.org/10.1371/journal.pone.0013397)_, 5:e13397, 2010.
[\[PubMed\]](http://www.ncbi.nlm.nih.gov/pubmed/21049040)

<a name='Contact'/>
## Contact

**Contributors**
* Alex Greenfield (1,*)
* Christoph Hafemeister (1)
* Chris Poultney (1)
* Aviv Madar (1)
* Richard Bonneau (1)  

(1) Center for Genomics and Systems Biology, New York University

**Contact**
* Alex Greenfield \<agreenfi1@gmail.com\>

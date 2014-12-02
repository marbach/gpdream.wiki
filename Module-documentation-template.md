[[Description|ModuleXXX#wiki-Description]]  
[[Running ModuleXXX on GP-DREAM|ModuleXXX#wiki-GP-DREAM-usage]]  
[[Command-line usage|ModuleXXX#wiki-Command-line-usage]]  
[[License|ModuleXXX#wiki-License]]  
[[How to cite|ModuleXXX#wiki-How-to-cite]]  
[[Contact|ModuleXXX#wiki-Contact]]  

<a name='Description'/>
## Description

Short description here

**Options**  

* `data_file` [required]  
Text file with the expression data using the DREAM Challenge format (see [[File Formats]])
* `reg_file`  
Text file with the list of regulators (see [[File Formats]]). Default: all genes are potential regulators.
* `meta_file`  
Text file with the meta information for the experiments (see [[File Formats]]). Default: all experiments are considered steady-state.
* `num_pred`  
Cutoff for number of edges to be included in the output file (no cutoff: -1).
etc.

**Notes**  

Additional info here

<a name='GP-DREAM-usage'/>
## Running Inferelator on GP-DREAM

Simply [log in to GP-DREAM](http://dream.broadinstitute.org/gp/pages/login.jsf) and launch the module through the web interface (see [[Getting started]]).

Additional information: [[Runtime & memory limits]]

<a name='Command-line-usage'/>
## Command-line usage

This section describes how the module can be run locally as a standalone command-line tool (no need to install GenePattern).

**Requirements**: Needed to run module (e.g., Matlab, R, java)

Comments...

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
* Alex Greenfield (1)
* Christoph Hafemeister (1)
* Chris Poultney (1)
* Aviv Madar (1)
* Richard Bonneau (1)  

(1) Center for Genomics and Systems Biology, New York University

**Contact**
* Alex Greenfield \<agreenfi1@gmail.com\>

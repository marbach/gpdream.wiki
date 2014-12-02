[[Description|ANOVerence#wiki-Description]]  
[[Running ANOVerence on GP-DREAM|ANOVerence#wiki-GP-DREAM-usage]]  
[[Command-line usage|ANOVerence#wiki-Command-line-usage]]  
[[License|ANOVerence#wiki-License]]  
[[How to cite|ANOVerence#wiki-How-to-cite]]  
[[Contact|ANOVerence#wiki-Contact]]  

<a name='Description'/>
## Description

Candidate transcription factor (TF) - target gene relationships are detected by eta-squared, a non-parametric, non-linear correlation coefficient that is derived from an analysis of variance (ANOVA). TF-deletion experiments can be specifically incorporated into predictions by increasing their weights.

**Options**  

* `data` **[required]**  
Text file with the expression data using the DREAM Challenge format (see [[File Formats]])
* `reg`  
Text file with the list of regulators (see [[File Formats]]). Default: all genes are potential regulators.
* `meta` **[required, see Notes below]**  
Text file with the meta information for the experiments (see [[File Formats]]).
* `cut`  
Cutoff for number of edges to be included in the output file (no cutoff: -1).
* `weight`  
Weight of regulator deletion/overexpression microarrays.
* `tails`  
Select one or two sided tests.

**Notes**  

ANOVerence is currently the only module that _requires_ the file with the meta information for the experiments (`meta`, for other modules this is optional). ANOVerence uses the meta information in two ways:
  1. To compute differential expression values in a pre-processing step
  2. To up-weight TF perturbation experiments (`weight`)

<a name='GP-DREAM-usage'/>
## GP-DREAM usage

Simply [log in to GP-DREAM](http://dream.broadinstitute.org/gp/pages/login.jsf) and launch the module through the web interface (see [[Getting started]]).

Additional information: [[Runtime & memory limits]]

<a name='Command-line-usage'/>
## Command-line usage

This section describes how the module can be run locally as a standalone command-line tool (no need to install GenePattern).

ANOVerence is a C++ tool, a compiled linux executable is included in the `bin` directory (additional platforms TBD)

**Command**  
`sp --data <file> --meta <file> [--reg <file>] [--cut <n>] [--weight <w>] [--tails <t>]`

Options are described above.

**Compilation**  

Source code to be added to the git repository, TBD

<a name='License'/>
## License
TBD

<a name='How-to-cite'/>
## How to cite

Please cite the following paper when using this module for your work:
* [**Inferring gene regulatory networks by ANOVA**](http://bioinformatics.oxfordjournals.org/cgi/pmidlookup?view=long&pmid=22467911). Küffner R, Petri T, Tavakkolkhah P, Windhager L, Zimmer R. _[Bioinformatics](http://bioinformatics.oxfordjournals.org/cgi/pmidlookup?view=long&pmid=22467911)_, 28:1376-82, 2012.
[\[PubMed\]](http://www.ncbi.nlm.nih.gov/pubmed/22467911)

<a name='Contact'/>
## Contact

Robert Küffner \<robert.kueffner@bio.ifi.lmu.de\>  
Department of Informatics  
Ludwig-Maximilians University, Munich, Germany
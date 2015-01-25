[[Description|MERLIN#wiki-Description]]  
[[GP-DREAM usage|MERLIN#wiki-GP-DREAM-usage]]  
[[Command-line usage|MERLIN#wiki-Command-line-usage]]  
[[License|MERLIN#wiki-License]]  
[[How to cite|MERLIN#wiki-How-to-cite]]  
[[Contact|MERLIN#wiki-Contact]]  

<a name='MERLIN'/>
## Description

MERLIN is a regulatory network inference algorithm that combines per-gene and per-module regulatory network inference methods. It infers both module memberships of genes, and regulators for individual genes and modules. It is based on a probabilistic graphical model.

**Options**  

* `data` **[required]**  
Text file with the expression data using the DREAM Challenge format (see [[File Formats]])
* `reg`  
Text file with the list of regulators (see [[File Formats]]). Default: all genes are potential regulators.
* 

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

Merlin is a C++ tool, a compiled linux executable is included in the `bin` directory (additional platforms TBD)

**Command**  
`./merlin --data example/net1_expression.txt -c example/clusterassign.txt -o ./ --reg example/net1_transcription_factors.tsv -v 1 -h 0.6 -k 300 -p 5 -r 4`

Options are described above.

**Compilation**  

Source code added to the repository

<a name='License'/>
## License
TBD

<a name='How-to-cite'/>
## How to cite

Please cite the following paper when using this module for your work:
* [**Integrated Module and Gene-Specific Regulatory Inference Implicates Upstream Signaling Networks**](http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003252). Sushmita Roy, Stephen Lagree,
 Zhonggang Hou, James A. Thomson, Ron Stewart, Audrey P. Gasch.

<a name='Contact'/>
## Contact

Sushmita Roy \<sroy@biostat.wisc.edu\>  
Department of Biostatistics and Medical Informatics,
Wisconsin Institute for Discovery 
University of Wisconsin, Madison, WI 53715, USA
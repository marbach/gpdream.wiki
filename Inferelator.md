## User guide

**Synopsis**  

Combines three methods using a resampling approach:
  1. Median-corrected z-scores (MCZ), which ranks edges based on a z-score derived from TF-deletion data
  1. Time-lagged CLR (tlCLR), an extension of CLR (see above) to time-series data
  1. The Inferelator, which learns dynamics as well as topology using a linear ODE model constrained by Lasso

**Parameters**  

* _--data \<file\>_ [required]  
Text file with the expression data given in the same format as in the DREAM challenge (see [[File Formats]])

* _--regulators \<file\>_  
Text file with the list of regulators (see [[File Formats]]). Default: all genes are potential regulators.

* _--chip_features \<file\>_  
Text file with the meta information for the experiments (see [[File Formats]]). Default: all experiments are considered steady-state.

* _--cutoff \<count\>_  
Cutoff for number of edges to be included in the output file (no cutoff: -1).





**Notes**  

Describe how experiment description file is used, TBD.

## License
See [GP-DREAM Module License](License)

## References

* [**DREAM4: Combining genetic and dynamic information to identify biological networks and dynamical models**](http://dx.plos.org/10.1371/journal.pone.0013397). Greenfield A, Madar A, Ostrer H, Bonneau R. _[PLoS One](http://dx.plos.org/10.1371/journal.pone.0013397)_, 5:e13397, 2010.
[\[PubMed\]](http://www.ncbi.nlm.nih.gov/pubmed/21049040)

## Contributors

* Alex Greenfield (1)
* Christoph Hafemeister (1)
* Chris Poultney (1)
* Aviv Madar (1)
* Richard Bonneau (1)  

(1) Center for Genomics and Systems Biology, New York University

## Contact

Alex Greenfield \<agreenfi1@gmail.com\>
GP-DREAM modules consistently use the file formats that were defined for the DREAM5 challenge. A description will be added here. In the meantime, refer to:

* [DREAM5 network inference challenge description](http://wiki.c2b2.columbia.edu/dream/index.php/D5c4)

**Common formatting errors of the expression data**

* Genes are given in the columns, not rows (see [example data](http://www.broadinstitute.org/%7Emarbach/net1_input_data.zip)).
* Some modules do now allow numbers as gene IDs: `G1` is ok, `1` is not.
* When using Windows, make sure that the encoding of the text file is unix compatible (sometimes there are problems with line breaks).
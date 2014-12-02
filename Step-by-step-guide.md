GP-DREAM is based on the [GenePattern](http://www.broadinstitute.org/cancer/software/genepattern/) (GP) platform. In the following guide we assume that you have familiarized yourself with GenePattern, e.g., by following the quick start guide or tutorials available on the GenePattern website:

* [GenePattern quick start guide](http://www.broadinstitute.org/cancer/software/genepattern/desc/quick_start)
* [GenePattern user guide](http://www.broadinstitute.org/cancer/software/genepattern/tutorial/gp_web_client.html)

In this short tutorial, you will infer a regulatory network from an expression compendium of the DREAM5 challenge. There are three steps:

1. [[Preparing input data|Step-by-step guide#wiki-Input-data]]  
2. Running individual network inference methods
3. Integrating predictions to form a consensus network

<a name='Input-data'/>
## 1. Input data

GP-DREAM modules consistently use the file formats that were defined for the DREAM5 challenge. Here, we briefly describe these formats, for a full description see the DREAM5 network inference challenge description.

As an example for this tutorial, download and unzip the following input data from the DREAM5 challenge:

    net1_input_data.zip

There are three files, containing the expression data, the list of TFs, and the chip features, respectively. The expression data is given as a matrix, where rows correspond to experiments and columns to genes. The list of TFs defines which genes are considered to be potential regulators in the network. The chip features file contains meta information for the experiments, such as the time point for time series and the identity of the deleted gene for knockout experiments.
Running network inference methods

For the purpose of this tutorial, we will use two modules with fast runtime, Correlation and ANOVerence, to infer regulatory networks from the input data downloaded in the previous step.

Important note on runtime. In the module list, we give the approximate runtime of each module for the datasets of the DREAM5 challenge. This runtime does not include the wait time in the queue, which depends on the load of the cluster and the number of GP-DREAM jobs already submitted by other users. Wait times can range from few seconds up to several days. Wait time tends to be much shorter for modules that are dispatched to the hour queue. Unfortunately, it is currently not possible to view the cluster load or expected wait times. To avoid wait time and to free capacity for other users, we recommend that you install GP-DREAM locally on your computer.

Click on the Correlation module in the Modules & Pipelines list (see left bar; open the link in a new browser window to continue with the tutorial). This leads you to the Run module page, which allows input options/arguments for the module to be set. Short descriptions of options are given below the corresponding fields, for details see the module documentation. To run the module:

    Upload the expression data (net1_expression_data.txt) by clicking on the Browse button of the Expression data option
    Upload the list of regulators (net1_transcription_factors.txt)
    Click Run to dispatch the job to the Broad cluster

This leads to the result page of the job. The spinning blue arrow indicates that your job has been dispatched to the cluster (it may be running or in the wait queue). Note that you can close the window or even log out of GP-DREAM without affecting your job. You can also choose to be notified by email when the job completes. The job results page can be accessed anytime using the Job Results tab in the top bar.

While the Correlation method is running, let's launch ANOVerence. Click on the ANOVerence module and upload the expression data and TF list as described above. ANOVerence also uses the meta information (TF knockout or overepxression experiments are upweighted because they were found to be particularly informative). Thus, you will also have to upload the chip features file (net1_chip_features.txt) in the corresponding field. Click Run and wait for the two jobs to finish (you may have to refresh the page to check for finished jobs).

Once the jobs have finished, download the network predictions from the two corresponding Job Results pages. The files will be named net1_expression_data_Correlation_predictions.txt and net1_expression_data_ANOVerence_predictions.txt. The file format is a ranked list of edges, see the DREAM5 network inference challenge description for details. The messages written to standard output and standard error by the module can also be viewed in the corresponding files.

Note: Instead of uploading the input datasets, you can also directly choose from a number of datasets that are available on the server (currently, the DREAM5 datasets). To access these datasets, instead of clicking the Browse button, click the radio button Specify File Path or URL. Next, click Browse Server File System, which opens a window that allows you to select a file. The directory dream5_data contains the input datasets of the challenge. The directory test_data contains a small dataset with only a handful of genes for testing purposes.
Integrating predictions to form consensus networks

We can now integrate the predictions produced in the previous step using the AverageRank module. First, create a zip file containing the prediction files that you want to integrate (here, the two files net1_expression_data_Correlation_predictions.txt and net1_expression_data_ANOVerence_predictions.txt). Alternatively, you can also download an example with the 29 team-supplied predictions from the DREAM5 challenge:

    net1_predictions.zip

Click on the AverageRank module in the Modules & Pipelines list. Upload the zip file with the predictions by clicking the Browse button. Click Run to dispatch the job to the Broad cluster.

Download the integrated predictions (<input file>_consensus.txt) from the Job Results page as described above.
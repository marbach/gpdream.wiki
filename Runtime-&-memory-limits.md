_Resource limits only apply to the GP-DREAM server, obviously there are no limits when [running modules locally](Why local is better) on your computer._

## FAQ

* **Why are there strict resource limits?**  
When you start a module from GP-DREAM, a job is dispatched to the computing cluster of the Broad Institute. Compute time and memory are costly resources shared with researchers at the Broad as well as all other GP-DREAM users. Network inference can be computationally very intensive, so we have to put strict limits on runtime and memory in place to avoid that our queue can get clogged by a single user launching demanding jobs. Even with resource limits in place, it's very important to be mindful of other users. For heavy use, it's much better to [run modules locally](Why local is better).

* **How were the limits set?**  
For each module, we set the time and memory limits such that it successfully completes when run with the DREAM5 challenge datasets and default parameters. For larger datasets or different parameter settings, the given resources may not be sufficient and the module should be run locally.

* **The given resources are not sufficient for my data...**  
You need to [install and run the module locally](Why local is better) on your computer, or change the parameter settings (e.g., reduce the number of bootstrap runs).

* **What is the hour/week queue?**  
Modules that have a runtime of less than an hour for the DREAM5 datasets are dispatched to the hour queue and all other modules to the week queue. These are two different queues on the Broad cluster. Jobs in the hour queue have higher priority and thus tend to have a shorter wait time until they start.

* **Why is my job taking so long?**  
The Broad cluster may be busy and your job is waiting in the queue (do not re-launch the job without cancelling the previous job, otherwise the queue fills up even more). Wait times can range from few seconds up to several days. Wait time tends to be much shorter for modules that are dispatched to the hour queue. Unfortunately, it is currently not possible to view the cluster load or expected wait times. To avoid wait time, we recommend that you [run modules locally](Why local is better).

## Module resources

Here's an overview of the resource limits and average runtime for each module. The runtimes were measured on the DREAM5 datasets with default parameters and do not include wait times in the queue (i.e., your jobs may take longer to complete if they get hold up in the queue).

| Module | Avg. runtime | Queue | Runtime limit (h) | Memory limit (GB) |
| ------ |------------- | ----- | -------------:| ------------:|
| ANOVerence | \<10min  | hour  | 1 | 1 |
| CLR    | <2h          | week  | 24 | 1 |
| ConsensusNet | <1min  | hour  | 1 | 1 |
| Correlation | <1min   | hour  | 1 | 4 |
| GENIE3 | <11h         | week  | 24 | 1 |
| Inferelator | <22h    | week  | 30 | 6 |
| Merlin | TBD         | TBD  | TBD | TBD |
| TIGRESS | <11h         | week  | 30 | 6 |
| GENIE3 | <14h         | week  | 24 | 1 |

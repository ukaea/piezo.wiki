------------
_4 March 2019_

The following results were obtained from submitting 100 spark jobs using the spark-pi example job code. Jobs were submitted a 1 second intervals and all given the same resource allocations:
```
"executors": "2",
"executor_cores": "1",
"driver_cores": "0.2",
"driver_memory": "512m",
"executor_memory": "1048m"
```

Each job completed successfully although there was a delay in starting later jobs until earlier ones had finished and freed up resources.
The graphs below show the overall impact on the cluster. Shown in blue, node `host-172-16-113-63.nubes.stfc.ac.uk` is the node running the spark operator. As can be seen the cpu  saturation on this node reached 100% after submitting all jobs and as such the spark operator couldn't spin up remaining jobs until others had finished. Not shown on the graph is the fact that each job took approximately 30-40 seconds to run and all 100 jobs completed within 8 minutes.

The kubernetes master node: `host-172-16-113-146.nubes.stfc.ac.uk` had very little change in the resources used as it's primary job is running the kubernetes cluster and not any of the pods from the spark jobs. However, the other worker node: `host-172-16-113-174.nubes.stfc.ac.uk` did see large increase in resource usage as it ran many of the jobs. Although with the limitations from the spark operator processing all the jobs its resources were not maxed out.   

![Overall cluster performance](images/performance_testing/overall-100-spark-pi.png)

------------

_1 May 2019_


### Job lifecycle

There are five main stages during the lifecycle of a Spark job on Piezo, starting with job submission by the user (call to the `submitjob` handler) to when the job is deleted (typically via an automated call to the `tidyjobs` handler).

![Job submission timeline](images/JobSubmissionTimeline.png)

The duration of the **K8s queue** stage will typically depend on the total system load.

The duration of the **Spark spinning up** stage will typically depend on
* the users settings (in the request body) on the driver node (`driver_cores` and `driver_memory`) within the limits (and defaults) set in `validation_rules.json` by the administrator
* the administration settings (in `validation_rules.json`) on pulling the Spark image (network connection to the `image` location, setting of `image_pull_policy`)

The duration of the **Job running** stage mostly depends on the script submitted, but performance may be optimised by
* adjusting the degree of parallelisation through the users settings (in the request body) on the executor nodes (`executors`, `executor_cores` and `executor_memory`) within the limits (and defaults) set in `validation_rules.json` by the administrator
* sensible coding practice

The **Spark spinning down** and **Awaiting deletion** stages are of little interest.

### Testing framework

The codebase for performance testing is in `performance_tests/`.

Spark scripts that are to be run on the cluster to measure performance are in `performance_tests/roles/k8s_scripts/files/`. These can be uploaded to the Minio instance on the system test controller by adding a `hosts` file in the `performance_tests/` directory and then running
``` bash
ansible-playbook playbook.yml --inventory=hosts
```

A simple Spark script is `performance_tests/roles/k8s_scripts/files/pi.py`. This is based on the example script available from Apache [here](https://github.com/apache/spark/blob/master/examples/src/main/python/pi.py). The two modifications are:
* the input arguments are reordered to accept the output directory first. This is a requirement of all scripts run on Piezo, not just for performance testing.
* timestamps are printed at the start and end of the job. This is a specific requirement of the performance testing framework, as it is used to determine the duration of the **Job running** stage. _Any scripts used in performance testing must print timestamps in the same way._

The codebase for running the performance tests is in `performance_tests/test_scripts/`. The run script is `performance_tests/test_scripts/run_performance_tests.py`.

At time of writing, this fires off batches of job submission requests to Piezo, waits for them to complete, and records the average time spent by the jobs in each of the job lifecycle stages. Since this information indicates the performance of the whole system, it will only run when no other jobs are running on Piezo.

### Notes on further development of performance tests

**System Resilience**

Submission of a large number of job requests in rapid succession can result in the system becoming log-jammed:
* Kubernetes allocates the resources for driver pods, filling up the cluster
* these driver pods then request resources for executor pods
* the driver pods sit in a `Pending` state indefinitely, and no jobs ever complete to free up resources

Reducing the number of Spark UI proxy pods created ([link](https://github.com/ukaea/piezo/issues/134)) has helped ease this issue but does not resolve it completely. A [task to allocate executor-only nodes](https://github.com/ukaea/piezo/issues/137) should resolve the issue, but the current development team do not have the time available to complete this.

**System Optimisation**

Running and comparing batches of job submissions with different `SubmitJobOptions` will produce different average durations of the job lifecycles. Analysing these results will inform the system administrator when choosing appropriate defaults and ranges for the values in `piezo/piezo_web_app/PiezoWebApp/validation_rules.json`.

**Script Performance**

Performance scripts could be written to compare Spark scripts, so as to improve their individual performance.

For example, an often-cited performance improvement can be made by using `reduceByKey` instead of `groupByKey` (see e.g. [here](https://learndbigdata.com/2018/07/17/spark-groupbykey-reducebykey-aggregatebykey/)). Similarly, using a Python lambda will force it to translate between the JVM and the Python interpreter repeatedly and so significant performance improvements may be made by adopting alternate approaches. A large join should be very computation-heavy and so show up the differences clearly.

**Input/Output Performance**

Sources have indicated that performance gains can be made by read-ahead of large input files (see e.g. [this Master's thesis](http://www.diva-portal.org/smash/get/diva2:1259247/FULLTEXT01.pdf)).

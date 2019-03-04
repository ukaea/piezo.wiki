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

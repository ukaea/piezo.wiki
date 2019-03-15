# Spark

**Note the following is all specific to running spark on a kubernetes cluster as is the intention with the Piezo web app. Not all comments may be relevant or correct for running spark on other platforms.**

## Spark Operator

The Spark Operator is downloaded and installed via Helm. It is installed as a pod on the Kubernetes cluster, and can only be accessed from within the cluster.

Upon receiving a request from the Web App, the Spark Operator copies the Spark Job Docker Image from the Harbor instance. this image is then used to create a Spark Driver pod and a number of linked Spark Executor pods.

## Spark Job Docker Image

Each time a spark job is submitted the spark operator will spin up a spark cluster involving a driver and a specified number of executor pods. Each of these pods is required to run a docker image containing spark. There are many options available or you can build your own but there are certain things to consider when making this choice. 

In particular you need to decide if you want:
* Python support to run python spark jobs
* The ability to export metrics from the spark applications to prometheus
* The ability to use S3 storage

The Piezo web app requires all of these properties and so we recommend using the instructions [here](https://github.com/ukaea/piezo/wiki/BuildingASparkDockerImage) that will take you through building a spark image that supports all these and configuring the Piezo web app to use this image in each of the spark applications that it runs.

## Spark Job Driver & Executors

When a spark application is submitted to the spark operator the operator spins up a spark cluster. The spark cluster initiates as a single driver pod that processes the spark application and performs the map reduce operations to split the application into smaller tasks. The driver then spins up the configured number of executors, each as a separate pod, and delegates tasks to the executors as they become ready. Once an executor has finished its task it returns the results to the driver pod. If there are remaining tasks to complete, the driver will assign a new task to the executor and this process repeats until all tasks have been completed. At this point the driver pod will terminate the executor pods, removing them from the kubernetes cluster, and process all the results from the individual tasks in the application combining them into the desired output of the application. Once completed the spark driver pod will remain in a completed state using no resources. This pod then remains on the kubernetes cluster where you can retrieve the logs from the job off until it is manually deleted.
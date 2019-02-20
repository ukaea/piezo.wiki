# Spark

## Spark Operator

The Spark Operator is downloaded and installed via Helm. It is installed as a pod on the Kubernetes cluster, and can only be accessed from within the cluster.

Upon receiving a request from the Web App, the Spark Operator copies the Spark Job Docker Image from the Harbor instance. this image is then used to create a Spark Driver pod and a number of linked Spark Executor pods.

## Spark Job Docker Image


## Spark Job Driver & Executors

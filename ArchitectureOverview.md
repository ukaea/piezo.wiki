# Overview of Piezo's Architecture

![Web App context](images/Architecture-Context.png)

Piezo is designed to operate on two underlying systems:
* A high-performance compute cluster. This is referred to as IRIS in this wiki, and testing has taken place against one running an OpenStack instance.
  - A Kubernetes running on IRIS administers most, but not all, of the containers running on IRIS.
* A storage platform with an S3 interface. This is referred to as ECHO in this wiki, and testing has taken place against one running a Ceph cluster.

The user is responsible for uploading the code and input data required to run the job to ECHO. The [DITTO system](https://github.com/ukaea/ditto) is one option for achieving this.

[Harbor](Harbor) is deployed on an IRIS VM, but outside the Kubernetes cluster. It uses ECHO for storage of Docker images registered with it. The potential use of Harbor is far wider than for hosting the Spark Job Docker Image, but it is a key component of Piezo.

Submitting jobs is done by sending HTTPS requests to the [Web App](WebApp). The Web App validates the inputs sent by the user, creates a Spark job manifest from these inputs (and any defaults, if appropriate), and then submits the manifest to the [Spark Operator](SparkOperator). If there are issues with the user inputs then these are reported back to the user without submitting the manifest. The Web App is also responsible for returning Spark job logs to the user and for deleting jobs that the user wishes to halt.

Upon receiving a manifest from the Web App, the [Spark](Spark) Operator copies the Spark Job Docker Image from Harbor in order to spin up the requested Spark Driver and Executors. The Executors read the code and input data on ECHO (already uploaded by the user) and write output results data back to ECHO. Log files are collated by the Driver and can be accessed by the user via the Web App.

[Monitoring](Monitoring) is set up to allow monitoring of the Kubernetes cluster performance. It observes all the pods on the cluster, including the Spark Drivers and Executors. The user can view the monitoring reports via a web browser.

The [Ingress](Ingress) controller must be set up for any interaction with the Web App or Monitoring to be possible from outside the Kubernetes cluster subnet.

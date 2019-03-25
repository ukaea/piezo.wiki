# Important note

**There is currently an issue in the spark operator that prevents metrics from being exported from the spark driver and executor pods. Hopefully this will be fixed in the future. When this occurs the operator will need updating on the kuberenets cluster, this can be done by running `helm del {name of spark operator}` on the kubernetes master then re-installing it using the install spark operator script as shown in [setting up a development environment](https://github.com/ukaea/piezo/wiki/SettingUpAKubernetesCluster), (name can be seen with `helm list`). The configuration included in the docker image will also need updating. This is achieved by replacing the content of `Spark/conf/prometheus.yaml` with the updated file found [here](https://github.com/GoogleCloudPlatform/spark-on-k8s-operator/blob/master/spark-docker/conf/prometheus.yaml).
It is suggested that you check that this is up to date before each deployment of the Piezo web app**

# Building a spark docker image

These instructions provide the steps to create a docker image running spark 2.4 with hadoop 3.0.7 to be run in the driver and executor pods of spark jobs run through the Piezo web app. The image contains the necessary requirements to run both python and Scala jobs as well as having the correct jars to connect to S3 storage and export metrics to Prometheus and Grafana

## Requirements

* Docker

* A docker registry that you can push your image to and that is pullable from the kubernetes cluster running the Piezo web app. See [Setting up a harbor repository](https://github.com/ukaea/piezo/wiki/Harbor) for instructions on how to set one of these up.

* A public repository in your docker registry called `piezo-resources`

## The docker file

The docker file for the spark image can be found in the folder [Spark](https://github.com/ukaea/piezo/blob/master/Spark/Dockerfile). The content of the docker file is shown below:
```
FROM gitlab-registry.cern.ch/db/spark-service/docker-registry/spark:v2.4.0-hadoop3-0.7

# Setup for the Prometheus JMX exporter.
RUN mkdir -p /etc/metrics/conf
# Add the Prometheus JMX exporter Java agent jar for exposing metrics sent to the JmxSink to Prometheus.
ADD https://repo1.maven.org/maven2/io/prometheus/jmx/jmx_prometheus_javaagent/0.3.1/jmx_prometheus_javaagent-0.3.1.jar /prometheus/

COPY conf/prometheus.yaml /etc/metrics/conf/
COPY conf/metrics.properties /etc/metrics/conf/

ENTRYPOINT ["/opt/entrypoint.sh"]
```

We are using the base docker image `gitlab-registry.cern.ch/db/spark-service/docker-registry/spark:v2.4.0-hadoop3-0.7`. This is a docker image that builds spark with all the python and S3 access support needed. However, as this image is owned by Cern it may update over time and  so it is important to keep the docker file up to date with the latest version available. The Cern image can be found [here](https://gitlab.cern.ch/db/spark-service/docker-registry/container_registry) and it is the image under the container registry `db/spark-service/docker-registry/spark` that you want to use. **Note the spark-base, swan and csi-cvmfsplugin images are all similar however they don't contain all the requirements needed to run all spark jobs through the Piezo web app**.

The rest of the docker file is concerned with adding additional jars and configuration files to the docker image so that it supports exporting metrics about the spark job to prometheus. The directory `conf/` contains two configuration files that align with the format of metrics that are produced with by the spark pods through the spark operator. These configurations therefore need to match the format of the metrics from the spark operator and as such it is reccomended to regularly check for updates and ensure the configuration is updated when the spark operator gets updated. These configuration files are taken directly from the [spark operator's github page](https://github.com/GoogleCloudPlatform/spark-on-k8s-operator/tree/master/spark-docker/conf) and so to update the files use the content available at this [link](https://github.com/GoogleCloudPlatform/spark-on-k8s-operator/tree/master/spark-docker/conf) and use the content to overwrite the files in your local directory before building the docker image.

## Building the Docker file

After ensuring that both the base Docker image and the metrics configuration files are up to date you can build the Docker file by running:
```
./build_spark_image.sh DOCKER_REGISTORY_LOCATION # replace with your own location
```

For example,
```
./build_spark_image.sh host-172-16-113-64.nubes.stfc.ac.uk
```
Take care not to include the protocol (e.g. `https://`) or the final `/`.

This will build and tag the Docker image calling it `piezo-spark-image:latest` and push it to the `piezo_resources` repository in your Docker registry.

Finally ensure that the default value for image in the `validation.json` configuration file is set to: `DOCKER_REGISTORY_LOCATION/piezo-resources/piezo-spark-image:latest`.

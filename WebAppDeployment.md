# Web App Deployment Guide

## Ensure your environment is prepared
Prior to deploying the Piezo Web app you must first ensure that you have a suitable environment set up. Namely access to a kubernetes cluster with sufficient resources available for your jobs. This cluster should also have `helm` installed and the `spark operator`. See [setting up a development environment](https://github.com/ukaea/piezo/wiki/SettingUpAKubernetesCluster) for instructions on how to do set these up.
Additionally if you want to make use of the monitoring resources available through Prometheus you should follow the instructions in [monitoring](https://github.com/ukaea/piezo/wiki/Monitoring) to install the Prometheus operator. Note the ingress rules will automatically be applied in the web app deployment.

## Configuration

Before deploying Piezo you must have a `configuration.ini` file within `piezo_web_app/PiezoWebApp/`. You will already find here a file called `example_configuration.ini` that can be renamed and configured.

**Never commit your configuration file to GitHub**

### Logging

Options for the `LoggingLevel` are:

* CRITICAL
* ERROR
* WARNING
* INFO
* DEBUG

Upper-case is required.

See [here](https://docs.python.org/3/library/logging.html#logging-levels) for more information.

### K8s Url

The `K8sUrl` value should be the url of the Kubernetes master node including the protocol and the ingress port number. e.g. `http://example.cluster.master:9999`. It is used to dynamically set up ingress rules allowing users to have access to the spark ui whilst their applications are running.

### K8s cluster config file

The `K8sClusterConfigFile` value should point to the location of a kubectl configuration file for the kubernetes cluster where you want to run spark jobs. When running on a kubernetes cluster the configuration is picked up directly from the cluster where it is deployed and thus this value does not need to be set.

### Tidy Frequency

The `TidyFrequency` value is the number of seconds between automated calls to the `tidyjobs` handler. Thus this is the maximum time possible between a job completing and being deleted after its logs have been written to storage. Note the `tidyjobs` handler can still be called manually between automated calls.

Note that tidying jobs frequently can enhance overall system performance: Spark UI pods take up cluster resources, and continue running after a Spark job has completed. These Spark UI pods are deleted as part of tidying, freeing up resources for other processes. We therefore recommend a `TidyFrequency` of 10 during production.

However, automated tidying can interfere with the System and Performance Tests and so we recommend a value of 600 when running these.

### Storage

`S3Endpoint` is the URL of the S3 storage used by the Piezo web app. This should include the protocol and the port (if applicable). For example, when using the Minio instance for system tests this will be `http://172.16.113.201:9000`.

`S3BucketName` is the name of the bucket on `S3Endpoint` that will be used for storing log files and is the default location for output file storage. Note that this should not hinder users from accessing storage elsewhere.

`S3KeysSecret` is the name of the [secret](https://github.com/ukaea/piezo/wiki/Connecting-to-S3-storage) present on the Kubernetes cluster that contains the access and secret key for access to the S3 endpoint.

`SecretsDir` is the path of the directory where the secrets files are. On a Kubernetes system deployment this must always match the value of the secrets mount path in `/web_app_deployment/deploy_web_app.yml`. When running the web app from a local machine, set this to a directory where files named `access_key` and `secret_key` contain the corresponding key values.

`TempUrlExpirySeconds` is the length of time that temporary URLs are valid for. Temporary URLs give users access to files in storage that they may not have direct access to.

### Important step before first deployment

The web app will read the configuration in the form of a [configmap](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/). Before deploying the app you will need to put this configmap onto the kubernetes cluster by running:
```
kubectl create configmap piezo-web-app-config --from-file=configuration.ini
```

### Updating the configuration

Once the web app is running you can update the configuration without rebuilding the whole web app. Simply edit and save your configuration.ini file and run:
```
sh update_configs.sh
```
**Note: The above steps must be run from the PiezoWebApp directory.**

## Validation rules

Before deploying Piezo you must have a `validation_rules.json` file within `piezo_web_app/PiezoWebApp/`. You will already find here a file called `example_validation_rules.json` that can be renamed and configured.

The structure of the validation rules file is an array of individual input rule definitions. Each rule definition must define the `"input_name"` and `"classification"`, but other definitions are optional.

* `"input_name"` is a unique string identifier for the input (e.g. `"language"`)
* `"classification"` must be one of the following
  - `"Fixed"` for a rule that specifies the fixed value of an input (i.e. user input will not be accepted)
  - `"Required"` for a input that must be specified by the user (i.e. job submissions without this input will be rejected)
  - `"Optional"` for an input which may be specified by the user, but which will typically take a default value when the user does not provide this
  - `"Conditional"` for an input which must be specified, but only when the input of another input is set to a certain value
* `"default"` is the default value of the input if no user input is given (note that this is not used for inputs of classification "Required")
* `"type"` is the type of input expected. If not specified, by default a `string` input is expected.
* `"options"` is an array of allowed values for the input
* `"minimum"` and `"maximum"` give the numerical range for allowed values of the input
* `"conditional_input_name"` and `"conditional_input_value"` give the name and value for conditional inputs. For example, if `"conditional_input_name"` is `"language"` and `"conditional_input_value"` is `"Scala"` then the input is required when the value of the `"language"` input is `"Scala"`.

The web app will read the validation rules in the form of a [configmap](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/). Before deploying the app you will need to put this configmap onto the kubernetes cluster by running:
```
kubectl create configmap validation-rules --from-file=validation_rules.json
```

Once the web app is running you can update the validation rules without rebuilding the whole web app. Simply edit and save your validation_rules.json file and run:
```
sh update_configs.sh
```
**Note: The above steps must be run from the PiezoWebApp directory.**

## Create the priority class

The web app runs in a `piezo-essential` priority class giving it a more protected status on the kubernetes cluster in times of resources stress. This priority class must be on the cluster before the web app can be deployed. This can be achieved by navigating to `Kubernetes` directory and running:
```
kubectl create -f piezo-priority-class.yaml
```

## Building a docker image

Before deploying the web app you need to build a docker image that will be run in each of the spark jobs. This is the image that will run in the spark driver and executor pods and contains all the relevant requirements to run spark jobs.

Once built the image is set in the validation rules [see above](https://github.com/ukaea/piezo/wiki/WebAppDeployment#validation-rules) where it is a fixed argument not settable by the user.

You can use a custom docker image when setting the configuration but we recommend using [these instructions](https://github.com/ukaea/piezo/wiki/BuildingASparkDockerImage) to set up a docker image with all requirements met.

Note: Whichever image is used, it must contain `/prometheus/jmx_prometheus_javaagent-0.3.1.jar` which is required to export metrics to prometheus. This is present by default when using the `piezo-spark-image`.

## Deploying locally for development

#### Get the configuration
Deploying the web app locally will run a version of Piezo on your local machine which can communicate with a kubernetes cluster to run spark jobs. The first step in deployment is to ensure you have a copy of the config file for the kubernetes cluster saved locally and that the `K8sClusterConfigFile` value in the configuration file points to this config file.


#### Launch Piezo
Once configured launch the web app from PyCharm by navigating to `run_piezo` and clicking the green 'go' arrow next to `if __name__ == "__main__":`

##### Check Piezo is running
To check the web app is running send a get request to `localhost:8888/piezo/` which should return `{"status": "success", "data": {"running": "true"}}`

If the app fails to launch it is possible that it is conflicting with a port that is already in use. Change the port which the web app listens on away from 8888 if this is the case.

## Deploying on OpenStack Kubernetes cluster

To deploy Piezo in a pod on a Kubernetes cluster first follow the [instructions to set up your development environment](https://github.com/ukaea/piezo/wiki/Setting-up-a-development-environment) to set up a local Kubernetes cluster with Docker. This is not strictly needed but you do need a machine with the entire repository on it with access to Docker.

#### Set up Harbor
To deploy the web app first containerise the code into a Docker container that can be pulled from the STFC VPN. It is suggested to use the instance of [Harbor running on OpenStack](https://github.com/ukaea/piezo/wiki/Harbor). To use this, you will first need to create a account and ensure that your instance of Harbor has a repository called `piezo-resources`.

#### Containerise & Deploy Piezo Web App

This step must be performed on a Linux system with Ansible, Docker for Python (via `pip`), and Kubectl installed. Kubectl must be configured to the Kubernetes cluster where the web app will be deployed.

An Ingress controller must have already been set up on the Kubernetes cluster. See [here](https://github.com/ukaea/piezo/wiki/Ingress) for instruction of how to set this up.

To containerise the web first login to Harbor using your credentials. For example,
```
sudo docker login host-172-16-113-64.nubes.stfc.ac.uk
```
Note that pushing the image may fail if you do not login as `sudo`.

Navigate to `web_app_deployment` and run 

```
ansible-playbook deploy_web_app.yml
```

 If the URL of the Harbor instance and/or of the Kubernetes cluster have changed, then these will need updating in `web_app_deployment/deploy_web_app.yml` first.

Note that problems with the Harbor instance may cause this step to fail: see [Harbor Troubleshooting](HarborTroubleshooting).

**If this fails with the error message: `OCI runtime create failed: container_linux.go:344: starting container process caused "process_linux.go:293: copying bootstrap data to pipe caused \"write init-p: broken pipe\"": unknown`, run `sudo yum downgrade -y containerd.io-1.2.2-3.el7` then retry running `./package_piezo.sh`**


#### Ensure Piezo is running
To check the web app is running send a get request to `http://host-172-16-113-146.nubes.stfc.ac.uk:31856/piezo/` which should return `{"status": "success", "data": {"running": "true"}}`
**Note the port is set when ingress is installed and won't necessarily be the same. Also the URL here will be the URL of the kubernetes master node**

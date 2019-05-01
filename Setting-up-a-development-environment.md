# Development Environment Set Up

## Installing Python 3
Python can be installed from [here](https://www.python.org/downloads/) or, on a Linux machine by using a package manager such as `yum`.

## Install Kubectl
Install `kubectl` using the instructions [here](https://kubernetes.io/docs/tasks/tools/install-kubectl/).

## Cloning the code base
First ensure that [git](https://git-scm.com/) is installed.

Clone the piezo repository from https://github.com/ukaea/piezo.git to a sensible location on your local disk.

## IDE
Install [PyCharm](https://www.jetbrains.com/pycharm/): the professional edition is preferable if possible, but the free community edition is fine if not.

Within Pycharm, open the `piezo_web_app` directory (subdirectory of `piezo`) as a project. If you mistakenly open `piezo`, then simply repeat the procedure to open `piezo_web_app` instead.

In *File > Settings*
1.  select *Project:piezo_web_app > Project Interpreter* on the left-hand pane, then click the cog symbol and _Add_ in the top-right. Select *Virtualenv Environment* in the left-hand pane, then *New environment* in the main pane. *Location* should end with `\piezo\piezo_web_app\venv`, and the *Base interpreter* should point to where you installed Python earlier. Leave the boxes _Inherit global site-packages_ and _Make available to all projects_ **unticked**.
Note: you must also upgrade `setuptools` to it's latest version by finding it in the list of packages and running install.
2. select *Tools > Python Integrated Tools* in the left-hand pane. Set the *Package requirements file* to be `requirements.txt` (in the `piezo_web_app` directory). Set the *Default test runner* to be `pytest`.

Open `piezo_web_app/requirements.txt`. A warning box should appear near the top of the window informing you that a packages requirements are not satisfied, and prompting you to install them. Follow the link to install them all, and wait until they have installed (progress bar is near the bottom of the window).

## Setting up a kubernetes cluster and VM to use docker on

**If you already have access to a Kubernetes cluster to run your spark jobs on then skip this step but ensure it is provisioned in the same way.**

Running Piezo web app locally will require setting up a local Kubernetes cluster to run your spark jobs on. To set this up follow the instructions [here](https://github.com/ukaea/piezo/wiki/SettingUpAKubernetesCluster).

**Note you will need to follow the link to the instructions to set up a local [Harbor registry](https://github.com/ukaea/piezo/wiki/HarborQuickStartDevelopment) too**

The vagrant file used to launch the K8s cluster also launches a Minio server on the master node that can be used as s3 storage during development.

The Minio server should boot up when the VM is first created, but may need restarting on subsequent boots of the VM.
Check the status of the Minio server with `systemctl status minio`: if it is down then the message returned will include `Active: failed`. To restart it, use the command `sudo systemctl start minio`.

The Minio server has a browser view at `172.28.128.10:9000`. The IP address is set in the [Vagrantfile](https://github.com/ukaea/piezo/blob/master/Vagrantfile) and the port is the Minio default.
The access key for the server is `AKIAIOSFODNN7EXAMPLE` and the secret key is `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY`. **These keys are only for development purposes and should not be used in production**

## Getting the kubectl configuration file

Once your Kubernetes cluster is running `vagrant ssh master-k8s` to log into the master node. From here run `sudo cp /etc/kubernetes/admin.conf /vagrant/` to copy the configuration file to the synced folder.

From your local machine, run `cp /path/to/piezo/admin.conf C:/Users/{username}/.kube/config` overwriting any file already present. This will configure kubectl to control your kubernetes cluster from your local machine.

## Set up a secret containing minio keys

As part of the configuration for the Piezo Web App a secret is required to provide the keys to access S3 storage (Our minio server mentioned above). To set up this secret follow the instructions [here](https://github.com/ukaea/piezo/wiki/Connecting-to-S3-storage). Remember the name of the secret you create, you will need it in when creating the configuration file (see below).


## Configuration file
In order to execute the app, a `configuration.ini` file is required in `piezo_web_app/PiezoWebApp/`. An example template (`example_configuration.ini`) is supplied which can be copied and edited to contain appropriate values. Once updated, remember to save the file as `configuration.ini`.


```
[Logging]
LogFolderLocation = /Path/to/suitable/log/folder/location
LoggingLevel = INFO

[Application]
ApplicationPort = 8888
RunEnvironment = SYSTEM
K8sClusterConfigFile = /Path/to/config/for/k8s/to/run/jobs/on
TidyFrequency = NUMBER_OF_SECONDS_BETWEEN_AUTOMATED_CALLS_TO_TIDY_JOBS_HANDLER

[Storage]
S3Endpoint = URL_OF_S3
S3KeysSecret = NAME_OF_SECRET_CONTAINING_S3_KEYS
```
**When running on a kubernetes cluster as set up above your `K8sClusterConfigFile` value will now be set to the kubectl config file you just set above i.e  `C:/Users/{username}/.kube/config`**.


You will also need a `validation_rules.json` file in `piezo_web_app/PiezoWebApp/`. For development purposes it is suitable to use `example_validation_rules.json` but this will require renaming as above.


## Running the web APP

### In the IDE
Open `piezo_web_app/PiezoWebApp/run_piezo.py` and click on the green triangle to the left of the line
```
if __name__ == "__main__":
```

The Web app should now be running at `http://localhost:8888/piezo/` Where the port matches that set in the configuration file. This is also a heartbeat handler for the web app which will confirm if the web app is running correctly. For full information on how to then use the web app follow the instructions in the user guide [here](https://github.com/ukaea/piezo/wiki/WebAppUserGuide).


## Note

For developing some features you may need to deploy the web app onto a development Kubernetes cluster. This provides a more realistic environment to run the web app in as it is the same as what will be used in production (most features don't require this). To deploy the web app in this way please follow the instruction on the [deployment guide wiki page](https://github.com/ukaea/piezo/wiki/WebAppDeployment#web-app-deployment-guide).
# Web App Deployment Guide

## Deploying locally for development

#### Get the configuration
Deploying the web app locally will run a version of Piezo on your local machine which can communicate with a kubernetes cluster to run spark jobs. The first step in deployment is to ensure you have a copy of the config file for the kubernetes cluster saved locally.

#### Configure web app to run locally
Using this configuration you need to refactor the script `run_piezo.py` by setting the line `config = kubernetes.config.load_incluster_config()` to `config = kubernetes.config.load_kube_config(config_file=r"Path\to\config\file")`

You also need to ensure that the file specified as the log location exists on your local machine or set this to a location that does.  

Finally ensure this file is at the level `piezo_web_app/run_piezo.py` to ensure all modules are found correctly.

#### Launch Piezo
Once configured launch the web app from a terminal by navigating to `piezo_web_app` then running `python run_piezo.py`.

##### Check Piezo is running
To check the web app is running send a get request to `localhost:8888/piezo/` which should return `{"status": "success", "data": {"running": "true"}}`

If the app fails to launch it is possible that it is conflicting with a port that is already in use. Change the port which the web app listens on away from 8888 if this is the case.

## Deploying on openstack kubernetes cluster

#### Set up Harbor
To deploy the web app first containerise the code into a docker container that is pull-able from the STFC VPN. It is suggested to use the instance of [harbor running on openstack](https://github.com/ukaea/piezo/wiki/Harbor). To use this, you will first need to create a account and remember your credentials.

#### Containerise Piezo
To containerise the web first login to harbor using your credentials. At the same level as PiezoWebApp you will find a Dockerfile which packages the web app for you. Build this docker image and push it to harbor by navigating to `piezo_web_app` and run  `./package_piezo.sh`. This builds the docker image tags it and pushes it to harbor.

#### Deploy Piezo
The final process is to deploy the web app on the openstack cluster. If there is an old version of the web app running on the cluster then first tear it down by running `kubectl delete deployment piezo_web_app`. Now deploy piezo by running `kubectl apply -f deploy_piezo.yaml`.

#### Ensure Piezo is running
To check the web app is running send a get request to `http://host-172-16-113-146.nubes.stfc.ac.uk:31924/piezo/` which should return `{"status": "success", "data": {"running": "true"}}`
# Web App User Guide

## Requests

**The port used to connect to Piezo is determined when the [ingress](https://github.com/ukaea/piezo/wiki/Ingress) controller is installed. Therefore the port may be different but for the purpose of the docs we will use 31924. We will also assume the web app is running in a pod on the openstack k8s cluster and thus use the ip address of the master node: `host-172-16-113-146.nubes.stfc.ac.uk`. When running the the app from a local machine you would use `localhost` instead**

### Check web app status

To check the status of the web app send a GET request to the heartbeat handler. I.e `http://host-172-16-113-146.nubes.stfc.ac.uk:31924/piezo/`

### Submit a job

Use the `submitjob` handler to

### Get logs for a job

### Delete a job

# Ingress controller

The Ingress controller controls external access to pods in the Kubernetes cluster. Is it downloaded and installed via Helm, and is installed as a pod on the Kubernetes cluster.

Click [here](https://kubernetes.io/docs/concepts/services-networking/ingress/) for a link to the official documentation.

Ingress rules are passed to the Ingress controller as a YAML file. Example files and a script for passing them can be found in `piezo/code/ingress/`.



## Exposing the spark-ui

When a spark job is running a node-port service is created opening up access to the spark ui. To view this from outside the cluster it is needed to dynamically create an ingress rule to expose this service. The spark operator should take care of this by using the `ingress-url-format` option when installing with helm but this does not seem to work. It is also possible to port forward directly into the driver pod but this is impractical for out purpose. 
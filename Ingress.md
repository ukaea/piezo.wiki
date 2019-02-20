# Ingress controller

The Ingress controller controls external access to pods in the Kubernetes cluster. Is it downloaded and installed via Helm, and is installed as a pod on the Kubernetes cluster.

Click [here](https://kubernetes.io/docs/concepts/services-networking/ingress/) for a link to the official documentation.

Ingress rules are passed to the Ingress controller as a YAML file. Example files and a script for passing them can be found in `piezo/code/ingress/`.

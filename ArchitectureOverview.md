# Overview of Piezo's Architecture

![Web App context](images/Architecture-Context.png)

Piezo is designed to operate on two underlying systems:
* A high-performance compute cluster running a Kubernetes cluster. This is referred to as IRIS in this wiki, and testing has taken place against one running an OpenStack instance.
* A storage platform with an S3 interface. This is referred to as ECHO in this wiki, and testing has taken place against one running a Ceph cluster.

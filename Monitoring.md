# Monitoring

Running spark applications through the Piezo web app extracts a lot of the complexity involved in working with Kubernetes. To allow users to remotely monitor the progress of their applications and receive useful metrics with which they can optimise their applications, we export metrics from the Kubernetes cluster using [Prometheus](https://prometheus.io/) and expose the [spark UI](https://jaceklaskowski.gitbooks.io/mastering-apache-spark/spark-webui.html) for each job. Each can be accessed outside of the Kubernetes cluster via ingress rules. Using the information gathered from these sources a user should then be able to optimise their spark application. A guide to doing this can be found [here](https://spark.apache.org/docs/latest/tuning.html).

### Getting started

Helm is used to install all the necessary components to add monitoring to our spark application. Helm is installed as part of the process of [setting up a Kubernetes cluster](https://github.com/ukaea/piezo/wiki/SettingUpAKubernetesCluster). If for some reason it is not correctly installed or you have set your cluster up manually then follow the instructions [here](https://github.com/helm/helm) to install it.

### Ingress
Ingress is needed to provide access to parts of a Kubernetes cluster from external machines. A ingress controller is deployed onto the master node and provides controlled access to a configured set of services within the cluster via routes specified when it is set up.

To install the ingress controller run the following from the Kubernetes master node:
```
helm install stable/nginx-ingress  --set controller.priorityClassName=piezo-essential --set defaultBackend.priorityClassName=piezo-essential
```
**Note the priority class `piezo-essential` must first be present on the cluster. See [here](https://github.com/ukaea/piezo/wiki/SettingUpAKubernetesCluster#add-priority-class) for instructions**

Once installed check the port on which ingress is exposed on a note this down. (I will refer to this as {ingress port}). The easiest way to do this is to run `kubectl get svc` and find the ingress controller. This should look something like this:
```
NAME                                          TYPE           CLUSTER-IP       EXTERNAL-IP   PORT(S)                      AGE
musty-termite-nginx-ingress-controller        LoadBalancer   10.97.38.235     <pending>     80:31856/TCP,443:30635/TCP   10s
```
Note the ports section. Here the port where ingress will be accessible via http is `31856` and via https it's `30635`.

**If you are using a Kubernetes cluster of VMs within your local machine you will need to add the following line to your local machines host file (/etc/host on linux or C:\Windows\System32\drivers\etc\hosts on windows):
```
172.28.128.10 piezo.ac.uk
```
substituting the IP address for whatever your cluster IP address is and the URL for the master of the kubernetes cluster.**

### Prometheus

Prometheus is a monitoring tool that exposes all sorts of metrics relevant to a Kubernetes cluster to its users. For more information please check out the [Prometheus website](https://prometheus.io/). The documentation provides a good guide for how to use Prometheus to extract the information you want to know  https://prometheus.io/docs/prometheus/latest/querying/basics/.

Install Prometheus through `Helm` by running the following on the Kubernetes master node:

```
helm install stable/prometheus-operator --name piezo-monitor --set prometheus.prometheusSpec.routePrefix=/prometheus/ --set prometheus.prometheusSpec.externalUrl=http://{kubernetes master url}:{ingress-port}/prometheus/ --set prometheusOperator.priorityClassName=piezo-essential
```
**Note this also requires the `piezo-essential` priority class to be present on the cluster. See [here](https://github.com/ukaea/piezo/wiki/SettingUpAKubernetesCluster#add-priority-class) for instructions.**

This sets up Prometheus monitoring on the cluster and creates a dashboard where all the metrics are brought together. Note we set the route prefix and external Url properties, this specifies on what route we want to be able to access the Prometheus dashboard. By default this would be on `/` but we have moved it to `/prometheus/` so as to support other services. At this stage Prometheus will be monitoring the cluster but we will be unable to access the dashboard as there is no ingress rule allowing external access to the route where the dashboard is exposed. An ingress rule to allow the required access is formed as part of the deployment script for the Piezo web app. To apply the ingress rule manually save the following to a file named `prometheus_ingress.yml`:
```
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  annotations:
    kubernetes.io/ingress.class: nginx
  name: prometheus-ingress
spec:
  rules:
    - host: {host name of kubernetes master}
      http:
        paths:
          - backend:
              serviceName: piezo-monitor-prometheus-o-prometheus
              servicePort: web
            path: /prometheus/
```

and run then run:

```
kubectl apply -f prometheus_ingress.yml
```

Now the Prometheus dashboard should be accessible at the address: `http://{kubernetes master url}:{ingress-port}/prometheus/` even from your local machine.

### Linking Prometheus and Spark jobs

All necessary components to link spark applications run through the Piezo web app, and Prometheus are installed and configured by default by using the deployment script for the Piezo web app. For a detailed description of what has been set up see below otherwise skip to the next section.

To use Prometheus to get specific metrics from spark applications they need to be [annotated](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/) telling Prometheus to scrape their pods. The spark operator (built into the Piezo web app) does this automatically due to the following lines being included in the manifest submitted for each job:
```
monitoring:
  exposeDriverMetrics: true
  exposeExecutorMetrics: true
  prometheus:
    jmxExporterJar: "/prometheus/jmx_prometheus_javaagent-0.3.1.jar"
    port: 8090
```
Note for this to work the Spark operator must have been installed with the flag `enableWebhook=true`

Now that the metrics are exposed it is possible to configure Prometheus to scrape these metrics and expose them on the dashboard. To do this you first need to set up a service that will forward the metrics.

This is defined by the following yaml file:

```
kind: Service
apiVersion: v1
metadata: # service specific information
  name: spark-monitor-service
  labels:
    spark-role: monitor
spec:
  selector:
    test: monitor # name of a label to match on pods. The service will then apply to all pods which contain this label
  ports:
  - name: web
    port: 8090 # port where metrics are exposed
```

Labels can be assigned to drivers and executors by including the following lines in the applications yaml file.

```
spec:
  driver:
    labels:
      test: monitor
  executor:
    labels:
      test: monitor
```

The service are then analysed by Prometheus service monitors. These have similar definitions as services and look for services that have the labels that match their selector. An example service monitor to monitor the above service could be:

```
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  namespace: monitoring
  name: spark-application-monitor
  labels:
    release: prometheus-operator # What is matched by the prometheus crd definition
spec:
  endpoints:
  - port: web
  selector:
    spark-role: monitor
```

Note by default the service monitor must be in the same namespace as the Prometheus operator to be picked up. Also he Prometheus operator has a `serviceMonitorSelector` setting that has a list of labels that must be matched with those in the metadata of the service monitor for it to be included. This can be found in the CRD definition of prometheus installed on your machine that can be accessed by running `kubectl get prometheus -o yaml --all-namespaces`. Ensuring that the selector here is satisfied by your service monitor it should now be picked up by Prometheus.


### Spark UI

An interactive dashboard is created for each spark application run through the Piezo web app. Installation of this is all automated and ingress rules are dynamically created to provide access for users. For information related to using the Spark UI see [here](https://jaceklaskowski.gitbooks.io/mastering-apache-spark/spark-webui-jobs.html). As mentioned all processes included in the creation and deletion of the Spark UI are automated. Thus assuming an ingress controller has been correctly set up on the Kubernetes cluster, when a spark job is run the user will be able to access the job's UI via `http://{kubernetes master url}:{ingress-port}/proxy:{job-name}-ui-svc:4040`.

**Note the spark UI is only available for the duration that the spark job is running for.** In the future it may be possible to extend this functionality so that the UI remains available for recently finished spark jobs although at present this appears to be unsupported when running on a Kubernetes cluster.

### Grafana

Grafana is a monitoring tool that provides users with interactive dashboards to provide monitoring services. In particular, Grafana can work with Kubernetes where is can use Prometheus as a data-source and provide real time visualisations of metrics related to the Kubernetes cluster. Whilst Grafana adds no new information to that already provided by Prometheus, it often provides clearer and more useful representations and visualisations of the metrics being produced. It can also be configured to produce customised dashboards showing just the metrics of interest while filtering out those that are irrelevant to the user. This could potentially be exploited to provide users with a custom dashboard for each spark application, giving them details of all metrics relevant to their application but only their application both whilst it is running and after it has completed (because like with Prometheus the data here is persistent in the short term).

Unfortunately, we currently don't provide support for Grafana to run along with the Piezo web app. This is due to issues with redirecting caused by Grafana and the related ingress rules. A full reason can be found in the [architecture decision record](https://github.com/ukaea/piezo/wiki/WebAppDecisionRecord#exposing-the-spark-ui-instead-of-the-grafana).

Whilst Grafana is not currently support, the infrastructure is in place to support it in the future. In particular, Grafana is installed as part of the installation of the `prometheus-operator` set up to install Prometheus. In addition, a service is set up exposing Grafana internally. The only missing part is an ingress rule providing access to Grafana externally from the Kubernetes cluster. As mentioned this is not included due to incompatibility with the ingress rules required for the spark UI dashboards.

To set this missing ingress rule up manually you could save the following to a file named `grafana-ingress.yml`:
```
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
 annotations:
   kubernetes.io/ingress.class: nginx
 name: grafana-ingress
spec:
 rules:
   - host: {kubernetes master url}
     http:
       paths:
         - backend:
             serviceName: piezo-monitor-grafana
             servicePort: service
           path: /
```
Then running `kubectl apply -f grafana-ingress.yml` would open up ingress to users on `http://{kubernetes master url}:{ingress-port}` however, **doing so would prevent access to any spark UI dashboards for the future.**

This process can be reversed by running `kubectl delete ingress grafana-ingress`. Note this process all involves kubectl control of the Kubernetes cluster which general users will not have.

Alternative methods of exposing Grafana are to run `kubectl port-forward piezo-monitor-grafana-{unique id} 3000`. This is where Grafana is internally exposed and at this point Grafana will be accessible at `http://{kubernetes master url}:3000`. Again this process require `kubectl` access to the Kubernetes cluster and will only provide access to Grafana on the machine from which it is run.

The best way to expose Grafana to the users would be to associate a new host name with the IP address of the Kubernetes master. This host name could then be used instead of the Kubernetes master url when creating the above ingress rule and then Grafana would be accessible to users on `http://{new host name}:31856/`.

In any scenario where the instance of Grafana installed with the Spark operator is used, an initial log in will be needed using the credentials: `username: admin, password: prom-operator`.

Finally, it is possible to create a separate instance of Grafana external to the Kubernetes cluster. This could be running on a different machine and this would circumnavigate the issues involved with Ingress rules. To set this up follow the instructions here: https://grafana.com/docs/. Once installed you would then need to add the Kubernetes Grafana app as shown here: https://github.com/grafana/kubernetes-app and configure it to use the Kubernetes cluster where the Piezo web app is running.

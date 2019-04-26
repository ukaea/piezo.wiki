# Development Notes for Spark Operator

## Manifest format


* `integer`: no decimal point, no quotation marks
* `number`: decimal point allowed (but not obligatory), no quotation marks
* ``

Cores
* driver cores must be specified as a `number`
* driver core limit must be specified as a number in quotation marks
* executor cores must be specified as an `integer`

Executor instances must be specified as an `integer`


## Customising spark applications

In addition to the current parameters available when running a spark application through the Piezo web app there are a few extensions that may be considered in the future. For example, users may want a volume mount for there spark job that extends the resources available when running their jobs. This can be performed by using a Kubernetes persistent volume, an example of the manifests needed for this are shown in the `examples` directory. 

Other examples provided show basic manifests for setting up new ingress rules and adding new secrets to the Kubernetes cluster. Note changes to the web app would also be required to support utilisation of these features if they are added to the Kubernetes cluster.

## Log files

Logging for spark applications is performed using [Log4j 2](https://logging.apache.org/log4j/2.x/manual/index.html). By default the default parameters are used. It is possible to configure these either through a [configmap](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/#create-a-configmap) or by setting the paramters individually as part of the manifest submitted to the spark operator for each job. 

A template file of the default parameters currently being used by spark can be found [here](https://github.com/apache/spark/blob/master/conf/log4j.properties.template). To then use this new configuration with the spark applications you must add lines to the spark application manifests (see `manifest_populator.py`) as stated in the spark operator documentation [here](https://github.com/GoogleCloudPlatform/spark-on-k8s-operator/blob/master/docs/user-guide.md#specifying-spark-configuration).

Log files of long-running pods can be very log, and so requesting them via `kubectl` in console can be inefficient. To only return the most recent lines, use the `tail` argument. For example,

```
./src/kubectl.exe logs terrifying-penguin-sparkoperator-1234567890-abcde -n=spark-operator --tail=50
```
returns the 50 most recent lines of the spark operator pod.

# Piezo Web App Decision Record

------------

## Do not specify driver core limit
_28 Feb 2019_

A manifest of specifications is passed to the Spark Operator when submitting a job request. Key-value pairs in this manifest include the driver core and driver core limit. These specify:
* `core` what proportion of the node's CPU is reserved for the driver pod
* `coreLimit` the maximum proportion of the node's CPU the driver pod may use

Despite describing the same underlying quantity (proportion of a CPU), the input format of the values is different; in the [example manifests](https://github.com/GoogleCloudPlatform/spark-on-k8s-operator/tree/master/examples) `core` is specified as a float (e.g. `0.1`) and `coreLimit` as a string representation of milli-CPUs (e.g. `"200m"`).

Attempts to make this consistent for users of the Piezo web app frequently caused the Spark Operator to reject the manifest. No documentation on the required formats of the manifest values could be found.

The decision was made to remove this key-value pair from the submitted manifest, therefore implicitly accepting the default value. This did not cause any problems during informal testing, and it was even observed that the time taken to spin up a Spark cluster reduced from about a minute to a few seconds.

It is quite possible that accepting the default value for `coreLimit` performs well during development, but may cause performance issues when more jobs are submitted during production use. This topic should therefore be re-visited when assessing Piezo performance.

------------

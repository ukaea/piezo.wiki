When run locally the Piezo web app returns logs at stdout and saves the logs to a directory specified in the configuration file. This can easily be retrieved by the users. When deployed in a pod on a Kubernetes cluster, despite performing the same actions the logs are hidden from users as the stdout can only be retrieved via `kubectl logs` which they don't have access to and the log file is saved internally in the web app container within the pod which is also unassailable. 

There are a couple of options available to make logging more user friendly:

## Writing logs to S3
We could write our logs periodically to the storage backend. This would produce log physically retrievable log files that the user could then request. The downsides are that anyone who would want to access the logs would need access to that part of the S3 storage although the files could also be provided via temporary URLs as we do with the output files of Spark jobs. Another consideration is if the pod went down between intervals of writing the log files then any logs since the last backup would be lost. 

## Using a logging agent

Kubernetes supports use of logging agents that exposes logs and pushes them to the logging backend. This can be done either directly through installing the logging agent on each node or by using a sidecar container with a logging agent configured specifically to the application's pod. 

The [Kubernetes documentation](https://kubernetes.io/docs/concepts/cluster-administration/logging/#sidecar-container-with-a-logging-agent) for setting this up is pretty good and provides examples for each of the above scenarios.  [Elasticsearch](https://www.elastic.co/) and [stackdriver](https://cloud.google.com/stackdriver/) come packaged with Kubernetes to configure for logging. Both of them use [fluentd](https://www.fluentd.org/) as a logging agent. By implementing this route, it would be possible to expose a dashboard of logs to the users. 

## Combined route

An ideal scenario would be to implement both of the above methods. By pushing the logs to S3 you would be creating a reliable backup of stored logs that are accessible at anytime and can easily be searched and archived. On the other-hand, by using a logging agent we would be able to provide up to date logs with and easy to use interface that users could interact for. Both would perform the overall goal of making the applications logs useful to a user and would provide benefits to the system.
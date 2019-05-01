# Web App User Guide

## Developing job scripts

### Job arguments

Job arguments may be provided when the [submitjob](#submit-a-job) handler is called. These will be passed to the job upon submission, in the order that they are given to the handler.

However, an additional argument is always passed to the job: the storage location for job output. This argument is the _first_ argument passed to the job, and so any arguments supplied by the user will have their index increased by one.

Users without direct access to the storage bucket are able to access the log and output files of a job by using the [outputfiles](#output-files-for-a-job) handler.

------------

## Requests

**The port used to connect to Piezo is determined when the [ingress](https://github.com/ukaea/piezo/wiki/Ingress) controller is installed. Therefore the port may be different but for the purpose of the docs we will use 31856. We will also assume the web app is running in a pod on the openstack k8s cluster and thus use the IP address of the master node: `host-172-16-113-146.nubes.stfc.ac.uk`. When running the app from a local machine you would use `localhost` instead**


Shortcuts:
* [Check web app status](#check-web-app-status)
* [Submit a job](#submit-a-job)
* [Get list of jobs](#get-list-of-jobs)
* [Get the status of a job](#get-the-status-of-a-job)
* [Get logs for a job](#get-logs-for-a-job)
* [Delete a job](#delete-a-job)
* [Output files for a job](#output-files-for-a-job)
* [Write logs](#write-logs)
* [Tidy jobs](#tidy-jobs)

------------

### Check web app status

To check the status of the web app send a GET request to the heartbeat handler. I.e `http://host-172-16-113-146.nubes.stfc.ac.uk:31856/piezo/`

------------

### Submit a job

Use POST requests to the `submitjob` handler (`http://host-172-16-113-146.nubes.stfc.ac.uk:31856/piezo/submitjob`) to run spark jobs through Piezo. The body of the request is used to define the spark application. The body is formatted in JSON and takes the following arguments.

**Note all arguments must be passed in as strings**

#### Required arguments
Required arguments must be provided by the user and an error will be returned if any are missing.

|Argument|Description|
|---|---|
|"name"|Your name for the spark application you are running. This can be composed of lowercase letters (`a`-`z`), digits (`0`-`9`), dots (`.`) and hyphens (`-`). Each dot and hyphen must be surrounded by a letter or digit. The maximum name length is 29 characters. The first character must be a letter.|
|"path_to_main_app_file"|The path to the location of your main spark application file|
|"language"|The language which your spark application is written in. Must be either "Python" or "Scala" (case sensitive).|
|"python_version"|The version of python your spark application is run in. Must be either '2' or '3'. **Note invalid argument if language is not Python**|
|"main_class"|The path to the main class for your Scala spark application **Note invalid argument if language is not Scala**|

#### Optional arguments
The following arguments are optional. If unspecified then their default value will be used. Note errors will be returned if the values for the arguments are outside of the allowed range.

|Argument|Description|Minimum|Maximum|Default|
|---|---|---|---|---|
|"arguments"|An array of the arguments to be passed to the spark application (in the order to be accepted) [[SEE HERE]](#job-arguments)|N/A|N/A|N/A|
|"driver_cores"|The number of cores requested by the spark driver pod (must be multiple of 0.1)|"0.1"|"1"|"0.1"|
|"driver_core_limit"|The maximum number of core the driver pod can use (must be multiple of 0.1). **The minimum `driver_core_limit` should not be set lower than the maximum `driver_cores` value**|"1"|"3"|"1"|
|"driver_memory"|The memory available to the spark driver pod (megabytes)|"512m"|"2048m"|"512m"|
|"executors"|The number of executors to be used by the spark job|"1"|"10"|"1"|
|"executor_cores"|The number of cores requested by each of the spark executor pods (must be multiple of 1)|"1"|"4"|"1"|
|"executor_core_limit"|The maximum number of cores an executor pod can use (must be multiple of 0.1). **The minimum `executor_core_limit` should not be set lower than the maximum `executor_cores` value**|"4"|"8"|"4"|
|"executor_memory"|The memory available to each of the spark executor pods (megabytes)|"512m"|"4096m"|"512m"|
|"label"|A label to tag the spark job with. This can be used for filtering spark jobs later. A label can consist of lower and upper case letter (`a`-`z`, `A`-`Z`) as well as numbers (`0`-`9`) and dashes (`-`). The label can't start or end with a dash and is restricted to 63 characters.|N/A|N/A|N/A|
|"spark_ui"|Whether or not you would like access to the spark UI while your job is running. Note this takes up resources on the Kubernetes cluster and therefore should only be run when needed. Must be either "true" or "false"|N/A|N/A|"false"|

Note supplying additional arguments to those specified above will return an error as they can't be processed by the spark operator.

------------

### Get list of jobs

Use a Get request to the `getjobs` handler (`http://host-172-16-113-146.nubes.stfc.ac.uk:31856/piezo/getjobs`) to get the list and status all spark job present on the kubernetes cluster running piezo. This request takes a body formatted as a JSON. To return all spark applications then leave the JSON body empty `{}`. You can also filter the list of applications by the label assigned to them when they were submitted (if this was used: value of the optional `label` argument when submitting a job). To do this your body should be:
```
{'label': '<value of label used>'}
```

------------

### Get the status of a job

Use a Get request to the `jobstatus` handler (`http://host-172-16-113-146.nubes.stfc.ac.uk:31856/piezo/jobstatus`) to get the status of a spark job run through Piezo. The body of the request is used to specify the spark application. The body is formatted in JSON and takes the following argument:

* `job_name` - The name of the spark application you are checking

The `jobstatus` handler can also be used to find the URL for the spark UI for a job if the UI proxy exists. The URL is part of the response of a call to a handler. If the UI proxy is not running or has crashed then the URL will be returned as `Unavailable`.

------------

### Get logs for a job

Use GET requests to the `getlogs` handler (`http://host-172-16-113-146.nubes.stfc.ac.uk:31856/piezo/getlogs`) to get logs from spark jobs run through Piezo. The body of the request is used to specify the spark application. The body is formatted in JSON and takes the following argument:

* `job_name` - The name of the spark application you are checking

------------

### Delete a job

Use DELETE requests to the `deletejob` handler (`http://host-172-16-113-146.nubes.stfc.ac.uk:31856/piezo/deletejob`) to delete a spark job run through Piezo. The body of the request is used to specify the spark application. The body is formatted in JSON and takes the following argument.

* `job_name` - The name of the spark application you are deleting

------------

### Output files for a job

Output files for a job are written to storage in a bucket that users may not have direct access to.
Log files are also written to storage, either manually by calling the [Write Logs](#write-logs) handler or the [Tidy Jobs](#tidy-jobs) handler, or automatically a short time after completion/failure.

Use a GET request to the `outputfiles` handler (`http://host-172-16-113-146.nubes.stfc.ac.uk:31856/piezo/outputfiles`) to get a list of files output by a job run through Piezo.
The body of the request is used to specify the spark application.
The body is formatted in JSON and takes the following argument.

* `job_name` - The name of the spark application you wish to access the output files for

The response contains a dictionary, where each key is the name of a file and the corresponding values are temporary URLs which can be used to download that file.

------------

### Write Logs

Use POST requests to the `writelogs` handler (`http://host-172-16-113-146.nubes.stfc.ac.uk:31856/piezo/writelogs`) to write the logs of a spark job to S3. The body of the request is used to specify the spark application. The body is formatted in JSON and takes the following argument.

* `job_name` - The name of the spark application you are writing the logs for

------------

### Tidy Jobs

Use POST requests to the `tidyjobs` handler (`http://host-172-16-113-146.nubes.stfc.ac.uk:31856/piezo/tidyjobs`) to write the logs of all completed and failed spark job to S3 and subsequently delete the finished and completed jobs. No body is needed for this request. By default the tidy jobs handler is called in the background at a frequency defined in the configuration file.

------------
## Notes on using the Piezo web app

* Users can submit as many copies of their job as they would like. Each is given a UID tag that is appended to its name so that it is unique on the system. Outputs from the file are saved into a directory in the designated S3 storage where the directory shares it's name with the job including the UID tag.
* If a job fails it's logs will be saved to S3. These can be retrieved either directly or using the `outputfiles` handler.
* Jobs will be tidied off the cluster within a few seconds of finishing. No job will be deleted by the web app until it is finished and has had it's logs and outputs written to S3
* Trying to submit jobs which use parameters exceeding those used in the validations rules will not be processed and will return an error with the reason for failure 
* The piezo web app does not currently support running spark jobs that require use of a mounted volume, additional configmap or kubernetes secrets. These are extensions that could be built into the web app in the future by building on the manifest populator. Note to successfully submit a job asking for use of these resources they would first need to be on the cluster. The web app could be extended to create the resources and then submit the job. Example manifests for setting up secrets or volumes can be found in the [examples](https://github.com/ukaea/piezo/tree/master/examples) directory. Configmaps can be created in the same way as setting up the [configuration and validation rules configmaps](https://github.com/ukaea/piezo/wiki/WebAppDeployment#important-step-before-first-deployment) or through [defining a manifest](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/#create-a-configmap).
* At present the Piezo web app runs python 2 and 3 spark jobs and Scala jobs (Scala jobs should work but are untested). Spark also supports running  R and Java jobs. Implementation of these should be straightforward if required in the future.  

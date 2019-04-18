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

## Log files

Logging for spark applications is performed using [Log4j 2](https://logging.apache.org/log4j/2.x/manual/index.html). By default the default parameters are used. It is possible to configure these either through a configmap or by setting the paramters individually as part of the manifest submitted to the spark operator for each job. A template file of the default parameters currently being used by spark can be found [here](https://github.com/apache/spark/blob/master/conf/log4j.properties.template).

Log files of long-running pods can be very log, and so requesting them via `kubectl` in console can be inefficient. To only return the most recent lines, use the tail argument. For example,

```
./src/kubectl.exe logs terrifying-penguin-sparkoperator-1234567890-abcde -n=spark-operator --tail=50
```
returns the 50 most recent lines of the spark operator pod.

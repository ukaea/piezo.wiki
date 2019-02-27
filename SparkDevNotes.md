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

Log files of long-running pods can be very log, and so requesting them via `kubectl` in console can be inefficient. To only return the most recent lines, use the tail argument. For example,

```
./src/kubectl.exe logs terrifying-penguin-sparkoperator-1234567890-abcde -n=spark-operator --tail=50
```
returns the 50 most recent lines of the spark operator pod.

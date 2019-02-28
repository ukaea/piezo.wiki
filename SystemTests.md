# System tests

System tests are written using the [Robot Framework](https://robotframework.org/).

## System tests structure

## Running system tests

Before/after running system tests delete all Spark jobs running on the Kubernetes cluster:
```
.\src\kubectl.exe delete sparkapplications --all
```

Note that this will destroy all jobs running, not just those created by the system test script. There is a [task to allow labelling of jobs](https://github.com/ukaea/piezo/issues/52), which would solve this issue (`kubectl delete` can take a label argument).

## Developing system tests

### Deploying

### References

API definitions for libraries used:
* [BuiltIn](http://robotframework.org/robotframework/latest/libraries/BuiltIn.html)
* [OperatingSystem](http://robotframework.org/robotframework/latest/libraries/OperatingSystem.html)
* [Requests](https://github.com/bulkan/robotframework-requests/blob/master/doc/RequestsLibrary.html) (download and open locally)
  - [response objects returned](http://docs.python-requests.org/en/master/api/#requests.Response)

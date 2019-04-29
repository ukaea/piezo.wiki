# System tests

System tests are written using the [Robot Framework](https://robotframework.org/).

The System Test framework is intended for use on a cloud computing environment (e.g. OpenStack) where there is also a cluster of the main system provisioned on separate VMs.

## System tests structure

An instance of [Minio](https://www.minio.io/) is running on the VM that hosts the system test environment. The test Spark jobs that are submitted to the Kubernetes cluster are configured to use this Minio instance for their S3 storage, allowing easy inspection of the files generated.

```
hadoopConf:
    fs.s3a.endpoint: http://172.16.113.201:9000
    fs.s3a.access.key: AKIAIOSFODNN7EXAMPLE
    fs.s3a.secret.key: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
```

## Setup

Setup requires a Unix OS (tested with Scientific Linux 7). If your local machine runs Windows, it is recommended that you set up a Linux VM.

Create a VM on the cloud with an SSH key pair. Scientific Linux 7 (without GUI) is recommended. You will need the IP address this is assigned and the username used to create it.

Copy the public and private keys to `~/.ssh/`. Add the public key to the authorized keys and set the permissions of the private key:
```
cd ~/.ssh/
sudo echo {public key name} >>> authorized_keys
sudo chmod 0600 {private key name}
```

Check that you can SSH into the cloud VM (you will likely need to confirm that you trust the host):
```
ssh-add ~/.ssh/{private key name}
ssh {user name}@{ip address}
```

Create a file named `hosts` in this directory (i.e. `SystemTests/hosts`) with content as follows:
```
default ansible_host={IP address} ansible_user={user name} ansible_ssh_private_key_file=~/.ssh/{private key name}

[webservers]
default
```

Navigate back to this directory, then run the Ansible playbook to install all the necessary packages on the System Test VM:
```
ansible-playbook --inventory=hosts playbook.yml
```

## Deploy Piezo

Deploy Piezo onto the Kubernetes cluster as for production ([link](https://github.com/ukaea/piezo/wiki/WebAppDeployment#deploying-on-openstack-kubernetes-cluster)).

We recommend setting a higher value of `TidyFrequency` during testing than during production ([link](https://github.com/ukaea/piezo/wiki/WebAppDeployment#tidy-frequency)).

## Running system tests

SSH into the VM and navigate to `/home/robot/`.

Source the Python virtual environments:
```
source SystemTests/venv/bin/activate
```

Run the system test scripts:
```
robot test_scripts/piezo.robot
```

This will output in console like this:

![System Tests Example Screenshot](images/SystemTestsExampleScreenshot.png)

The files created by Robot are useful for debugging and can be used as evidence that system tests passed for a pull request. Of the three, `log.html` is particularly useful.

Before/after running system tests delete all Spark jobs running on the Kubernetes cluster:
```
.\src\kubectl.exe delete sparkapplications -l userLabel=systemTest
```

## Developing system tests


### References

API definitions for libraries used:
* [BuiltIn](http://robotframework.org/robotframework/latest/libraries/BuiltIn.html)
* [Collections](http://robotframework.org/robotframework/latest/libraries/Collections.html)
* [OperatingSystem](http://robotframework.org/robotframework/latest/libraries/OperatingSystem.html)
* [Requests](https://github.com/bulkan/robotframework-requests/blob/master/doc/RequestsLibrary.html) (download and open locally)
  - [response objects returned](http://docs.python-requests.org/en/master/api/#requests.Response)
* [String](https://robotframework.org/robotframework/latest/libraries/String.html)

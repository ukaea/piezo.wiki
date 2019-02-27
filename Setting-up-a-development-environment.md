# Development Environment Set Up

## Installing Python 3
Python can be installed from [here](https://www.python.org/downloads/) or, on a Linux machine by using a package manager such as `yum`.

## Cloning the code base
First ensure that [git](https://git-scm.com/) is installed.

Clone the piezo repository from https://github.com/ukaea/piezo.git to a sensible location on your local disk.

## IDE
Install [PyCharm](https://www.jetbrains.com/pycharm/): the professional edition is preferable if possible, but the free community edition is fine if not.

Within Pycharm, open the `piezo_web_app` directory (subdirectory of `piezo`) as a project. If you mistakenly open `piezo`, then simply repeat the procedure to open `piezo_web_app` instead.

In *File > Settings*
1.  select *Project:piezo_web_app > Project Interpreter* on the left-hand pane, then click the cog symbol and _Add_ in the top-right. Select *Virtualenv Environment* in the left-hand pane, then *New environment* in the main pane. *Location* should end with `\piezo\piezo_web_app\venv`, and the *Base interpreter* should point to where you installed Python earlier. Leave the boxes _Inherit global site-packages_ and _Make available to all projects_ **unticked**. 
Note: you must also upgrade `setuptools` to it's latest version by finding it in the list of packages and running install.
2. select *Tools > Python Integrated Tools* in the left-hand pane. Set the *Package requirements file* to be `requirements.txt` (in the `piezo_web_app` directory). Set the *Default test runner* to be `pytest`.

Open `piezo_web_app/requirements.txt`. A warning box should appear near the top of the window informing you that a packages requirements are not satisfied, and prompting you to install them. Follow the link to install them all, and wait until they have installed (progress bar is near the bottom of the window).

## Configuration file
In order to execute the app, a `configuration.ini` file is required in `piezo_web_app/PiezoWebApp/`. An example template (`example_configuration.ini`) is supplied which can be copied and edited to contain appropriate values. Once updated, remember to save the file as `configuration.ini`.


```
[Logging]
LogFolderLocation = /Path/to/suitable/log/folder/location
LoggingLevel = INFO

[Application]
ApplicationPort = 8888
RunEnvironment = SYSTEM
K8sClusterConfigFile = /Path/to/config/for/k8s/to/run/jobs/on
```

## Running the web APP

### In the IDE
Open `piezo_web_app/PiezoWebApp/run_piezo.py` and click on the green triangle to the left of the line
```
if __name__ == "__main__":
```

## Setting up a kubernetes cluster and VM to use docker on

### Locally

The development machine runs inside a vagrant virtual machine. For this you will need to install the following software:
* [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
* [Vagrant](https://www.vagrantup.com/)


To start the machine navigate to the root of the repo and run
```
vagrant up
```

This will spin up and configure a 3 node kubernetes cluster running centos 7. The nodes are called `master-k8s` (the kubernetes master node), `node1-k8s` and `node2-k8s` (2 kubernetes worker nodes). All nodes should be joined and it will provide you with a working kubernetes cluster.

> Note the first time it runs it will provision the machines using Ansible, if you need to update the configuration of the machines then you can run `vagrant provision` at a later time as well.

Generally you will only need to log into the master machine which you can do by running

```
vagrant ssh
```

The vagrant file also launches a mini server on the master node that can be used as s3 storage during development.
 
The Minio server should boot up when the VM is first created, but may need restarting on subsequent boots of the VM.
Check the status of the Minio server with `systemctl status minio`: if it is down then the message returned will include `Active: failed`. To restart it, use the command `sudo systemctl start minio`.

The Minio server has a browser view at `172.28.128.10:9000`. The IP address is set in the [Vagrantfile](https://github.com/ukaea/piezo/blob/master/Vagrantfile) and the port is the Minio default.

The code is then mounted in the VM at `/vagrant`

On the master node you can add a [spark operator](https://github.com/ukaea/piezo/wiki/Spark), [monitoring services](https://github.com/ukaea/piezo/wiki/Monitoring) and a [harbor registry](https://github.com/ukaea/piezo/wiki/Harbor) by following the instructions on the relevant wiki pages.

To stop the machine run `vagrant halt`, to destroy the machine `vagrant destroy`.
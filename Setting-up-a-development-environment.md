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

## Running the web API

### In the IDE
Open `piezo_web_app/PiezoWebApp/run_piezo.py` and click on the green triangle to the left of the line
```
if __name__ == "__main__":
```

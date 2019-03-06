# Quick-Start: Deployment to a Development Environment

Note that you must have Vagrant and VirtualBox installed.

## Before deployment

[Configure the registry storage](HarborSetupRegistryStorage)

[Setup the secrets file](HarborSetupSecrets)

## Deployment

In a console on your local machine, navigate to the `code/harbor-deployment` directory and run
```
vagrant up
```

Once this has finished, you should be able to navigate to `172.28.128.170/harbor` in a browser. You will need to ignore the safety warning about an unrecognised certificate

## Administration

After deployment, you will be able to login to the service with the username `admin` and with the password given as `harbor_admin_password` in the secrets file (see above, in **Before deployment**).

If you cannot login, and are confident that you have entered the password correctly, then it is likely that Harbor has not actually installed correctly. See the [Troubleshooting](HarborTroubleshooting) page for advice.

## Pushing/Pulling images

Since the certificates used in the development environment are self-signed, Docker will need to be configured to trust what it perceives as an insecure registry. To do this, run the following commands:
```
sudo echo '{"insecure-registries": ["172.28.128.170:443"]}' > ~/daemon.json
sudo mv ~/daemon.json /etc/docker/
sudo systemctl restart docker
```

If this is being done on the same machine that Harbor is installed on, then the Docker restart will have knocked out the Harbor service. Reboot Harbor by following the instructions in the [Troubleshooting guide](HarborTroubleshooting).

When interacting with the Docker registry through the command line, be careful to specify the correct port. For example:
```
docker login 172.28.128.170:443
docker tag hello-world:latest 172.28.128.170:443/project1/hello-world:latest
docker push 172.28.128.170:443/project1/hello-world:latest
```

Similarly, to pull an image (once you are logged in):
```
docker pull 172.28.128.170:443/project1/hello-world:latest
```

Note that the user credentials used to push an image must be in a Project Admin or Developer role on the Harbor project. To pull an image, you need either the project to be public or to be added to the project (as any role).

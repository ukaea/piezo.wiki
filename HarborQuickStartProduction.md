# Quick-Start: Deployment to a Production Environment

## Before deployment

Once you have chosen a DNS for this service, change the value of `hostname` in `code/harbor-deployment/harbor-deployment.yml` to this DNS (it is currently `172.28.128.170` for development deployment). Also set `generate_ssl` to `false`.

[Add the SSL certificates](HarborSetupCertificates)

[Configure the Harbor database](HarborSetupDatabase)

[Configure the registry storage](HarborSetupRegistryStorage)

[Setup the secrets file](HarborSetupSecrets)

## Deployment

Deploy from a local machine with [Ansible](https://www.ansible.com) installed (Windows users may wish to create a Linux VM for this). Set up SSH keys on the server to allow remote provisioning from your ansible machine. Set up an [Ansible inventory](https://docs.ansible.com/ansible/latest/user_guide/intro_inventory.html) for the server (if you this already exists and includes more than the Harbor server, you may will to change the value of `hosts` on `code/harbor-deployment/harbor-deployment.yml`).

In a console, navigate to the `code/harbor-deployment` directory and run the command `ansible-playbook harbor-deployment.yml`.

## After deployment

After deployment, you should be able to login to the service with the username `admin` and with the password given as `harbor_admin_password` in the secrets file (see above, in **Before deployment**).

If you cannot login, and are confident that you have entered the password correctly, then it is likely that Harbor has not actually installed correctly. See the [Troubleshooting](HarborTroubleshooting) page for advice.

## Pushing/Pulling images

In the code snippets below, the DNS of the production deployment is show as `harbor.ccfe.ac.uk` for illustrative purposes. Replace with the actual DNS once it is registered.

In order to push/pull images you must first ensure that the project hosting the images exists and your user account has access to it.

Login to the Docker registry using the same credentials as you would on the browser portal:
```
docker login harbor.ccfe.ac.uk
```

To push an image, you must first tag it:
```
docker tag hello-world:latest harbor.ccfe.ac.uk/project1/hello-world:latest
docker push harbor.ccfe.ac.uk/project1/hello-world:latest
```

To pull an image:
```
docker push harbor.ccfe.ac.uk/project1/hello-world:latest
```

Note that the user credentials used to push an image must be in a Project Admin or Developer role on the Harbor project. To pull an image, you need either the project to be public or to be added to the project (as any role).

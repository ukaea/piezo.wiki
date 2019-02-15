# Setup: Certificates

You will need to purchase a 3rd-party SSL certificate. The common-name of the certificate must be the DNS chosen for the service. By default,
* the filename of the certificate should be the DNS followed by `.crt` (e.g. `harbor.ccfe.ac.uk.crt`), and it should be placed in the directory `/etc/ssl/public/` of the server OS
* the filename of the private key should be the DNS followed by `.key` (e.g. `harbor.ccfe.ac.uk.crt`), and it should be placed in the directory `/etc/ssl/private/` of the server OS
If you have a strong desire to change the filenames and/or locations, you will need to change the values of `ssl_cert` and `ssl_cert_key` in `alc-harbor/roles/harbor/templates/harbor.cfg.j2`.

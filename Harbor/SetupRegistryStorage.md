# Setup: Registry Storage

Two options for registry storage are currently implemented in this deployment package for Harbor:

* **S3 storage (recommended)**: set the values of the key-value pairs
  - `registry_storage_provider_name`, `s3_endpoint`, and `s3_bucket_name` in `roles/harbor/settings/public.yml`. Note that the bucket named here must be created separately before deploying Harbor.
  - `s3_access_key` and `s3_secret_key` in `roles/harbor/settings/secret.yml`


* **Local filesystem**: set the value of `registry_storage_provider_name` to `filesystem` in `roles/harbor/settings/public.yml`. Note that there is no automatic backup of images this way, and so server failure could lead to the complete loss of images stored this way.
  - Note that the other key-value pairs mentioned in the S3 storage option must still be present for Harbor to install, but they can take dummy values that will not be used.

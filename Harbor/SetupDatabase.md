# Setup: Database

The Harbor database server can either be created on the host machine (default), or Harbor can connect to an external, pre-existing database server.

* If taking the local database option, ensure that this is backed up regularly. The [documentation for PostgreSQL backup](https://www.postgresql.org/docs/9.1/backup.html) describes a number of options for this. By default, Harbor installs the database in the directory `/data/database/`.

* If connecting to an external database server, edit the `harbor_db_*` key-value pairs in `roles/harbor/settings/public.yml` with the appropriate information. The password is kept separately in `roles/harbor/settings/secret.yml` (see above).
  - Note that the DB user account will need elevated permissions to create tables, etc. The [Harbor documentation](https://github.com/goharbor/harbor/blob/master/docs/installation_guide.md#installation-steps) states that it should be the root user, but this is likely impractical.

# PostgreSQL

This role will install PostgreSQL.

## Supported versions

The following versions are supported by this role.

| Main  | Latest | EOL |
| ----- | ------ | --- |
| 18    | 18.7   | No  |
| 17    | 17.12  | No  |
| 16    | 16.16  | No  |
| 15    | 15.20  | No  |
| 14    | 14.25  | No  |
| 13    | 13.22  | Yes |
| 12    | 12.22  | Yes |
| 11    | 11.21  | Yes |
| 10    | 10.21  | Yes |
| 9.6   | 9.6.24 | Yes |
| 9.5   | 9.5.25 | Yes |

## Role variables

Variables with a default value defined in `defaults/` or `vars/` have their Default column left empty.

| Name                                       | Type   | Default | Description |
| ------------------------------------------ | ------ | ------- | ----------- |
| `postgresql_allowed_hosts_extra`           | list   |         | Specify which extra IPs or IP ranges to add to `pg_hba`. |
| `postgresql_archive_dir`                   | str    |         | The directory used for PostgreSQL WAL archiving. |
| `postgresql_clusters`                      | list   |         | A list of PostgreSQL clusters to manage. When empty, the flat variables describe the `main` cluster. See `postgresql_clusters` below for the full schema. |
| `postgresql_config_dir`                    | str    |         | The directory containing PostgreSQL configuration files. |
| `postgresql_config_options_extra`          | dict   |         | A dictionary of extra configuration options to add to `postgresql.conf`. |
| `postgresql_data_dir`                      | str    |         | The directory used for PostgreSQL data storage. |
| `postgresql_databases`                     | list   |         | A list of databases to create. Each entry is a dict with at least `name` and `owner`. See `postgresql_databases` below for the full schema. |
| `postgresql_debug`                         | bool   |         | Enable verbose debug output for role internals (role/owner/password lookups). |
| `postgresql_listen_address`                | str    |         | Define which IP address PostgreSQL should listen on. |
| `postgresql_listen_port`                   | int    |         | Define which port PostgreSQL should listen on. |
| `postgresql_log_directory`                 | str    |         | Specify the logging collector directory. |
| `postgresql_log_error_verbosity`           | str    |         | Configure error logging verbosity (TERSE, DEFAULT, or VERBOSE). |
| `postgresql_log_filename`                  | str    |         | Specify the logging collector filename format. |
| `postgresql_log_min_duration_statement`    | int    |         | Set `log_min_duration_statement` in milliseconds. |
| `postgresql_log_rotation_age`              | int    |         | Set `log_rotation_age` in minutes. |
| `postgresql_log_rotation_size`             | int    |         | Set `log_rotation_size` in kilobytes. |
| `postgresql_logging_collector`             | bool   |         | Whether to enable the logging collector. |
| `postgresql_max_connections`               | int    |         | Set the maximum number of connections. |
| `postgresql_max_locks_per_transaction`     | int    |         | Configure the maximum locks per transaction. |
| `postgresql_max_slot_wal_keep_size`        | str    |         | Configure the replication slot WAL keep size. |
| `postgresql_max_standby_streaming_delay`   | str    |         | Configure the delay before canceling standby queries. |
| `postgresql_max_wal_senders`               | int    |         | Configure the maximum number of WAL senders. |
| `postgresql_pg_hba_config_extra`           | list   |         | Add extra custom configuration entries to `pg_hba`. |
| `postgresql_pg_hba_local_auth_method`      | str    |         | Set the authentication method for local connections in `pg_hba`. |
| `postgresql_pg_repack`                     | bool   |         | Whether to install the pg_repack extension. |
| `postgresql_pg_repack_version`             | str    |         | The version of pg_repack to install. |
| `postgresql_pg_textsearch`                 | bool   |         | Whether to install the pg_textsearch extension. |
| `postgresql_pg_textsearch_version`         | str    |         | The version of pg_textsearch to install. |
| `postgresql_pgbackrest`                    | bool   |         | Whether to install and configure the pgBackRest utility. |
| `postgresql_pgbackrest_pgs`                | list   |         | A list of PostgreSQL instances to configure for pgBackRest. |
| `postgresql_pgbackrest_repos`              | list   |         | A list of pgBackRest repository configurations. |
| `postgresql_pgbackrest_version`            | str    |         | The version of pgBackRest to install. |
| `postgresql_pgroonga`                      | bool   |         | Whether to install the PGroonga extension. |
| `postgresql_pgtop`                         | bool   |         | Whether to install the pgtop utility. |
| `postgresql_pgvector`                      | bool   |         | Whether to install the pgvector extension. |
| `postgresql_pgvector_version`              | str    |         | The version of pgvector to install. |
| `postgresql_postgis`                       | bool   |         | Whether to install and configure the PostGIS extension. |
| `postgresql_postgis_gdal_version`          | str    |         | The version of the GDAL library to install with PostGIS. |
| `postgresql_postgis_proj_version`          | str    |         | The version of the PROJ library to install with PostGIS. |
| `postgresql_postgis_version`               | str    |         | The version of PostGIS to install. |
| `postgresql_role_mode`                     | str    |         | Whether to run install, config, or all tasks. |
| `postgresql_roles`                         | list   |         | A list of PostgreSQL roles with their database privileges. See `postgresql_roles` below for the full schema. |
| `postgresql_service_dependencies`          | list   |         | A list of other services to start before starting PostgreSQL. |
| `postgresql_shared_buffers`                | str    |         | Configure the shared buffer size. |
| `postgresql_shared_preload_libraries`      | list   |         | A list of shared preload libraries. |
| `postgresql_timescaledb`                   | bool   |         | Whether to install the TimescaleDB extension. |
| `postgresql_timescaledb_plugin_version`    | str    |         | The version of TimescaleDB to install. |
| `postgresql_type`                          | str    |         | The type of PostgreSQL to install (server or client). |
| `postgresql_users`                         | list   |         | A list of PostgreSQL users with their database privileges. See `postgresql_users` below for the full schema. |
| `postgresql_version`                       | str    |         | The version of PostgreSQL to install. |
| `postgresql_version_addition`              | str    |         | The pgdg package addition for the selected PostgreSQL version (for example `1` in `18.3-1.pgdg12+1`). |
| `postgresql_wal_keep_segments`             | int    |         | Configure the WAL keep segments for PostgreSQL versions below 13. |
| `postgresql_wal_keep_size`                 | int    |         | Configure the WAL keep size in megabytes. |
| `postgresql_wal_level`                     | str    |         | Configure the WAL level (replica, minimal, or logical). |
| `postgresql_work_mem`                      | str    |         | Configure the work memory size. |

Example for `postgresql_pg_hba_config_extra`:

```yaml
postgresql_pg_hba_config_extra:
  - type: "host"
    database: "replication"
    user: "replication"
    address: "10.5.136.70/32"
    method: "trust"
  - type: "host"
    database: "all"
    user: "barman"
    address: "10.5.136.70/32"
    method: "md5"
```

Example for `postgresql_config_options_extra`:

```yaml
postgresql_config_options_extra:
  "log_connections": "yes"
  "log_destination": "'syslog'"
```

## PostgreSQL clusters

A host runs one PostgreSQL cluster by default, named `main`, which is created by the PostgreSQL packages. The role can manage additional clusters of the same major version through the `postgresql_clusters` variable. When the list is empty, the role builds a single `main` cluster from the flat variables (`postgresql_listen_port`, `postgresql_shared_buffers`, `postgresql_databases`, `postgresql_roles` and so on), so existing playbooks keep working unchanged.

When the list is set, it must contain a cluster named `main`. Every entry has a `name` (letters, digits, underscores and hyphens) and, for every cluster other than `main`, a unique `port`. The databases, users and roles of a cluster are defined inside its entry with the same schema as `postgresql_databases`, `postgresql_users` and `postgresql_roles`. The `main` cluster must define `users` or `roles`, other clusters only when they have `databases`. The following keys override the matching flat variable for that cluster and fall back to the flat variable when absent: `listen_address`, `max_connections`, `shared_buffers`, `max_locks_per_transaction`, `work_mem`, `max_wal_senders`, `wal_keep_size`, `max_slot_wal_keep_size`, `wal_keep_segments`, `wal_level`, `max_standby_streaming_delay`, `logging_collector`, `log_error_verbosity`, `log_directory`, `log_rotation_age`, `log_rotation_size`, `log_min_duration_statement`, `shared_preload_libraries`, `config_options_extra`, `pg_hba_local_auth_method`, `allowed_hosts_extra` and `pg_hba_config_extra`. The `log_filename` of the `main` cluster falls back to `postgresql_log_filename`, other clusters default to `postgresql-<version>-<name>.log`.

Clusters other than `main` are created with `pg_createcluster` when they do not exist yet, using the `locale` (default `en_US.UTF-8`) and `encoding` (default `UTF8`) keys of the entry. The `locale` also sets `lc_messages`, `lc_monetary`, `lc_numeric` and `lc_time` in the `postgresql.conf` of every cluster, including `main`. Clusters other than `main` are started by the role when they are not running. The run state of the `main` cluster is left alone, like before: a changed configuration creates the restart marker and the cluster is restarted with the `postgresql_force_restart` tag. The role connects to the port a cluster is actually running on, so a changed port keeps working until that restart.

An entry with `removed: true` stops and drops the cluster with `pg_dropcluster`, including its data and its pgpass files. Removed clusters are processed first, so another cluster can take over the port in the same run. The `main` cluster cannot be removed. A cluster that is simply deleted from the list is left untouched. Remove a dropped cluster from `postgresql_pgbackrest_pgs` as well, since its `conf.d` directory no longer exists.

```yaml
postgresql_clusters:
  - name: main
    databases:
      - name: app_db
        owner: app_owner
    roles:
      - name: app_owner
  - name: analytics
    port: 5433
    shared_buffers: "1GB"
    databases:
      - name: analytics_db
        owner: analytics_owner
    roles:
      - name: analytics_owner
  - name: legacy
    port: 5434
    removed: true
```

Notes:

- Replication through the `dbservers` group is only supported on the `main` cluster. Other clusters always act as a master.
- Extensions and packages are installed per major version and are shared by all clusters. The `postgresql_pgbackrest_pgs` list defaults to the `main` cluster and must be extended by hand for clusters that need backups.
- The password files are stored in `/root/.postgresql/<cluster>/.pgpass.<role>` with the port of the cluster. For the `main` cluster, `/root/.postgresql/.pgpass.<role>` is a symlink to that file, so other roles keep finding the passwords. Existing files are moved to the cluster directory on the first run.
- The local facts in `ansible_local.postgresql` keep describing the `main` cluster at the top level and list every cluster under `clusters`. A cluster that is left off the list stays on the host and therefore stays in the facts until it is removed with `removed: true`.
- Each cluster gets its own restart marker (`/.postgresql_<version>-<name>_restart_required`) and is restarted with the `postgresql_force_restart` tag. The `Create restart file` and `Force restart PostgreSQL` handlers only act on the clusters whose configuration changed in the run.
- Override templates in `templates/override/` are rendered once per cluster and must use the `postgresql_cluster` variable instead of the flat variables.

## PostgreSQL databases and users

The PostgreSQL databases are defined via the `postgresql_databases` variable. It contains a list of dicts. Every dict entry has a `name` and an `owner` property. For example:

```yaml
postgresql_databases:
  - name: example_db
    owner: example_user
```

> **Note**: `postgresql_users` is kept for backwards compatibility. For new configurations, prefer [`postgresql_roles`](#postgresql-roles), which offers more flexibility (for example, default privileges on newly created objects). Only one of `postgresql_users` or `postgresql_roles` may be defined at a time.

The PostgreSQL users are defined via the `postgresql_users` variable. It contains a list of dicts. Every dict has a `name` which is the role name and a list of databases below the `database` property. The database property contains a list of databases and privileges for that database. It is limited to only database, function, sequence for table privileges. All users are getting `SCHEMA` privileges on the database. When specific privileges are not present, only the owner can access the database. An example is provided below:

```yaml
postgresql_users:
  - name: example_user
    databases:
      - name: example_db
        database_privileges:
          - ALL
        function_privileges:
          - ALL
        sequence_privileges:
          - ALL
        table_privileges:
          - ALL
  - name: example_read_only_user
    databases:
      - name: example_db
        database_privileges:
          - CONNECT
        function_privileges:
          - SELECT
        sequence_privileges:
          - SELECT
        table_privileges:
          - SELECT
  - name: metabase
    databases:
      - name: metabase
```

## PostgreSQL roles

The PostgreSQL privileges are defined via the `postgresql_roles` variable. It contains a list of dicts. Every dict has a `name` which is the name of the role and a list of databases below the `database` property. The database property contains a list of databases, privileges and default privileges. The privileges list contains a list of dicts with the specific privileges. The privilege dict contains the `type` of privilege, on which objects the privileges apply using `objs` and a list of privileges via `privs`. The default privileges property allows the role to automatically obtain privileges on newly created items in the database. For example a new schema.

More information can be found on the [Grant or revoke privileges on PostgreSQL database objects](https://docs.ansible.com/projects/ansible/latest/collections/community/postgresql/postgresql_privs_module.html) page of the [community.postgresql](https://docs.ansible.com/projects/ansible/latest/collections/community/postgresql/index.html) collection.

An example:

```yaml
postgresql_roles:
  - name: example_role
    database:
      - name: example_db
        privileges:
          - type: database
            privs:
              - ALL
          - type: table
            objs: ALL_IN_SCHEMA
            privs:
              - ALL
          - type: sequence
            objs: ALL_IN_SCHEMA
            privs:
              - ALL
        default_privileges:
          - objs:
              - TABLES
              - SEQUENCES
            privs:
              - ALL
  - name: example_readonly_role
    database:
      - name: example_db
        privileges:
          - type: database
            privs:
              - CONNECT
          - type: table
            objs: ALL_IN_SCHEMA
            privs:
              - SELECT
          - type: sequence
            objs: ALL_IN_SCHEMA
            privs:
              - SELECT
        default_privileges:
          - objs:
              - TABLES
              - SEQUENCES
            privs:
              - SELECT
```

## pgBackRest secrets

pgBackRest secrets should be set manually in the `/etc/pgbackrest/conf.d/` directory.
You can define `[directives]` in these that already exist in the global config to set a secret.

```bash
[global]
repo1-s3-key=$access-key
repo1-s3-key-secret=$secret-key
repo1-cipher-pass=$long-passphrase
```

For example using Minio Object Storage with encrypted backups:

```yaml
postgresql_pgbackrest_repos:
  - name: repo1
    # example retention 6 week + last 7 days
    retention_full: 6
    retention_diff: 7 # if not set diff expires when the full which the diff depends on is expired, a full counts towards diff total
    type: s3
    s3_bucket: 10000-bucketname
    s3_endpoint: shared.s3.exonet.io
    s3_region: us-east-1 # required for Minio
    s3_uri_style: path # required for Minio, use `host` for AWS
    encrypted: true
    cipher_type: aes-256-cbc
    path: /pgbackrest
```

## pg_textsearch

**Note**: Installing pg_textsearch requires adding it to shared_preload_libraries, which means PostgreSQL must be restarted before the extension can be added/enabled.

Enable the extension per database (run once in each DB that should use it):

```sql
CREATE EXTENSION pg_textsearch;
```

pg_textsearch upgrades are a two-step process:

1. Install the new pg_textsearch version using this role.
2. Manually update each database that uses the extension (run once per DB that uses pg_textsearch):

```sql
ALTER EXTENSION pg_textsearch UPDATE;
```

## pgvector

Enable the extension per database (run once in each DB that should use it):

```sql
CREATE EXTENSION vector;
```

pgvector upgrades are a two-step process:

1. Install the new pgvector version using this role.
2. Manually update each database that uses the extension (run once per DB that uses pgvector):

```sql
ALTER EXTENSION vector UPDATE;
```

## TimescaleDB

This extension will probably only run on the latest PostgreSQL version within the major version. For example, you need PostgreSQL 15.14 instead of 15.13.

Package filenames of TimescaleDB versions after 2.23.0 contain a build number per PostgreSQL major version. These build numbers are listed in `postgresql_timescaledb_plugin_version_download_map` in `vars/main.yml`, so a new TimescaleDB version must be added there before it can be installed. The build number is also the minimum PostgreSQL version the package requires (for example, `1806` requires PostgreSQL 18.6), and the role fails early when `postgresql_version` is lower.

**Note**: Installing TimescaleDB requires adding it to shared_preload_libraries, which means PostgreSQL must be restarted for this change to take effect.

## Example playbook

```yaml
- hosts: databases

  vars:
    postgresql_databases:
      - name: example_db
        owner: example_owner

    postgresql_roles:
      - name: example_owner
      - name: example_readonly
        database:
          - name: example_db
            privileges:
              - type: database
                privs:
                  - CONNECT
              - type: table
                objs: ALL_IN_SCHEMA
                privs:
                  - SELECT

  tasks:
    - name: PostgreSQL
      block:
        - ansible.builtin.include_role:
            name: ansible-role-postgresql
          vars:
            postgresql_version: "18.3"
            postgresql_listen_address: "*"
            postgresql_allowed_hosts_extra:
              - 10.0.0.0/24
```

## Testing

Run Molecule from the role directory:

```shell
molecule test
```

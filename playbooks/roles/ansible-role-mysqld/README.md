# MySQL

This role will install MySQL or MariaDB.

## Supported versions

This role supports MySQL 5.6, 5.7, 8.0, 8.4 and 9.7.

Latest supported versions:

| Version |
| ------- |
| 9.7.4.1 |
| 8.4.13.1 |
| 8.0.46  |
| 5.7.44  |
| 5.6.51  |

MariaDB 10.6 and later is supported as a flavor, see [MariaDB](#mariadb).

## Instances

The role manages every MySQL instance of a host in a single invocation, so the instances can be
defined in `group_vars` and `host_vars`:

```yaml
mysqld_instances:
  - name: default
    version: "9.7.0"
  - name: instance01
    version: "8.4.9"
    port: 3307
```

Every `mysqld_*` variable below is a host level default for all instances. Drop the `mysqld_`
prefix to set it for a single instance, where it overrides the value set in `group_vars`,
`host_vars` or the play. An instance may only carry a setting the role reads; a name it does not
know, such as a typo or a legacy name, is refused rather than ignored. An instance entry is applied
as a block variable, so a `mysqld_*` variable that outranks those still wins over the entry: a role
parameter, `include_vars`, `set_fact` or `-e`. The role refuses to run when it finds such a value
overriding an instance, so a legacy invocation cannot silently reconfigure the instances of a host.
Define the instances and their settings in the same place:

```yaml
# group_vars/dbservers.yml
mysqld_max_connections: 400
mysqld_innodb_buffer_pool_size: "4G"

mysqld_instances:
  - name: default
    version: "9.7.0"
  - name: reporting
    version: "9.7.0"
    port: 3307
    innodb_buffer_pool_size: "1G"
```

Paths, the MySQL user and group and the service name are derived from the instance name, and the
package and its version dependent defaults from the instance version. Set a path host wide only
when the host has a single instance: the role refuses to install two instances that share a data,
configuration, log or socket path.

A host level value is resolved once, before the instances are, so it cannot vary per instance.
`mysqld_data_path: "/data/{{ mysqld_instance }}"` in `group_vars` gives every instance the path of
the default instance, instead of a path per instance. Set a value that differs per instance on the
instance itself. An instance entry is resolved at that same moment, so a value in it reads the host
level variables only: it cannot read a setting of its own instance. A host level value that reads
a setting which only exists per instance, such as `mysqld_options_extra` reading `mysqld_data_path`,
has nothing to read at that moment, and the role stops and names both variables. Put such a value
on the instances instead. Other `mysqld_*` variables of the play are left alone: only the settings
listed below are read.

The steps that serve the host as a whole, such as the package dependencies, the logrotate override
and the MOTD script, run when any instance asks for them, so an instance may carry its own
`role_mode` or `type` without losing what it needs.

`contrib/convert-to-mysqld-instances.py` converts a playbook that invokes the role once per
instance into a single invocation, and refuses the playbooks where these rules get in the way. It
merges invocations that sit next to each other and run the same way, moves the settings they share
into the variables of the play, and leaves the ones that differ on their instance. Invocations that
are separated by other tasks, or that differ in a keyword such as `when`, `tags`, `delegate_to` or
`tasks_from`, are left alone. The task names and comments of the merged invocations are worth a
read afterwards: only the first invocation of a group survives, with its own name and comments.

The `dbservers` variable is read host wide and may be set per instance as well.

The JDBC connector is installed once for the host, because it has a single installation path. Its
version follows the first instance of the list unless `mysqld_jdbc_connector_version_major` is set.

The `restart mysqld` handler restarts the `default` instance, or the first server instance of the
list on a host without a `default` instance, using the service name that instance resolved to. A
handler has no knowledge of the instance it is notified for, so the role restarts the other
instances itself: after a version change, after the instance has been bootstrapped, and on a
configuration change when the `mysql_force_restart` tag is given. A configuration change without
that tag only writes the restart_required file, as it does for the `default` instance.

After a version change, an instance with `role_mode: all` is restarted once its configuration for
the new version is written, because a new version may refuse an option of the old one, such as
`default_authentication_plugin` on MySQL 8.4. With `role_mode: install` the playbook writes that
configuration, so the role restarts the instance at the end of the installation and the playbook
has to keep the configuration valid for both versions.

A version change writes `/.mysqld_version_restart_required` (or
`/.mysqld-<instance>_version_restart_required`), which the init script removes once the new version
started. A run that stops before the restart, or a restart that fails, leaves the file in place, so
the next run restarts the instance even though the version no longer changes. The MOTD lists it
like the restart_required file. Unlike that file, it restarts MySQL without the
`mysql_force_restart` tag, because the new binaries are already in place.

Which instance the handler targets is collected per play, and a play is told apart by its name.
Two plays that carry no `name` and the same `hosts` pattern count as one, so the second play keeps
the instance the first one picked. Name the plays to keep them apart.

An instance that is removed from `mysqld_instances` is no longer managed. The role does not remove
its service, configuration or data.

### Single invocation per instance

Invoking the role once per instance with `mysqld_instance` keeps working. It is used when
`mysqld_instances` is empty and cannot be combined with it.

## Role Variables

Default values are only listed when they are not defined in `defaults/` or `vars/`.

Variables whose default derives from the instance name or the MySQL version are defined in `vars/`
rather than `defaults/`, so they can be resolved per instance. That does not make them internal:
they are set host wide under their `mysqld_` name and per instance without the prefix, exactly like
every other variable here.

| Name                                     | Type | Default | Description |
| ---------------------------------------- | ---- | ------- | ----------- |
| `mysqld_base_path`                       | str  |         | Path to the unpacked MySQL package. Derived from the install path and the package directory. |
| `mysqld_base_symlink_path`               | str  |         | Path to the symlink that points at the MySQL version in use. Derived from the install path. |
| `mysqld_bind_address`                    | str  |         | Define which IP address to bind MySQL on. |
| `mysqld_binlog_expire_logs_seconds`      | int  |         | Set binlog expire logs in seconds (MySQL >= 8.4, and MariaDB). |
| `mysqld_character_set_server`            | str  |         | Set the server default character_set_server. Role defaults are: 'latin1' if < 8.0 (MariaDB < 11.6) else 'utf8mb4'. |
| `mysqld_collation_server`                | str  |         | Set the server default collation_server. Role defaults are: 'latin1_swedish_ci' if < 8.0 (MariaDB < 11.6) else 'utf8mb4_0900_ai_ci' (MariaDB: 'utf8mb4_uca1400_ai_ci'). |
| `mysqld_config_path`                     | str  |         | Path to the config directory. |
| `mysqld_connect_timeout`                 | int  |         | Set connect timeout. |
| `mysqld_container_image`                 | bool |         | Whether the installation type is a container image. This is only used in container builds. |
| `mysqld_data_path`                       | str  |         | Path to the data directory. |
| `mysqld_default_authentication_plugin`   | str  |         | Set the default authentication plugin (MySQL 8.0 to 8.3, not MariaDB). On MySQL 8.4, `caching_sha2_password` converts the accounts of the role ahead of an upgrade to MySQL 9, see [Upgrading to MySQL 9](#upgrading-to-mysql-9). |
| `mysqld_event_scheduler`                 | str  |         | The scheduler has 3 states: ON, OFF, DISABLED. By default the scheduler is set to ON or OFF depending on MySQL version, and to OFF on MariaDB. |
| `mysqld_expire_logs_days`                | int  |         | Set binlog expire logs in days (MySQL <= 8.0, not MariaDB). |
| `mysqld_flavor`                          | str  |         | Whether to install `mysql` or `mariadb`. See [MariaDB](#mariadb). |
| `mysqld_glibc_version`                   | str  |         | The glibc version of the MySQL package to download. Derived from the MySQL version. Not used for MariaDB. |
| `mysqld_group`                           | str  |         | The group that owns the MySQL files. Derived from the instance name. |
| `mysqld_i_love_defaults`                 | bool |         | Override the defaults check. |
| `mysqld_init_connect`                    | str  |         | A string to be executed by the server for each client that connects. |
| `mysqld_innodb_buffer_pool_chunk_size`   | str  |         | Set innodb_buffer_pool_chunk_size. |
| `mysqld_innodb_buffer_pool_instances`    | int  |         | Set number of innodb_buffer_pool_instances (MySQL only, MariaDB removed it in 10.6). |
| `mysqld_innodb_buffer_pool_size`         | str  |         | Set innodb_buffer_pool_size. |
| `mysqld_innodb_lock_wait_timeout`        | int  |         | Set innodb lock_wait_timeout. |
| `mysqld_innodb_log_file_size`            | str  |         | Set innodb_log_file_size (MariaDB, and MySQL before 8.0.30, which deprecated it). |
| `mysqld_innodb_print_all_deadlocks`      | int  |         | Set innodb_print_all_deadlocks. |
| `mysqld_innodb_redo_log_capacity`        | str  |         | Set innodb_redo_log_capacity (MySQL >= 8.0.30, not MariaDB). |
| `mysqld_innodb_rollback_on_timeout`      | int  |         | Enable (1) or disable (0) innodb_rollback_on_timeout. |
| `mysqld_innodb_temp_data_file_path`      | str  |         | Set innodb_temp_data_file_path. |
| `mysqld_install_path`                    | str  |         | Path the MySQL package is installed under. Derived from the instance name. |
| `mysqld_instance`                        | str  |         | Instance name, for a single invocation per instance. Paths will append the instance name. |
| `mysqld_instances`                       | list |         | The MySQL instances of the host. Each entry takes a `name` and any variable of this table without the `mysqld_` prefix, except the `mysqld_jdbc_connector*` ones, which are read for the host as a whole. An entry that carries any other name is refused. |
| `mysqld_interactive_timeout`             | int  |         | Set interactive_timeout in seconds. |
| `mysqld_jdbc_connector`                  | bool |         | Whether to install the JDBC connector. |
| `mysqld_jdbc_connector_version`          | str  |         | The JDBC connector version to install. Derived from the major version. |
| `mysqld_jemalloc`                        | bool |         | Whether to preload jemalloc for the MySQL service. A restart of MySQL is required to activate or deactivate it. |
| `mysqld_jemalloc_library_path`           | str  |         | Path to the jemalloc library that is preloaded when `mysqld_jemalloc` is enabled. |
| `mysqld_join_buffer_size`                | str  |         | Set join_buffer_size. |
| `mysqld_local_infile`                    | int  |         | Set local-infile. Disabled by default for security reasons. |
| `mysqld_log_bin_trust_function_creators` | int  |         | Enable (1) or disable (0) log_bin_trust_function_creators. |
| `mysqld_log_path`                        | str  |         | Path to the log directory. |
| `mysqld_log_slow_extra`                  | int  |         | Enable (1) or disable (0) log_slow_extra (MySQL >= 8.0.14, not MariaDB). |
| `mysqld_logrotate_error_files`           | int  |         | Set the maximum amount of error files that logrotate keeps. |
| `mysqld_logrotate_slow_files`            | int  |         | Set the maximum amount of slow files that logrotate keeps. |
| `mysqld_long_query_time`                 | int  |         | Set long_query_time in seconds. |
| `mysqld_lower_case_table_names`          | int  |         | Set case sensitivity of table names in queries. Changing this var after initial setup requires reinitialization of MySQL. |
| `mysqld_manage_passwords`                | bool |         | Update MySQL user password when the password in the `/root/.mysql/.my.user.cnf` file is changed. Also required to convert the accounts to `caching_sha2_password` when upgrading to MySQL 9. |
| `mysqld_manage_passwords_slave`          | bool |         | Update MySQL user password when the password in the `/root/.mysql/.my.user.cnf` file is changed when MySQL is slave. Note: normally the master takes care of the users so only use this in special cases where the slave needs to manage the users. |
| `mysqld_max_allowed_packet`              | str  |         | Set max_allowed_packet size. |
| `mysqld_max_connections`                 | int  |         | Set max_connections. |
| `mysqld_max_heap_table_size`             | str  |         | Set max_heap_table_size. |
| `mysqld_max_user_connections`            | int  |         | Set max_user_connections. |
| `mysqld_mysqlx`                          | int  |         | Whether to enable (1) or disable (0) the mysqlx interface (MySQL >= 8.0, not MariaDB). |
| `mysqld_net_read_timeout`                | int  |         | Set net_read_timeout in seconds. |
| `mysqld_net_write_timeout`               | int  |         | Set net_write_timeout in seconds. |
| `mysqld_open_files_limit`                | int  |         | Set open_files_limit. |
| `mysqld_options_extra`                   | dict |         | Provide extra configuration options. |
| `mysqld_package_directory`               | str  |         | The directory inside the MySQL package. Derived from the MySQL and glibc versions. |
| `mysqld_package_download_url`            | str  |         | The URL the MySQL package is downloaded from. Derived from the package file. |
| `mysqld_package_file`                    | str  |         | The file name of the MySQL package. Derived from the package directory and the MySQL version. |
| `mysqld_performance_schema`              | int  |         | Enable (1) or disable (0) performance_schema. Disabled by default on MariaDB. |
| `mysqld_port`                            | int  |         | Port number on which the instance will listen. |
| `mysqld_query_cache_limit`               | str  |         | Set query_cache_limit (deprecated in MySQL 8). |
| `mysqld_query_cache_size`                | str  |         | Set query_cache_size (deprecated in MySQL 8). Left out on MariaDB while `mysqld_query_cache_type` is `0`, because MariaDB turns the query cache on when its size is set. |
| `mysqld_query_cache_type`                | int  |         | Set query_cache_type (deprecated in MySQL 8). |
| `mysqld_replica_log_bin`                 | bool |         | Keep a binary log on a replica (`log_bin`, `binlog_format = ROW` and `log_replica_updates`), for tools that read the binary log of the replica such as change data capture. Without it a replica runs with `skip_log_bin`. Only applies to a host that is not the master in `dbservers` and has replication enabled. Other binary log settings a tool needs, such as `binlog_row_metadata = FULL`, go in `mysqld_options_extra`. |
| `mysqld_replicate_wild_ignore_table`     | str  |         | Filter tables to ignore in replication with wildcard support. |
| `mysqld_role_mode`                       | str  |         | Whether to run install, config or all tasks. |
| `mysqld_secure_file_priv`                | str  |         | Set secure_file_priv. `NULL` disables this functionality which is preferred for security reasons. MariaDB does not accept `NULL` and defaults to `/var/lib/mysql-files` (`/var/lib/mysql-files-<instance>` for a named instance), which the role creates. |
| `mysqld_service_name`                    | str  |         | The name of the systemd service. Derived from the flavor and the instance name. |
| `mysqld_slow_query_log`                  | int  |         | Enable (1) or disable (0) slow_query_log. |
| `mysqld_socket_path`                     | str  |         | Path to the MySQL socket. Derived from the instance name. |
| `mysqld_sql_mode`                        | str  |         | Set the mysql_mode to `mysqld_sql_mode_default_57` or `mysqld_sql_mode_default_8` depending on MySQL version, or to the MariaDB default on MariaDB. |
| `mysqld_sql_mode_default_57`             | str  |         | Default mysql_mode of MySQL 5.7. |
| `mysqld_sql_mode_default_8`              | str  |         | Default mysql_mode of MySQL 8. |
| `mysqld_table_definition_cache`          | int  |         | Set table_definition_cache. |
| `mysqld_table_open_cache`                | int  |         | Set table_open_cache. |
| `mysqld_tmp_table_size`                  | str  |         | Set tmp_table_size. |
| `mysqld_transaction_isolation`           | str  |         | Set the transaction isolation level. |
| `mysqld_type`                            | str  |         | The type of MySQL to install (server or client). |
| `mysqld_user`                            | str  |         | The user that runs MySQL and owns its files. Derived from the instance name. |
| `mysqld_user_config_path`                | str  |         | Path to the MySQL root credentials file. Derived from the instance name. |
| `mysqld_version`                         | str  |         | The version of MySQL to install. |
| `mysqld_wait_timeout`                    | int  |         | Set wait_timeout. |

Because of backwards compatibility the default for the `mysqld_data_path` is `/home/mysql` as opposed to `/var/lib/mysql`.
However when an instance name is given with `mysqld_instance`, the `mysqld_data_path` will default to
`/var/lib/mysql-[instance name]` which conforms to the new `/var/lib/` location for the mysqld data directory.
When `/home/mysql` is not used anymore the default for `mysqld_data_path` can be changed to `/var/lib/mysql`
for single instance also.

## MariaDB

Set `mysqld_flavor` to `mariadb` to install MariaDB 10.6 or later instead of MySQL, host wide or as
`flavor` on an instance. Instances of both flavors can run on the same host.

```yaml
mysqld_instances:
  - name: default
    flavor: mariadb
    version: "11.4.13"
```

A MariaDB instance uses the same paths as a MySQL instance, which are also the paths
`ansible-role-mariadb` used, so a host installed with that role can switch to this one. Its service
is called `mariadb`, or `mariadb-<instance>` for a named instance, like `ansible-role-mariadb` called
it. The character set, collation, SQL mode, event scheduler and performance schema default to what
MariaDB itself uses, instead of the MySQL defaults of this role.

The differences with MySQL:

- The accounts keep `mysql_native_password`. The `caching_sha2_password` settings and the
  conversion in [Upgrading to MySQL 9](#upgrading-to-mysql-9) only apply to MySQL.
- MariaDB does not upgrade its system tables itself, so the role runs `mariadb-upgrade` after the
  instance was restarted on a new version.
- MariaDB does not accept `"NULL"` for `mysqld_secure_file_priv`, and without the setting it allows
  file import and export everywhere. So file import and export are limited to
  `/var/lib/mysql-files` by default (`/var/lib/mysql-files-<instance>` for a named instance), which
  the role creates. A directory set by hand must exist already. `"NULL"` leaves the setting out,
  which allows file import and export everywhere.
- The role refuses to switch an installed instance from one flavor to the other.

When a host moves from `ansible-role-mariadb`:

- Set `mysqld_data_path` to the data directory the old role used (`mariadb_data_path`, often
  `/var/lib/mysql`). Otherwise the role points `/usr/local/mysql/data` at an empty `/home/mysql`,
  and MariaDB starts without its data after the next restart. The role fails when the path
  differs from `data_path` in `mariadb_instances.fact`.
- The old role did not set `secure_file_priv`, so file import and export were allowed everywhere.
  After the move they are limited to `/var/lib/mysql-files`, unless `mysqld_secure_file_priv` is
  set.
- The old `my.cnf` has no `datadir`, so MariaDB reaches the data through the `/usr/local/mysql/data`
  link until the role runs in `all` mode and writes `datadir`.
- `/etc/init.d/mariadb` and `/etc/logrotate.d/mysql` are replaced by this role's versions. Old
  rotated logs with a date in their name are not cleaned up.
- `mariadb_instances.fact` stays behind. The monitoring role reads `mysql_instances.fact` first.

## Using jemalloc

Setting `mysqld_jemalloc` to `true` installs the `libjemalloc2` package and adds a systemd override for the MySQL
service that preloads jemalloc through `LD_PRELOAD`. This replaces the default glibc memory allocator, which can
reduce memory fragmentation on servers with many connections.

On an existing installation MySQL is not restarted automatically when the override is added, changed or
removed. Until MySQL is restarted manually, the allocator stays as it is and the MOTD announces that a restart
is required. A fresh installation starts with the override already in place.

## Upgrading MySQL

MySQL upgrades a data directory in place to the next release series only: 5.6 to 5.7, 5.7 to 8.0,
8.0 to 8.4 and 8.4 to 9.7. Raise `mysqld_version` one series at a time and run the role for each.
The role refuses to skip a series or to go back to an older one, and changes nothing then.

A new version refuses to start with options that an older version still accepted, such as
`query_cache_size` and `NO_AUTO_CREATE_USER` in `sql_mode` on MySQL 8.0,
`default_authentication_plugin` on MySQL 8.4, `mysql_native_password` on MySQL 9 and
`innodb_log_file_size` on MySQL 9.3. With
`mysqld_role_mode` `all`, the role writes the configuration of the new version before the new
version starts, also when MySQL does not run at that moment, so `my.cnf` needs no manual changes.
MySQL then upgrades the data directory itself on its first start.

Before it changes anything, the role checks the configuration the new version will start on and
fails when it holds an option that the new version removed. With `mysqld_role_mode` `all` that is
the configuration the role writes, so an option in `mysqld_options_extra`, a `mysqld_sql_mode` with
`NO_AUTO_CREATE_USER` or an override template stops the upgrade. The `mysqld_query_cache_*`
settings do not, because the role only writes them for MySQL 5.7. With `mysqld_role_mode`
`install`, the playbook manages `my.cnf` itself, so the role checks the `my.cnf` on the host. That
file was written for the installed version, and the role starts the new version on it before the
playbook writes it again. Leave the option out of the `my.cnf` template of the playbook for the new
version, and remove it from the file on the host before the upgrade, by hand or with a task that
runs before the role. A template that only leaves it out for the new version still writes it at the
installed version, so running the playbook at that version does not remove it.
`_mysqld_removed_options` in `vars/main.yml` lists the options and the version that removed them.

When a run installed a new version and stopped before it started it, while MySQL did not run, the
data directory may still hold the older series. The role then only accepts that new version, so the
next run finishes the upgrade before a later series or a rollback is tried.

These checks cover MySQL only. A MariaDB instance follows its own release series, see
[MariaDB](#mariadb).

## Upgrading to MySQL 9

MySQL 9 removed `mysql_native_password`, so an account that still uses it can no longer log in once
MySQL 9 runs. That includes the root account the role connects with, which MySQL 8.0 creates with
`mysql_native_password`. A password hash cannot be converted to another plugin, but the role holds
the passwords of the accounts it manages. Before it upgrades an instance to MySQL 9, the role
converts these accounts to `caching_sha2_password` while the installed version still runs:

- root on `localhost`, `127.0.0.1` and `::1`, from `mysqld_user_config_path`
- every user in `mysql_users` on each of its `hosts`, from `/root/.mysql/.my.<user>.cnf`
- the replication user on the master, from `/root/.mysql/.replication.cnf`
- every account without a password, such as the `nagios` account of `ansible-role-monitoring`, which
  keeps no password

The passwords stay the same. Locked accounts, such as the `mysql.*` system accounts, never log in and
are left alone. The role refuses the upgrade and changes nothing when:

- the running version is older than MySQL 8.4. Upgrade to MySQL 8.4 first.
- MySQL does not run, because the accounts are converted on the running server. Start it first.
- `mysqld_manage_passwords` is `false`, because converting an account writes its password.
- an account uses `mysql_native_password` that the role does not manage, such as one created by
  hand. The role does not hold its password. Convert it by hand or drop it.

A user in `mysql_users` that is marked `removed` counts as an account the role does not manage,
because it is only dropped in the configuration phase, after the upgrade. Run the role once on
MySQL 8.4 to drop it before upgrading.

A replica gets the users and the replication user from the master, so the master converts them and
the change reaches the replica through replication. The replica converts only root, which has its
own password on each host, and the accounts without a password. It needs
`mysqld_manage_passwords` for that, not `mysqld_manage_passwords_slave`. As long as it still has
other accounts on `mysql_native_password`, the replica refuses the upgrade.

MySQL replicates from an older source to a newer replica, not the other way round, so the replicas
are upgraded before the master.

MySQL 9.5 and later also turn GTIDs on by default: `gtid_mode` and `enforce_gtid_consistency`
default to `ON`, where MySQL 8.4 has both `OFF`. The role sets neither. A replica with `gtid_mode`
`ON` cannot replicate from a source with `OFF`, so a replica upgraded with the defaults stops with
`The replication receiver thread cannot start because the source has GTID_MODE = OFF and this server
has GTID_MODE = ON`. Upgrading the master afterwards does not fix it: the transactions it wrote in
between have no GTID, and the replica refuses them. Keep both `OFF` until every server runs MySQL 9.
On a master, `enforce_gtid_consistency` `ON` also rejects statements that applications may use, such
as `CREATE TEMPORARY TABLE` inside a transaction, or a transaction that writes to both InnoDB and
MyISAM tables.

Upgrade a replication setup in this order:

1. Set `gtid_mode` and `enforce_gtid_consistency` to `"OFF"` in `mysqld_options_extra` on the
   master and the replicas, and run the role. Quote the value: YAML reads a bare `OFF` as `false`,
   which MySQL does not accept. These are the MySQL 8.4 defaults, so nothing changes until the
   upgrade, and MySQL 9 starts with them.
2. Convert the accounts on the master while it still runs MySQL 8.4, by setting
   `mysqld_default_authentication_plugin` to `caching_sha2_password` there (see below). The change
   reaches the replicas through replication. The replication user is converted as well, so check
   the replication connection first (see [Client connections](#client-connections)).
3. Upgrade the replicas to MySQL 9. Each converts its own root and the accounts without a password.
4. Upgrade the master to MySQL 9.

```yaml
mysqld_options_extra:
  gtid_mode: "OFF"
  enforce_gtid_consistency: "OFF"
```

To switch to GTIDs once every server runs MySQL 9, see
[Switching to GTID replication](#switching-to-gtid-replication). Replication that already stopped
on a GTID mismatch starts again once both are `OFF` on the master and the replicas and both are
restarted.

To convert the accounts before the upgrade instead, set `mysqld_default_authentication_plugin` to
`caching_sha2_password` on MySQL 8.4. The role then converts them and creates new accounts with
`caching_sha2_password`, under the same conditions. Clients that do not support
`caching_sha2_password` then fail while MySQL 8.4 still runs, instead of after the upgrade.

### Client connections

`caching_sha2_password` has two ways to log an account in:

- **Fast authentication.** After an account has logged in once, the server caches its hash, and
  later logins work over any connection, including plain TCP without TLS.
- **Full authentication.** The first login after MySQL starts, after the password changed, or after
  `FLUSH PRIVILEGES` sends the password itself. The client then needs a secure connection (a unix
  socket or TLS) or the public RSA key of the server to encrypt the password. The server does not
  send that key unless the client asks for it, so a client that neither uses TLS nor asks for the
  key fails with `Authentication requires secure connection`.

A client that cannot do full authentication works as long as the cache holds its account, and fails
after the next restart. The upgrade restarts MySQL, so such clients fail right after it.

Every client needs a driver that supports `caching_sha2_password`. Clients on the same host that
connect through the unix socket, such as PHP with `localhost` as the host, need nothing more.
Clients that connect over TCP also need TLS or the public key of the server. Per client:

- **PHP:** PHP 7.4.4 or later, from which the mysqlnd driver of mysqli and PDO_MySQL fully supports
  `caching_sha2_password`. Without TLS it asks the server for its public key by itself. That needs
  a mysqlnd built with SSL support; without it, mysqlnd does not know `caching_sha2_password`.
  `ansible-role-php` builds PHP with OpenSSL by default (`php_openssl`), so its builds have that
  support. To check a server, run `php -i | grep -i 'loaded plugins'`: the list must contain
  `auth_plugin_caching_sha2_password`. For PHP older than 7.3, `php_mysql_libraries` builds mysqli
  and PDO_MySQL against the MySQL client library in `/usr/local/mysql` instead of mysqlnd, so
  support then depends on the MySQL version installed on that host.
- **Java:** Connector/J 8.0.9 or later, with TLS, or with `allowPublicKeyRetrieval=true` (off by
  default) or `serverRSAPublicKeyFile`.
- **Python:** PyMySQL 0.9 or later, with the `cryptography` package for connections without TLS.
  mysqlclient needs a client library that has the plugin: the one from MySQL 8.0 or later, or
  MariaDB Connector/C 3.1 or later.
- **Node.js:** `mysql2`. The release notes of the older `mysql` package do not mention
  `caching_sha2_password`, and its last release, 2.18.1, is from 2020.
- **Replication:** a replica that connects to its master without TLS needs
  `GET_SOURCE_PUBLIC_KEY = 1` in its `CHANGE REPLICATION SOURCE TO` statement, which the role does
  not manage.

MySQL creates its own TLS certificates, so TLS is available, but most clients only use it when they
are configured to. Before upgrading to MySQL 9, test each kind of application against the cold
cache: convert the accounts early on MySQL 8.4 (see above), restart MySQL, and connect over TCP the
way the application does.

### Switching to GTID replication

Once the master and every replica run MySQL 9, replication can switch to GTIDs without a restart,
with the
[online procedure](https://dev.mysql.com/doc/refman/9.7/en/replication-mode-change-online-enable-gtids.html)
of MySQL. Finish each step on every server, the master and the replicas, before starting the next:

1. `SET @@GLOBAL.enforce_gtid_consistency = WARN;` and let the normal workload run for a while.
   A warning in the error log means an application uses a statement that GTIDs do not allow, such
   as `CREATE TEMPORARY TABLE` inside a transaction, or a transaction that writes to both InnoDB and
   MyISAM tables. Fix the application before going on.
2. `SET @@GLOBAL.enforce_gtid_consistency = ON;`
3. `SET @@GLOBAL.gtid_mode = OFF_PERMISSIVE;`
4. `SET @@GLOBAL.gtid_mode = ON_PERMISSIVE;`
5. Wait until `SHOW STATUS LIKE 'Ongoing_anonymous_transaction_count';` has shown `0` on each
   server at least once.
6. Wait until everything written so far has reached every replica.
7. If old binary logs are used for point-in-time recovery, take a new backup first. Binary logs
   with transactions without a GTID cannot be used after the next step.
8. `SET @@GLOBAL.gtid_mode = ON;`
9. Remove `gtid_mode` and `enforce_gtid_consistency` from `mysqld_options_extra` and run the role.
   MySQL 9 defaults both to `ON`, so `my.cnf` then matches what runs. Without the
   `mysql_force_restart` tag, a configuration change does not restart MySQL, so the running values
   stay as they are.

Until step 9, `my.cnf` still sets both to `OFF`. A server restarted halfway comes back with `OFF`
while the others have moved on, and replication can stop again. Do not restart MySQL during the
procedure, and run step 9 right after step 8.

The role does not manage the replication connection itself. To let a replica find its position by
GTID, which a failover needs, switch it by hand afterwards:

```sql
STOP REPLICA;
CHANGE REPLICATION SOURCE TO SOURCE_AUTO_POSITION = 1;
START REPLICA;
```

Applications that cannot do without the statements from step 1 keep working with both `OFF`. GTIDs
are not required for replication.

## How to reinitializate MySQL when changes are made to mysqld_lower_case_table_names

1. Export all databases
2. Stop MySQL service
3. Add lower_case_table_names = 1 to /etc/mysql/my.cnf
4. Remove /var/lib/mysql directory (This will delete all MySQL database data)
5. Remove /root/.my.cnf file
6. Run playbook
7. Import all databases

## Example Playbook

### Instances in group_vars or host_vars

```yaml
mysqld_role_mode: all
mysqld_options_extra:
  group_concat_max_len: 32000
mysqld_instances:
  - name: default
    version: "9.7.0"
    data_path: "/var/lib/mysql"
    innodb_buffer_pool_size: "4G"
  - name: instance01
    version: "8.4.9"
    port: 3307
    innodb_buffer_pool_size: "1G"
```

```yaml
- name: mysql
  block:
    - include_role:
        name: ansible-role-mysqld
  tags: [mysql]
```

### Single invocation per instance

```yaml
- name: mysql
  block:
    - include_role:
        name: ansible-role-mysqld
      vars:
        mysqld_role_mode: all
        mysqld_version: "9.7.0"
        mysqld_data_path: "/var/lib/mysql"
    - include_role:
        name: ansible-role-mysqld
      vars:
        mysqld_role_mode: all
        mysqld_version: "8.4.9"
        mysqld_instance: instance01
        mysqld_port: 3307
  tags: [mysql]
```

## Testing

Run Molecule from the role directory:

```shell
molecule test
```

## Docker image

This role also contains a docker image that can be used for containers. The data in the container is non-persistent, all data is removed when the container is rebuild. Do NOT use this in production!

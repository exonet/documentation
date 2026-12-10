# PHP

This role will install and manage PHP.

## Instances

The role manages every PHP version of a host in a single invocation, so the instances can be defined in `group_vars` and `host_vars`:

```yaml
php_multiple_instances: true
php_instances:
  - version_major: "8.2"
  - version_major: "8.4"
```

Every `php_*` variable below is a host level default for all instances. Drop the `php_` prefix to set it for a single instance, where it overrides the host level value, whether that comes from the inventory, the play or a role parameter. Only extra vars (`-e`) win over an instance setting:

```yaml
# group_vars/webservers.yml
php_role_mode: all
php_memory_limit: "256M"

php_multiple_instances: true
php_instances:
  - version_major: "8.2"
    extension_redis_version_major: "5.3"
  - version_major: "8.4"
    memory_limit: "512M"
    extension_xdebug: true
```

The paths, the PHP-FPM service name, the download URLs and the extension versions are derived from the version of the instance.

A templated value is rendered once per instance, with the version and the paths of that instance (`php_version`, `php_version_major`, `php_prefix`, ...) in scope. It sees the host level value of every other setting, not the instance's own override of it. The exception are `php_fpm_admin_values`, `php_fpm_values` and `php_fpm_pool_values`: they are rendered per PHP-FPM pool, so their host level value can use the user of the pool, for example `{{ item.name }}`. No other setting, and no value on an instance, can use `item`.

`php_multiple_instances` is a host level setting. It decides whether PHP is installed in `/usr/local` or in `/usr/local/php-<version>`, and has to be enabled for more than one instance. The role refuses it, and `prefix` or `src_prefix`, on an instance, as well as any key that is not a setting of the role, so a typo fails instead of being ignored.

`php_role_mode` may differ per instance. The host level tasks run when any instance needs them.

A host level `php_version` pins the instance of the same major version only; the other instances follow `php_version_major_map`. A `version_major` that is not in that map needs an explicit `version`.

A few variables have no default in `defaults/main.yml` and are therefore read host wide only: `php_curl_path`, `php_ssl_path`, `php_default_version`, `php_global_max_children`, `php_extension_newrelic_guzzle_enabled` and the New Relic and Blackfire credentials.

`php_instance_prefix`, `php_instance_major_version` and `php_major_version` are deprecated. They still resolve, for override templates and inventory that use them; use `php_prefix` and `php_version_major` instead. `php_instance_prefix` and, with `php_multiple_instances`, `php_instance_major_version` are also still set as facts when the role manages one instance, for playbook tasks that run after the role.

`php_cachetool`, `php_cachetool_version`, `php_configure_env`, `php_fpm_pm_start_servers`, `php_extension_<name>_version`, `php_extension_<name>_version_major`, `php_mpdecimal_version`, `php_msodbcsql_version` and `php_oracle_instantclient_version` are derived per instance and no longer role defaults. They can still be set, but a templated value can no longer reference them.

The `restart php-fpm` and `restart webserver` handlers restart the services of every instance that notified them, unless `service` is disabled for that instance. Notified from outside the role, for example by an override task, they restart the PHP-FPM service of the last instance and the host level `php_webserver`, as before. An extra var outranks the instance settings and applies to every instance. An extra var `php_version`, `php_version_major` or `php_role_mode` fails instead when an instance sets its own `version`, `version_major` or `role_mode`.

An instance that is dropped from `php_instances` is no longer managed. Set `removed: true` on it to have the role remove the version from the server.

`php_prefix`, `php_src_prefix`, `php_version`, `php_version_major` and `php_major_version` are no longer facts. After the role they resolve against the default version, or not at all, instead of holding the values of the last invocation. Only `php_instance_prefix` and `php_instance_major_version` are still facts, when the role manages one instance, as described above. Tasks after the role that need the path of an instance should derive it from the version, for example `/usr/local/php-8.4`, or read `ansible_local.php_instances`.

### Single invocation per version

Invoking the role once per PHP version keeps working and is used when `php_instances` is empty. Once `php_instances` is set, for example in `group_vars`, every invocation manages all of its instances. A `php_version_major` passed to the role is ignored, a `php_version` still pins the instance of the same major version, like a host level one. Convert the playbooks of those hosts to a single invocation at the same time as the inventory.

### Converting an existing playbook

`contrib/convert-to-php-instances.py` rewrites a playbook that invokes the role once per version into a single invocation. A setting that every invocation shares stays host level, a setting that differs moves to the instance entry:

```shell
contrib/convert-to-php-instances.py playbook.yml             # write the result to stdout
contrib/convert-to-php-instances.py playbook.yml --write     # rewrite the playbook
contrib/convert-to-php-instances.py playbook.yml --no-hoist  # keep every setting on its instance
```

With `--no-hoist` nothing moves to the host level, so every instance entry repeats the settings of the invocation it replaces. A shared PHP-FPM pool dict that uses `item` is the exception, since only host wide it can. That is more verbose, but each entry is self-contained and reads one to one against the original. Variables the role does not read per instance stay host level either way: `php_multiple_instances`, `php_prefix`, `php_src_prefix`, hooks such as `php_task_php`, the ones without a role default listed above and variables of the playbook itself. The script reads the list of instance settings from the role in `roles/` next to the playbook, and falls back to the role it ships in.

It reports what it moved where. Only invocations that are next to each other are merged. Invocations gated by a different `when`, `tags` or other keyword, or an `include_role` with different arguments, are left as they are, because merging them would change how they run. It converts all or nothing: it refuses, exits non-zero and writes nothing when an invocation does not set its version, when a version appears twice, when a host level setting differs per invocation, when a templated value references a setting that an instance overrides, or when a value uses `item` where the role cannot render it. It does not enable `php_multiple_instances` on its own, because that moves PHP to another path. It needs `ruamel.yaml`. Review the task names and the comments afterwards; both stay with the first invocation.

## Role Variables

Default values are only listed when they are not defined in `defaults/` or `vars/`.

The `users` variable should be present when using this role for configuration as it provides the information the role needs. Check the example playbook below for possible options in this variable.

Variables whose default derives from the PHP version or from another setting of the same instance are defined in `vars/` rather than `defaults/`, so they can be resolved per instance. That does not make them internal: they are set host wide under their `php_` name and per instance without the prefix, exactly like every other variable here.

| Name                                                       | Type | Default | Description |
| ---------------------------------------------------------- | ---- | ------- | ----------- |
| `php_cachetool`                                            | bool |         | Whether to install CacheTool for PHP. |
| `php_cachetool_version`                                    | str  |         | The CacheTool version to install. Derived from the PHP version. |
| `php_configure_env`                                        | str  |         | Environment variables for `./configure`. Derived from the PHP version. |
| `php_experimental_patches`                                 | bool |         | Whether to also apply the experimental patches in `files/patches/experimental/` to the PHP source. |
| `php_extension_*`                                          | bool |         | Whether to install this PHP extension (see matrix below for a list). |
| `php_extension_*_version`                                  | str  |         | The version of the extension to install. Derived from its major version. |
| `php_extension_*_version_major`                            | str  |         | The major version of the extension to install (see matrix below for compatibility). Derived from the PHP version. |
| `php_extension_aikido_block`                               | bool |         | Whether Aikido Zen blocks attacks instead of only reporting them. Overridable per user with `php_aikido_block`. |
| `php_extension_aikido_env`                                 | dict |         | Extra `AIKIDO_*` environment variables for every pool that runs Aikido Zen. Merged with `php_aikido_env` of a user. |
| `php_extension_aikido_log_level`                           | str  |         | The Aikido Zen log level: `DEBUG`, `INFO`, `WARN` or `ERROR`. |
| `php_extension_aikido_trust_proxy`                         | bool |         | Whether Aikido Zen takes the client IP from `X-Forwarded-For` instead of `REMOTE_ADDR`. Keep it disabled behind nginx with realip, which already sets `REMOTE_ADDR` to the real client; the header itself can be set by the client. |
| `php_extension_newrelic_enabled`                           | bool |         | Whether to enable the New Relic extension after installation. |
| `php_extension_newrelic_error_collector_ignore_exceptions` | str  |         | Exceptions to ignore in the New Relic error collector. |
| `php_fpm_admin_values`                                     | dict |         | The dict of custom added PHP-FPM admin values. |
| `php_fpm_global_values`                                    | dict |         | The dict of custom added PHP-FPM global values, set in the `[global]` section of every PHP-FPM master. Used only when `php_multiple_instances` is enabled. |
| `php_fpm_pm`                                               | str  |         | How the process manager will control the number of child processes. |
| `php_fpm_pm_max_children`                                  | int  |         | The default amount of maximum spawned PHP-FPM children. |
| `php_fpm_pm_max_requests`                                  | int  |         | The maximum requests each PHP-FPM child process should execute before respawning. |
| `php_fpm_pm_max_spare_servers`                             | int  |         | The desired maximum number of idle server processes. Used only when pm is set to dynamic. |
| `php_fpm_pm_min_spare_servers`                             | int  |         | The desired minimum number of idle server processes. Used only when pm is set to dynamic. |
| `php_fpm_pm_start_servers`                                 | int  |         | The number of child processes created on startup. Used only when pm is set to dynamic. |
| `php_fpm_pool_values`                                      | dict |         | The dict of custom added PHP-FPM pool values. |
| `php_fpm_request_terminate_timeout`                        | str  |         | The timeout for serving a single request after which the worker process will be killed. |
| `php_fpm_values`                                           | dict |         | The dict of custom added PHP-FPM values. |
| `php_instances`                                            | list |         | The PHP instances of the host. Each entry takes a `version_major` and any variable of this table without the `php_` prefix. |
| `php_logrotate_frequency`                                  | str  |         | The frequency of PHP-FPM log rotation. |
| `php_logrotate_rotate`                                     | str  |         | The number of rotated log files to keep. |
| `php_multiple_instances`                                   | bool |         | Whether to enable multiple instances support. |
| `php_pecl_extensions`                                      | list |         | The list of custom PECL extensions to install. See example for structure details. |
| `php_pecl_extensions_enable`                               | list |         | The list of extensions to enable in the `extensions.ini` config file. |
| `php_removed`                                              | bool |         | Whether to remove this PHP version. |
| `php_resource_limit`                                       | bool |         | Whether to enable cgroup resource limits. |
| `php_resource_limit_memory`                                | bool |         | The cgroup memory resource limit. |
| `php_role_mode`                                            | str  |         | Whether to run install tasks, config tasks or all tasks. |
| `php_service`                                              | bool |         | Whether to install and use a systemd service. |
| `php_settings_extra`                                       | dict |         | Extra PHP configuration settings for rarely used directives. |
| `php_type`                                                 | str  |         | Which type of PHP to install (fpm, apxs2 or cli). |
| `php_version`                                              | str  |         | The version of PHP to install. Derived from the major version. |
| `php_version_major`                                        | str  |         | The major version of PHP to install. |
| `php_webserver`                                            | str  |         | Which webserver is being used with PHP (Nginx or Apache). |
| `php_zend_extensions_enable`                               | list |         | The list of Zend extensions to enable in the `extensions.ini` config file. |

Check `defaults/main.yml` for more variables to build certain options in PHP and set various settings in the `custom.ini` and `extensions.ini`.

## Extensions Compatibility Matrix

| Extension  | PHP 8.5   | PHP 8.4   | PHP 8.3   | PHP 8.2   | PHP 8.1   | PHP 8.0   | PHP 7.4   |
| ---------- | --------- | --------- | --------- | --------- | --------- | --------- | --------- |
| aikido     | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       |
| amqp       | >=2.2.0   | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       |
| apcu       | >=5.1.27  | >=5.1.24  | Yes       | Yes       | Yes       | Yes       | Yes       |
| blackfire  | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       |
| decimal    | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       |
| event      | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       |
| excimer    | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       |
| gearman    | >=2.2.0   | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       |
| grpc       | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       |
| igbinary   | No        | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       |
| imagick    | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       |
| imap       | Yes       | Yes       | No        | No        | No        | No        | No        |
| ioncube    | No        | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       |
| kreuzberg  | Yes       | Yes       | Yes       | Yes       | No        | No        | No        |
| libsodium  | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       |
| mailparse  | >=3.1.9   | >=3.1.8   | Yes       | Yes       | Yes       | Yes       | Yes       |
| memcache   | No        | Yes       | Yes       | Yes       | Yes       | >=8.0     | <8.0      |
| memcached  | >=3.4.0   | Yes       | Yes       | Yes       | Yes       | >=3.1.4   | Yes       |
| mongodb    | >=2.1.2   | Yes       | Yes       | >=1.15.0  | Yes       | Yes       | Yes       |
| msgpack    | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       |
| newrelic   | >=12.4    | >=11.5    | >=10.15   | >=10.7    | Yes       | Yes       | Yes       |
| oauth      | Yes       | Yes       | Yes       | Yes       | Yes       | >=2.0.7   | Yes       |
| oci8       | Yes       | Yes       | Yes       | >=3.3.0   | >=3.2.0   | >=3.0.0   | >=2.2.0   |
| pdflib     | >=11.0.0  | >=10.0.3  | Yes       | Yes       | Yes       | >=9.3.0p5 | Yes       |
| pdo_sqlsrv | >=5.13.0  | >=5.12.0  | Yes       | >=5.11.0  | Yes       | Yes       | <5.11     |
| phalcon    | >=5.11.0  | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       |
| protobuf   | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       | >=3.21.12 |
| raphf      | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       |
| redis      | >=6.3.0   | Yes       | Yes       | Yes       | Yes       | >=5.3.0   | >=5.0.2   |
| sqlsrv     | >=5.13.0  | >=5.12.0  | Yes       | >=5.11.0  | >=5.10.0  | >=5.9.0   | Yes       |
| ssh2       | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       |
| swoole     | >=6.2.0   | >=6.0.0   | Yes       | Yes       | Yes       | Yes       | Yes       |
| uuid       | Yes       | Yes       | Yes       | Yes       | Yes       | >=1.2.0   | Yes       |
| xberg      | Yes       | Yes       | Yes       | No        | No        | No        | No        |
| xdebug     | Yes       | >=3.4.0   | >=3.3.0   | >=3.2.0   | >=3.1.0   | >=3.0.0   | Yes       |
| xlswriter  | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       |
| yaml       | Yes       | Yes       | Yes       | >=2.2.3   | >=2.2.2   | >=2.2.0   | Yes       |
| zmq        | No        | Yes       | Yes       | Yes       | Yes       | Yes       | Yes       |

## Aikido Zen

[Aikido Zen](https://github.com/AikidoSec/firewall-php) is an in-app firewall: it detects, and with blocking enabled stops, SQL injection, command injection, path traversal and SSRF from inside PHP, and reports them to the Aikido cloud. It is supported for `php_type: fpm` only and never loaded by the CLI.

It is enabled at two levels. `php_extension_aikido` on an instance installs Zen for that PHP version, `php_aikido` on a user runs it in that user's pool on the instance of its `php_version`:

```yaml
php_instances:
  - version_major: "8.3"
    extension_aikido: true

users:
  - name: user1
    php_version: "8.3"
    php_aikido: true                   # token in /root/.aikido/user1.token
    php_aikido_block: false            # detect only, the default
    php_aikido_env:                    # extra AIKIDO_* variables for this pool
      AIKIDO_DISK_LOGS: true           # also write the Zen logs to disk, see below
  - name: user2
    php_fpm_master:                    # custom masters take the settings per entry, or from the user
      - name: app
        php_aikido: true               # token in /root/.aikido/user2-app.token
      - name: worker
```

Every pool that runs Zen needs its own token, Zen does nothing without one. The token is not set in the playbook: put it on the server in `/root/.aikido/<pool>.token`, owned by root with mode `0600`, where `<pool>` is the name of the user, or `<user>-<name>` for a custom master. The role fails when a pool that runs Zen has no token file, reads the tokens from there and puts them in the pool configuration. Pool files of pools that run Zen are `0600`, other pools keep `0644`. Removing an instance also removes the Zen versions that no other instance uses.

Zen only protects requests when the PHP-FPM master loads it, so it is loaded per master rather than per pool. A master loads Zen, through a systemd drop-in `70-Aikido.conf` that adds `<prefix>/lib/php-fpm.conf.d` to `PHP_INI_SCAN_DIR`, when it serves at least one pool with `php_aikido`. The other pools of that master opt out with `AIKIDO_DISABLE`. With `php_fpm_master` a user gets its own master, which keeps Zen out of every other pool; in the shared default master Zen is loaded for all of its pools, opted out or not.

The package is unpacked into `/opt/aikido-<version>` without running its maintainer scripts, which assume a distribution PHP and load Zen for every SAPI. The role links the extension into each instance itself, reloads the masters of an instance when its Zen version changes and restarts a master when it starts or stops loading Zen. That restart briefly interrupts every site on the master, so enable Zen for the first pool of a master, or disable it for the last one, at a quiet moment. A version that no instance links anymore is removed. Zen starts a shared `aikido-agent` process, which needs outbound HTTPS to Aikido.

The `aikido-agent` is started by the PHP-FPM master and therefore runs as root. One agent serves every pool and token on the server, through a socket in `/run/aikido-<version>` that every local user can connect to. Other users can pass through that directory, but cannot list it or create files in it, so they cannot take over the lock or socket of the agent. This is the design of Aikido Zen, so enable it on servers of a single customer only, not on shared hosting. Like the Aikido package, the role does not run the agent as a service: Zen starts it itself and keeps one running. When a Zen version is removed, the role stops its agent.

The log directory `/var/log/aikido-<version>` is only writable by root. With `AIKIDO_DISK_LOGS` the workers write their logs there as the pool user, so make the directory writable for that user while debugging.

## Xberg extension on Debian 11

The Xberg extension is only installed on Debian 12 and higher. On Debian 11, `php_extension_xberg` is ignored because the prebuilt extension requires a newer `libheif` than the 1.11 release that Debian 11 provides.

## Compiling PHP with SNMP on Debian 11

Compiling PHP with `php_snmp` also installs necessary Debian packages. This works up to Debian 10 because for Debian 11 the required package `libsnmp-dev` has a dependency on the `mariadb-common` package which we block by default. So if you want to compile PHP with SNMP you will need to compile/install the dependencies by hand.

## Ioncube loader

This extension will not be automatically loaded because it must be loaded at a very specific place in the `php.ini` file (first extension to load). Please modify the `php.ini` to activate the Ioncube loader.

## Security patches for end-of-life PHP versions

PHP versions that no longer receive upstream releases get security fixes through patches in
`files/patches/security/`. A patch is applied to the source when its filename contains the PHP major
version being built, and a newly applied patch triggers a recompile and restart of PHP-FPM. See
`files/patches/security/README.md` for the naming convention and rules.

Patches that are not ready for every host, for example a backport that still needs validation, go in
`files/patches/experimental/` and are only applied when `php_experimental_patches` is `true`. They
follow the same naming convention and are applied after the security patches. An applied experimental
patch is reverted (with a recompile) when it is removed, changed or disabled, so an official patch
for the same issue applies cleanly afterwards. See `files/patches/experimental/README.md`.

## Memcache for PHP 8+

Support for memcache 8.0 has been dropped because it had issues and is not actively maintained. Use the memcached extension instead.

## OPcache

There are three possible settings for OPcache. From fastest to safest.

### No timestamp validation (fastest)

This option never validates timestamps so the cache will never expire until it's manually reset. Always use this option when the client has a deployment process that resets the OPcache after each deployment.

```ini
opcache.validate_timestamps = 0
```

### Periodic timestamp validation (fast)

This option validates the timestamp every X seconds. Use this option if the client does not use a deployment process to reset the OPcache after a deployment. This is also the default option.

```ini
opcache.revalidate_freq = 60
```

### Validate on every request (slow but secure)

These options always validate timestamps and permissions to make sure the correct user is accessing the OPcache. Use these options on servers which have untrusted users (like shared hosting).

```ini
opcache.enable_file_override = 1
opcache.validate_permission = 1
opcache.revalidate_freq = 0
opcache.revalidate_path = 1
```

### File based cache

OPcache can store its compiled opcodes on disk in addition to (or instead of) shared memory. This is useful when the shared memory cache is repeatedly lost, for example when PHP-FPM is restarted often or when `pm.max_requests` recycles workers frequently.

The file cache is disabled by default. Set `php_opcache_file_cache` to a directory to enable it. The role then creates that directory and adds the file cache directives to the `extensions.ini`:

```yaml
php_opcache_file_cache: /var/cache/php-opcache
php_opcache_file_cache_only: 1
php_opcache_file_cache_consistency_checks: 0
```

Which results in:

```ini
opcache.file_cache = /var/cache/php-opcache
opcache.file_cache_consistency_checks = 0
opcache.file_cache_only = 1
```

Note that `php_opcache_file_cache_only` disables the shared memory cache, so opcodes are read from disk on every request. Only use it when shared memory is not available or not effective. Disabling `php_opcache_file_cache_consistency_checks` skips the checksum validation of the cached files, which is faster but assumes the cache directory is not tampered with.

The cache directory is created world writable (mode `1777`, like `/tmp`) because every PHP-FPM pool runs as its own user. Do not enable the file cache with a shared directory on servers with untrusted users; configure a per pool directory through `php_admin_values` instead.

## Example Playbook

### Instances in group_vars or host_vars

```yaml
php_role_mode: all
php_multiple_instances: true
php_type: fpm
php_webserver: nginx
php_extension_redis: true
php_instances:
  - version_major: "7.4"
    extension_redis_version_major: "5.3"
  - version_major: "8.0"
    extension_redis_version_major: "5.3"
    pecl_extensions:
      - name: mailparse
        version: "3.1.3"
      - name: mcrypt
        version: "1.0.5"
      - name: swoole
        version: "5.0.0"
  - version_major: "8.4"
    settings_extra:
      "redis.session.locking_enabled": 1
```

```yaml
---
- hosts: example

  vars:
    users:
      - name: user1
        uid: 1500
        php_version: "7.4"
        php_max_children: "16"
        domains:
          - name: site.nl
            docroot: /home/user1/domains/site.nl/public_html
            php_version: "7.3"
            php_values:
              - name: max_execution_time
                value: 600
            php_flags:
              - name: session.auto_start
                value: off # yamllint disable-line rule:truthy
        roles:
          - web01.domain.tld # if the server is replaced, the config files has te be removed manually from the server.

  tasks:
    - name: PHP
      block:
        - ansible.builtin.include_role:
            name: ansible-role-php
      tags: [php]
```

### Single invocation per version

```yaml
  tasks:
    - name: PHP
      block:
        - ansible.builtin.include_role:
            name: ansible-role-php
          vars:
            php_role_mode: all
            php_version_major: "7.4"
            php_multiple_instances: true
            php_extension_redis: true
            php_extension_redis_version_major: "5.3"
        - ansible.builtin.include_role:
            name: ansible-role-php
          vars:
            php_role_mode: all
            php_version_major: "8.4"
            php_multiple_instances: true
            php_extension_redis: true
      tags: [php]
```

## Testing

Run Molecule from the role directory:

```shell
molecule test
```

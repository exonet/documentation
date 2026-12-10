# Deployment

This role will perform deployments.

## Role Variables

Default values are only listed when they are not defined in `defaults/` or `vars/`.

| Name                                              | Type | Default | Description |
| ------------------------------------------------- | ---- | ------- | ----------- |
| `deployment_docker_compose_container_check`       | bool |         | Whether to check if the container is healthy and running. |
| `deployment_docker_compose_facts`                 | bool |         | Whether to generate the Docker Compose Ansible facts. |
| `deployment_docker_compose_files`                 | list |         | Docker Compose file names loaded and merged in the order given. |
| `deployment_docker_compose_force_recreate`        | bool |         | Whether to force the recreation of the Docker Compose services. |
| `deployment_docker_compose_generate`              | bool |         | Whether to generate Docker Compose configuration files (`users` needs to be defined). |
| `deployment_docker_compose_log_output`            | bool |         | Whether to show log output of the deployment. |
| `deployment_docker_compose_oneoff_wait_timeout`   | int  |         | Seconds to wait for each one-off container with `deployment_oneoff_wait` to complete before the deployment fails; the container is left running. The waits run one after another, so keep this timeout times the number of waiting one-off containers below `deployment_lock_stale_minutes`, or another deployment on the host can take the deployment lock over. |
| `deployment_docker_compose_profiles`              | list |         | Docker Compose profile names to execute. |
| `deployment_docker_compose_pull`                  | str  |         | Method to use for pulling the Docker image. |
| `deployment_docker_compose_registry_config_path`  | str  |         | Path to a Docker config directory (`DOCKER_CONFIG`) holding the `config.json` to authenticate the pull; use when this host must pull from the same registry with more than one account. When unset, Docker uses its own default config directory. |
| `deployment_docker_compose_registry_owner`        | str  |         | Registry owner to fetch images from. |
| `deployment_docker_compose_registry_owner_enabled` | bool |        | Whether to set the registry owner in the image URL. |
| `deployment_docker_compose_registry_url`          | str  |         | Registry URL to fetch images from. |
| `deployment_docker_compose_remove_orphans`        | bool |         | Whether to remove orphans (always disabled for projects with rolling deployment services or running rolling containers). |
| `deployment_docker_compose_rolling_check_timeout` | int  |         | Seconds to wait for the host port of a new rolling container to accept connections after the switch. |
| `deployment_docker_compose_rolling_drain_time`    | int  |         | Seconds to wait after the switch before the previous rolling containers are stopped, so their open connections can finish. |
| `deployment_docker_compose_rolling_stop_timeout`  | int  |         | Seconds to wait for a previous rolling container to stop before it is killed. |
| `deployment_lock_delay`                           | int  |         | Seconds to wait between attempts to acquire the deployment lock. |
| `deployment_lock_path`                            | str  |         | Directory used as the host-wide deployment lock. |
| `deployment_lock_retries`                         | int  |         | Number of attempts to acquire the deployment lock before the deployment fails. |
| `deployment_lock_stale_minutes`                   | int  |         | Minutes without a refresh after which an existing deployment lock is considered stale and taken over. |
| `deployment_method`                               | str  |         | Deployment method to use. |
| `deployment_verbose`                              | bool |         | Whether to show verbose output (can contain secrets). |

### Rolling deployments

This role supports rolling deployments when using Docker Compose. This is not natively supported by Docker Compose so this is our own implementation. Every deployment starts the services with `deployment_rolling` as new containers next to the running ones, with the time of the deployment as suffix in the container name. A container healthcheck should be defined as this is used to determine if the new container is ready to replace the previous one.

Once the new containers are healthy, the role points the `deployment_host_port` of each service at the port Docker published for the new container, using a redirect rule in the firewall. That is the port published for the first TCP port in the `ports` of the service, also when the service publishes more ports. When that container port is not a number, for example a variable such as `${PORT:-80}`, the lowest published TCP port is used instead. The new rule is added and the previous one removed in a single `iptables-restore` call, so the host port always has a redirect. The rules carry the comment `exonet-rolling-deployment`. Only these rules, and the rules that the previous version of the script created for the host ports of the running rolling containers, are changed. Other redirects, for example for another source address or protocol, are left alone and do not count as the redirect of a container. The script takes a lock, so a CSF restart and a deployment never change the rules at the same time. The role then checks that the host port accepts connections, waits `deployment_docker_compose_rolling_drain_time` seconds for the open connections to the previous containers to finish, and stops those containers with a timeout of `deployment_docker_compose_rolling_stop_timeout` seconds before it removes them. Only the previous containers of the services that were deployed are replaced, so a deployment of a subset of the Docker Compose profiles leaves the other rolling services running.

A rolling service that was removed from the configuration, renamed or switched to `deployment_rolling: false` gets no new container, so its previous container is replaced as well: its redirect is removed after the health check, and the container is stopped and removed like the other previous containers. A previous container with a `deployment_shutdown_command` only gets that command and has to exit by itself. As long as it keeps running, a deployment of another project on the host cannot tell that it was replaced, and points the host port back at it, also when the service now publishes that port itself. Make sure such a container exits after its shutdown command. When the service now publishes its host port itself, that port keeps going to the previous container until the new containers are healthy. Once a host has the redirect script, every deployment on it runs the script, also when no rolling container keeps running on the host, so the redirects of removed containers do not stay behind.

When the new containers do not become healthy, or the switch or the check fails, the redirects are pointed back at the previous containers, which are still running, then the new rolling containers are removed and the deployment fails. A service without a previous container, as in its first deployment, has its redirect removed instead. The health check only looks at the rolling containers of the current deployment, not at previous ones that are still part of the project.

Docker Compose would remove the previous containers as orphans before the new ones are healthy, so orphans are never removed for projects with rolling services or with running rolling containers, regardless of `deployment_docker_compose_remove_orphans`. That includes the deployment that switches off the last rolling service of a project. The role removes the previous containers itself after the switch, and the next deployment removes the other orphans.

Rolling services with a `deployment_host_port` need a firewall that is installed and managed by Ansible. The deployment fails before it changes anything when that is not the case.

In the firewall role you must set `firewall_csf_faststart` to `false`. CSF uses faststart by default, which means that on a restart of the server the existing firewall rules will be saved and used again on boot. When using rolling deployments the port of the container is dynamic and can change on a restart of the server. In that case we don't want the previous firewall rules (as those contain the old ports), but new rules need to be generated as defined in the csfpost.sh script. For this reason faststart should be disabled.

### Firewall rules for Docker networks

Docker does not manage iptables on hosts where CSF is installed, so the role runs `/etc/csf/inject_docker_network.sh` (provided by the Docker role) for every bridge network after each Docker Compose run. The script is idempotent and only adds rules for networks that are missing them, so a network that was created outside of a deployment, or during a deployment that failed, is repaired by the next deployment instead of requiring a CSF restart. A host only gets this version of the script when its playbook runs the Docker role. Until then the role falls back to the networks that the deployment created, as before, and says so in its output.

Unused networks older than 72 hours are pruned at the end of a deployment, like containers and images. While Docker Compose recreates the containers of a project, its network briefly has no endpoints, so a prune running for another project at that moment would remove it. The prune therefore runs inside the deployment lock described below. Docker Compose projects that are not deployed with this role do not take that lock, so the network of such a project can still be removed while it is recreated, when that network is older than 72 hours. Without the prune, the networks of projects that are gone would stay on the host, and the default address pools of the Docker role only have room for 32 bridge networks per host, including `docker0`.

### Concurrent deployments

Deployments of different projects on the same host run inside a host-wide lock, so that a deployment never prunes Docker objects, rewrites the port redirect firewall rules or snapshots the running containers while another deployment on that host is halfway through recreating its containers. The Docker Compose configuration is generated while holding the lock as well, so two deployments of the same project cannot overwrite each other's configuration. The lock is the directory in `deployment_lock_path`. A deployment waits `deployment_lock_retries` times `deployment_lock_delay` seconds for the lock and fails when it is still held after that. A running deployment refreshes the lock after the Docker Compose run, after the health check and before the prune. A lock that was not refreshed for `deployment_lock_stale_minutes` minutes is treated as left behind by an aborted run and is taken over. The defaults wait 30 minutes, longer than the 20 minutes after which a lock is stale, so a deployment that waits for an aborted run takes the lock over instead of failing. Each deployment marks the lock with a token of its own. It only releases a lock that still carries its token, and when another deployment has taken its lock over, it stops at the next refresh, before it changes the port redirects or prunes Docker objects. A rollback changes the port redirects too, so when the lock was taken over during the health check, the rollback first waits until it can take the lock again, and it then only removes the new rolling containers of its own deployment, which it recognises by the suffix in their name. The lock tasks also run in check mode, so a dry run takes and releases the lock instead of waiting for it until the retries run out. The same goes for the wait for the CSF lock, which only reads whether CSF is running. The lock lives in `/run`, which is cleared on boot and which only root can write to. In a directory that every account can write to, such as `/var/lock`, any account on the host could create the lock and keep it fresh, and so block every deployment.

### Multiple registry credentials on one host

When a host must pull from the same registry with more than one account, keep each account in its own Docker config directory and point the affected deployment at it with `deployment_docker_compose_registry_config_path`:

```shell
docker --config /root/.docker-exonet login registry.exonet.nl
```

```yaml
- ansible.builtin.include_role:
    name: ansible-role-deployment
  vars:
    deployment_docker_compose_registry_config_path: /root/.docker-exonet
```

The path is passed to Docker Compose as `DOCKER_CONFIG`, so the directory must exist on the host and hold a `config.json` with a valid login for the registry.

Leave the variable unset for deployments that only require one login. In that case `DOCKER_CONFIG` is not passed at all, so Docker uses its default config directory (`~/.docker` of the user running the deployment).

### Port redirects after a container restart

Docker publishes a rolling container on a random host port and assigns a new random port every time the container starts, for example after a crash or a restart by its restart policy. On hosts with a managed firewall and rolling deployments, the `deployment-port-redirects` service follows the Docker events and runs `/etc/csf/inject_port_redirects.sh dynamic` when a rolling container starts, so the `deployment_host_port` redirect follows the new port within a few seconds. It also runs once when the service starts and once per minute, and only logs when it changed a rule or failed:

```shell
journalctl -u deployment-port-redirects
```

### Per-user variables

When using the `deployment_docker_compose_generate` option you will need to pass the `users` variable to this role and define a `container_services` (only `name` is required, other variables will be dynamically set based on the deployment). In addition you can set the following vars per user. Check the tables and example below for all possible options.

| Name                   | Type | Default | Description |
| ---------------------- | ---- | ------- | ----------- |
| `container_monitoring` | bool | `true`  | Whether the containers of this user should be monitored. |
| `container_networks`   | list |         | Additional Docker networks to create for this user. |
| `container_secrets`    | list |         | Docker secrets to make available to this user's services. |
| `container_services`   | list |         | Docker Compose services to generate for this user. |
| `container_volumes`    | list |         | Named Docker volumes to create for this user. |

#### `container_services` entries

| Name                          | Type | Default                                 | Description |
| ----------------------------- | ---- | --------------------------------------- | ----------- |
| `name`                        | str  |                                         | Name of the service (required). |
| `command`                     | str  |                                         | Command to run in the container. |
| `container_name`              | str  | `<user>_<service>`                      | Explicit container name. |
| `depends_on`                  | list |                                         | Services this service depends on. |
| `deployment_host_port`        | int  |                                         | Static host port for rolling deployments (used by firewall redirect), redirected to the first TCP port in `ports`. |
| `deployment_oneoff`           | bool | `false`                                 | Whether this is a one-off service (e.g. migration); forces `restart: no`. |
| `deployment_oneoff_wait`      | bool | `false`                                 | Whether the deployment waits for this one-off service to exit, and fails unless it exits with code 0 (requires `deployment_oneoff`). Applies even when `deployment_docker_compose_container_check` is false. The wait runs after `docker compose up`, so it only holds back services deployed in a later step, such as a later role call with another profile; services in the same Docker Compose run are already replaced. Without it, a one-off container that is still running counts as healthy. |
| `deployment_rolling`          | bool | `false`                                 | Whether to use rolling deployment for this service. |
| `deployment_shutdown_command` | str  |                                         | Command executed in the old container before it is replaced during a rolling deployment. |
| `env_files`                   | list |                                         | Environment files to load into the container. |
| `env_vars`                    | list |                                         | Environment variables to set in the container. |
| `healthcheck_command`         | str  |                                         | Healthcheck command; enables the healthcheck block. |
| `healthcheck_interval`        | str  | `30s`                                   | Interval between healthchecks. |
| `healthcheck_retries`         | int  | `3`                                     | Number of retries before marking unhealthy. |
| `healthcheck_start_period`    | str  | `0s`                                    | Start period before healthchecks count. |
| `healthcheck_timeout`         | str  | `10s`                                   | Healthcheck timeout. |
| `hosts`                       | list |                                         | Extra hosts to add to `/etc/hosts` in the container. |
| `image_name`                  | str  | `${APP_NAME}` / `app_name`              | Image name. |
| `image_tag`                   | str  | `${DOCKER_IMAGE_TAG}` / `latest`        | Image tag. |
| `init`                        | bool | `false`                                 | Whether to run an init process inside the container. |
| `links`                       | list |                                         | Legacy container links. |
| `networks`                    | list | `[<user>]`                              | Networks to attach the container to. |
| `ports`                       | list |                                         | Ports to publish. |
| `profiles`                    | list |                                         | Docker Compose profiles the service belongs to. |
| `registry_owner`              | str  | `deployment_docker_compose_registry_owner` / `${APP_OWNER}` | Registry owner (namespace) for the image. |
| `registry_owner_enabled`      | bool | `true`                                  | Whether to include the registry owner in the image URL. |
| `registry_url`                | str  | `deployment_docker_compose_registry_url` | Registry URL for the image. |
| `resource_limit_cpu`          | str  |                                         | CPU limit (e.g. `'0.50'`). |
| `resource_limit_memory`       | str  |                                         | Memory limit (e.g. `512M`). |
| `restart_policy`              | str  | `unless-stopped`                        | Docker restart policy (ignored when `deployment_oneoff` is `true`). |
| `secrets`                     | list |                                         | Secrets (defined under `container_secrets`) to expose to the service. |
| `user`                        | str  |                                         | User to run the container as. |
| `volumes`                     | list |                                         | Volume mounts for the service. |
| `working_dir`                 | str  |                                         | Working directory inside the container. |

#### `container_networks` entries

| Name     | Type | Default  | Description |
| -------- | ---- | -------- | ----------- |
| `name`   | str  |          | Network name (required). |
| `driver` | str  | `bridge` | Docker network driver. |

#### `container_secrets` entries

| Name   | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `name` | str  |         | Secret name (required). |
| `file` | str  |         | Path to the file containing the secret (required). |

#### `container_volumes` entries

| Name   | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `name` | str  |         | Volume name (required). |

## Example Playbook

```yaml
---
- hosts: example

  vars:
    users:
      - name: minimal-example
        uid: 1500
        container_services:
          - name: backend
      - name: full-example
        uid: 1501
        container_monitoring: false
        container_networks:
          - name: network1
          - name: network2
            driver: bridge
        container_secrets:
          - name: test_secret
            file: ./secrets/test_secret
        container_volumes:
          - name: test_volume
        container_services:
          - name: frontend
            container_name: full-example_frontend
            registry_url: registry.exonet.nl
            registry_owner: exonet
            registry_owner_enabled: true
            image_name: frontend
            image_tag: latest
            command: yarn start
            restart_policy: unless-stopped
            user: root
            init: true
            working_dir: /home/userapp
            healthcheck_command: echo test || exit 1
            healthcheck_interval: 30s
            healthcheck_timeout: 10s
            healthcheck_retries: 3
            healthcheck_start_period: 0s
            resource_limit_cpu: '0.50'
            resource_limit_memory: 512M
            env_files:
              - .env
            env_vars:
              - env1=test
            ports:
              - "15001:8080"
            hosts:
              - "db01:127.0.0.1"
            links:
              - "db01:database"
            secrets:
              - test_secret
            volumes:
              - "./tmp:/tmp"
              - test_volume:/home/userapp/test
            profiles:
              - webserver
            networks:
              - network1
              - network2
            depends_on:
              - migration
            deployment_rolling: true
            deployment_host_port: 15001
            deployment_shutdown_command: echo bye
          - name: migration
            image_name: backend
            command: migration.sh
            deployment_oneoff: true
        domains:
          - name: exonetcloud.nl
            upstream:
              - 127.0.0.1:15001

  tasks:
    - name: Deployment
      block:
        - ansible.builtin.include_role:
            name: ansible-role-deployment
          vars:
            deployment_method: "docker-compose"
            deployment_docker_compose_generate: true
      tags: [deployment]
```

## Testing

To test this role you will also need to add several extra variables that are normally added by the deployment pipeline. At a minimum, include the `deploy_user` to deploy to and the `docker_image_tag` of the image to deploy. Since these variables are dynamic they should not be added to the playbook, so they are not included in the example above. Use extra vars in Ansible to include these when testing locally. When not using the default Docker registry, log in to the registry on the server (for example `docker login registry.exonet.nl`) to pull images.

Run Molecule from the role directory:

```shell
molecule test -s default
molecule test -s rolling
```

The `default` scenario generates the Docker Compose configuration. The `rolling` scenario tests the rolling deployment logic without deploying containers: the selection of the containers that are replaced and the ones whose host ports are redirected, with fixed container lists, the container port label in the generated Docker Compose configuration, and the port redirect script against fake `iptables`, `iptables-restore` and `docker` commands.

The behaviour on a real host with Docker and CSF is covered by the end-to-end tests in `e2e/`. They are meant for local testing before a release; see the [end-to-end tests README](e2e/README.md).

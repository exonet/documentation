# systemd

This role will manage the systemd services for users.

## Role Variables

The `services` variable must always be present as it provides the information the role needs, check the example below for possible options.

Set `start_limit_interval_sec` to `0` to disable the start rate limit, so systemd keeps restarting a service with `restart` set and never leaves it in the failed state with `start-limit-hit`. Combine it with `restart_sec` to avoid a tight restart loop.

## Example Playbook

```yaml
---
- hosts: example

  vars:
    users:
      - name: user1
        uid: 1500
        services:
          - name: test1
            pre_command: /bin/sleep 1
            command: /usr/bin/yes
            command_reload: /bin/kill -USR2 $MAINPID
            command_stop: /bin/kill -TERM $MAINPID
            directory: /tmp
            env_vars:
              - name: APPLICATION_ENV
                value: production
            env_file: /home/user1/.env
            requires: mysqld.service
            after: nginx.service
            requires_nfs_mount: true
            memory_limit: 1G
            file_limit: 65536
            cpu_quota: 200%
            restart_sec: 5
            restart: "always"
            start_limit_interval_sec: 300
            start_limit_burst: 10
            standard_output: "append:/var/log/user1/test1.log"
            standard_error: journal
            roles:
              - server01.exonetcloud.nl
            allow_sudo_extra:
              - is-active
              - is-failed
        sockets:
          - name: test1-socket
            listenstream: /var/run/test1.sock
            service: test1.service

  tasks:
    - name: systemd
      block:
        - ansible.builtin.include_role:
            name: ansible-role-systemd
      tags: [systemd]
```

## Testing

Run Molecule from the role directory:

```shell
molecule test
```

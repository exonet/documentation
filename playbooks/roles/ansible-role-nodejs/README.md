# Node.js

This role will install Node.js, NPM and optionally PM2.

## Role variables

Default values are only listed when they are not defined in `defaults/` or `vars/`.

| Name                       | Type   | Default | Description                                                                         |
| -------------------------- | ------ | ------- | ----------------------------------------------------------------------------------- |
| `nodejs_default_version`   | `str`  |         | The default Node.js version used for symlinks when no user-specific version is set. |
| `nodejs_npm_packages`      | `list` |         | Install extra npm packages, defined in a list.                                      |
| `nodejs_npm_version_major` | `str`  |         | The version of NPM to install instead of the default one that comes with Node.js.   |
| `nodejs_nvm_version`       | `str`  |         | The version of NVM (Node Version Manager) to install for each user.                 |
| `nodejs_pm2_version_major` | `str`  |         | Install the pm2 process manager.                                                    |
| `nodejs_prefix`            | `str`  |         | The location in which the node binary will be installed.                            |
| `nodejs_removed`           | `bool` |         | Whether to remove this Node.js version.                                             |
| `nodejs_user_symlinks`     | `bool` |         | Ensures symlinks are set in the /home/user/bin/ directories.                        |
| `nodejs_vars`              | `list` |         | List of variable dicts to manage multiple Node.js versions.                         |
| `nodejs_version_major`     | `str`  |         | The version of Node.js to install.                                                  |

## Examples

The `nodejs_default_version` variable is required for `nodejs_user_symlinks` . This will create symlinks
to the default version for users that do not have a specific `nodejs_version` defined.

Example playbook with two Node.js versions using `nodejs_vars`:

```yaml
- hosts: example

  vars:
    nodejs_default_version: "18"

  tasks:
    - name: Install Node.js
      tags: [nodejs]
      block:
        - ansible.builtin.include_role:
            name: ansible-role-nodejs
          vars:
            nodejs_vars:
              - nodejs_version_major: "18"
                nodejs_prefix: /usr/local/node-18
                nodejs_user_symlinks: true
                nodejs_npm_packages:
                  - name: foo
                    state: "latest"
                  - name: bar
                    version: "1.0.0"
              - nodejs_version_major: "20"
                nodejs_prefix: /usr/local/node-20
                nodejs_user_symlinks: true
                nodejs_npm_packages:
                  - name: foo
                    state: "latest"
                  - name: bar
                    version: "2.0.0"
```

When `nodejs_vars` is provided, the role loops internally over each entry. Only variables present in the entry override the role defaults — absent variables use their defaults.

When `nodejs_vars` is empty (default `[]`), the role runs once using directly passed variables:

```yaml
- ansible.builtin.include_role:
    name: ansible-role-nodejs
  vars:
    nodejs_version_major: "20"
    nodejs_prefix: /usr/local/node-20
```

**Note:** Do not combine `nodejs_vars` with directly passed per-version variables (e.g. `nodejs_version_major`) in the same `include_role` call. Direct variables take precedence over the entries in `nodejs_vars`, causing every iteration to use the same values. Variables that are not part of the version loop, such as `nodejs_nvm_version`, can safely be passed alongside `nodejs_vars`:

```yaml
- ansible.builtin.include_role:
    name: ansible-role-nodejs
  vars:
    nodejs_vars: "{{ nodejs_role_vars }}"
    nodejs_nvm_version: "0.40.4"
```

Example user with a specific `nodejs_version` defined:

```yaml
users:
  - name: example
    uid: 1500
    nodejs_version: "20"
    domains:
      - name: www.example.com
```

## Removing a version

Set `nodejs_removed: true` on a version to remove it. This removes its prefix directory, its downloaded
sources in `nodejs_src_prefix` and all symlinks in `/home/<user>/bin` that still point into its prefix:

```yaml
- ansible.builtin.include_role:
    name: ansible-role-nodejs
  vars:
    nodejs_default_version: "22"
    nodejs_vars:
      - nodejs_version_major: "22"
        nodejs_prefix: /usr/local/node-22
        nodejs_user_symlinks: true
      - nodejs_version_major: "18"
        nodejs_prefix: /usr/local/node-18
        nodejs_removed: true
```

The role fails when the prefix contains a different major version than the one you remove, according to its
`include/node/node_version.h`. When
`/usr/local/bin/node`, `npm` or `npx` still point into the removed prefix, they are replaced by symlinks to the
default version in `/usr/local/node-<nodejs_default_version>`. The role fails when the default version is not
installed in that prefix yet. When a version is still installed directly in `/usr/local`, `npm` and `npx` are
instead replaced by symlinks to its npm in `/usr/local/lib/node_modules/npm`, so they keep running on the same
Node.js as `/usr/local/bin/node`. Other symlinks in `/usr/local/bin` that point into the removed prefix, for example a
`pm2` symlink created by a playbook, are replaced by symlinks to the binary with the same name in
`/usr/local/node-<nodejs_default_version>/bin`. The role fails when the default version does not have that binary. It also fails when `/home/<user>/bin/node` of a user still points into the removed
prefix, for example a user without `nodejs_version` on a host where the default version was changed. Put the
default version, with `nodejs_user_symlinks: true`, before the removed version in `nodejs_vars`, so the symlinks
are replaced first in the same run.

The role fails when the removed version has global npm packages (other than `npm` and `corepack`) that are not
installed in the default version in `/usr/local/node-<nodejs_default_version>`, or when it has such packages and
`nodejs_default_version` is not set. Add them to the `nodejs_npm_packages` of the default version first, and put
the default version before the removed version in `nodejs_vars`, so they are installed in the same run.

To remove a version that was installed without its own prefix (directly in `/usr/local`), leave out
`nodejs_prefix`. The role then removes `/usr/local/bin/node`, `/usr/local/lib/node_modules`,
`/usr/local/include/node` and the Node.js documentation in `/usr/local/share`. All globally installed npm packages,
such as PM2, are removed with it. The npm binaries in `/usr/local/bin` that point into `/usr/local/lib/node_modules`,
such as `/usr/local/bin/pm2`, are replaced by symlinks to the binary with the same name in
`/usr/local/node-<nodejs_default_version>/bin`. The role fails when the default version does not have that binary.
Paths that point into `/usr/local/lib/node_modules` directly, such as `ExecStart=/usr/local/lib/node_modules/pm2/bin/pm2`
in a systemd unit, stop working; change them to `/usr/local/bin/pm2` before the removal.

The role reads the installed version from `/usr/local/include/node/node_version.h`, or from `/usr/local/bin/node`
when that header does not exist. It fails when that is a different major version than the one you
remove, and skips the removal when no Node.js version is installed in `/usr/local` anymore:

```yaml
- hosts: example

  vars:
    nodejs_default_version: "22"

  tasks:
    - name: Install Node.js
      tags: [nodejs]
      block:
        - ansible.builtin.include_role:
            name: ansible-role-nodejs
          vars:
            nodejs_vars:
              - nodejs_version_major: "22"
                nodejs_prefix: /usr/local/node-22
              - nodejs_version_major: "18"
                nodejs_removed: true
```

While a version is still installed directly in `/usr/local`, installing the default version leaves
`/usr/local/bin/node`, `npm` and `npx` untouched, so the `npm` of the default version does not run on an older
Node.js. After the removal, they are replaced by symlinks to the default version in
`/usr/local/node-<nodejs_default_version>`. The role fails when `nodejs_default_version` is not set or the default
version is not installed in that prefix yet, because the `npm` and `npx` binaries of the remaining versions start
with `#!/usr/bin/env node` and stop working without `/usr/local/bin/node`. Put the default version before the
removed version in `nodejs_vars`, so it is installed first in the same run.

The default version can have the same major version as the removed version, so this also migrates a single
Node.js version in `/usr/local` to its own prefix. Globally installed npm packages are not moved; install them
again with `nodejs_npm_packages` of the default version.

The role fails when you try to remove the prefix of the version set in `nodejs_default_version`, the prefix that
a user on the host still uses through their `nodejs_version`, or a prefix that is not `/usr/local` or a directory
named `node-<version>` (for example `/usr/local/node-18`). Change the default version and the `nodejs_version` of
those users first. It also fails when another entry in `nodejs_vars` installs a version in the prefix you remove.
The removal deletes all downloaded sources of the major version, including older patch versions, except the versions
that are still installed in `/usr/local` or in a `/usr/local/node-<version>` prefix.

## Migration

To migrate from single node version to multiple node versions, manually actions are needed after the multiple versions are installed. The example below migrates a single node-20 version with existing node_modules to a multiple versions setup.

```shell
rm /usr/local/bin/node
ln -s /usr/local/node-20/bin/node /usr/local/bin/node

rm -rf /usr/local/node-20/lib/node_modules
mv /usr/local/lib/node_modules /usr/local/node-20/lib/
```

## Testing

Run lint and the Molecule scenarios from the role directory:

```shell
ansible-lint
molecule test -s default
molecule test -s remove
molecule test -s remove-default
molecule test -s remove-npm-packages
```

The scenarios default to `linux/amd64`, matching both the hosts this role
targets and CI. On an ARM workstation run them natively instead, because amd64
containers need emulation there, which can make Node.js crash at random. That
tests a different architecture than production, so a green local run is not a
substitute for CI:

```shell
export MOLECULE_DOCKER_PLATFORM=linux/arm64
```

`default` runs the plain installation in `/usr/local`, which the container
images use. `remove` removes a version installed in `/usr/local` and a prefixed
version next to a new default. `remove-default` and `remove-npm-packages` cover
the fail-safes of the removal and the relinking of the symlinks.

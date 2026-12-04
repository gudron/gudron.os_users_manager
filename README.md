gudron.os_users_manager
=========

Role for manage operation system users and groups

Supported platforms
-------------------

The role supports and is tested on the following platforms:

  * Ubuntu 22.04 (jammy), 24.04 (noble) and 26.04 (resolute);
  * Debian 10 (buster), 11 (bullseye), 12 (bookworm) and 13 (trixie);
  * Alpine Linux (all releases; tested on 3.23).

Support for Ubuntu 20.04 (focal) was dropped as it reached end of
life. Older legacy platforms (Ubuntu 16.04/18.04, Debian 8/9 and
Alpine 3.11) are no longer declared or supported.

Role Variables
--------------

### General variables

  * `users_list_params: list`
    List of users parameters. Like `name`, `shell`, `password` and etc.

    Supported parameters: [defaults/main.yml](defaults/main.yml).

  * `groups_list_params: list`
    List of groups parameters.

    Supported parameters: [defaults/main.yml](defaults/main.yml).


#### Users parameters

  * `name: string`
    User name.

  * `shell: string`
    User shell. Required; the shell basename must be a key of the
    OS-specific `os_users_manager_shells` catalog (see
    [Shell catalog](#shell-catalog) and
    [Input validation](#input-validation)).

  * `is_sudo: boolean`
    Flag indicating that the user is an sudo.

  * `no_pwd_sudo: boolean`
    Flag indicating that the user can use sudo privelegies without promt password.

  * `password: string`
    User password in plaintext. Optional.

    The plaintext password is hashed with sha512crypt (`password_hash('sha512')`)
    before it is passed to the target host. It is ignored when
    `password_hash` is set.

    Never store plaintext passwords in plain variables or inventory.
    Always keep them in ansible-vault encrypted variables (see
    [Passwords and ansible-vault](#passwords-and-ansible-vault)).

    The password is set only when the user is created. To force a
    password change on an existing user, set `force_password_change: true`
    for that user.

  * `password_hash: string`
    Ready-made crypt hash of the user password, e.g. sha512crypt
    (`$6$...`). Optional.

    The hash is passed to the target host as is, without re-hashing.
    It takes priority over `password`.

    If neither `password_hash` nor `password` is set, the user is
    created with a locked password (`!` in the shadow file).

  * `force_password_change: boolean`
    Flag indicating that the user password must be updated even if the
    user already exists. Defaults to `false`.

    ```yaml
    users_list_params:
      - name: example_user
        password: "{{ vault_example_user_password }}"
        force_password_change: true
    ```

  * `email: string`
    User email.

  * `groups: list`
    The list of groups the user is a member of.

  * `append_groups: boolean`
    Flag indicating that the user is only added to the groups listed
    in `groups`, without revoking existing memberships. Defaults to
    `false`.

    When `false` (default), the role is the source of truth for the
    user's group membership: memberships in groups not listed in
    `groups` are revoked, even if they were granted outside the
    role. Set `append_groups: true` if some of the user's group
    memberships are managed outside this role.

  * `state: string`
    User account state: `present` (default) or `absent`. Optional.

    When `absent`, the user account is removed. The home directory is
    kept unless `remove_home: true` is set. SSH key management tasks
    (the `~/.ssh` directory and `authorized_keys`) are skipped for
    removed users, so the role never re-creates home directory content
    of a deleted account. Other parameters (`shell`, `groups`,
    `password`, ...) are ignored by the user module when `absent`,
    but `shell` must still pass input validation.

  * `locked: boolean`
    Flag indicating that the user password must be locked
    (mapped to the `password_lock` parameter of the `user` module).
    Optional; when not set, the current lock state is left unchanged.
    Set `locked: true` to lock the password, `locked: false` to
    explicitly unlock it.

    Locking disables password authentication but does not remove the
    account; it can be unlocked by setting `locked: false`. Note that
    locking the password does not block key-based SSH logins.

  * `expires: integer`
    Account expiry date as a Unix timestamp (seconds since epoch).
    Optional; when not set, the module parameter is omitted and the
    current expiry is left unchanged. A negative value clears the
    expiry date (supported on GNU/Linux and FreeBSD).

  * `remove_home: boolean`
    Flag indicating that the home directory and mail spool must be
    removed together with the user when `state: absent` (mapped to
    the `remove` parameter of the `user` module). Defaults to
    `false` (the home directory is kept).

    ```yaml
    users_list_params:
      # Temporary lock: the user cannot log in with a password.
      - name: example_user
        shell: /bin/bash
        locked: true

      # Expire the account at 2030-01-01 00:00:00 UTC.
      - name: example_user
        shell: /bin/bash
        expires: 1893456000

      # Remove the user, keeping the home directory.
      - name: example_user
        shell: /bin/bash
        state: absent
    ```

  * `ssh: dict`
    The dictionary of user ssh settings.

    * `keys: list`
      The list of user ssh public key items. Each item defines:

      * `key: string`
        Inline public key content (e.g. `ssh-ed25519 AAAA... user@host`).
        Optional; takes priority over `pub` when both are set.

      * `pub: string`
        Path to a public key file on the control machine (read via
        `lookup('file', ...)`). Optional; used when `key` is not set.

      * `key_options: string`
        Optional authorized_keys options (e.g.
        `from="10.0.0.0/8",no-port-forwarding`), passed to the
        `authorized_key` module as `key_options`.

      * `exclusive: boolean`
        Optional, defaults to `false`. When `true`, all authorized
        keys not listed in `keys` are revoked for the user.

      * `comment: string`
        Optional label of the key item used in error messages.

      Key items are validated before installation: an item without
      both `key` and `pub`, or a resolved key that does not start
      with a supported key type (`ssh-rsa`, `ssh-ed25519`,
      `ecdsa-sha2-nistp256/384/521`), fails the play with a clear
      error message.

      > **Breaking change:** the `priv` field was removed. `pub` now
      > means a path to the PUBLIC key file (previously the role read
      > `<priv>.pub` and ignored `pub`). Paths to private keys must
      > not be passed to the role anymore.

Input validation
----------------

The role validates `groups_list_params` and `users_list_params`
before any group or user is created or changed, and fails fast with
a descriptive error message when the input is invalid. Validation
rules:

  * `groups_list_params` items: `name` is required and must match
    `^[a-z_][a-z0-9_-]{0,31}$`.

  * `users_list_params` items:

    * `name` is required and must match
      `^[a-z_][a-z0-9_-]{0,31}$` (1-32 characters: a lowercase letter
      or underscore, followed by lowercase letters, digits,
      underscores or dashes);

    * `shell` is required; its basename must be one of the shells
      supported by the target OS (a key of the
      `os_users_manager_shells` catalog from `vars/<distribution>.yml`,
      e.g. `bash`, `zsh`, `sh`, `true`, `false` on Ubuntu/Debian);
      the resolved catalog entry must carry a non-empty `bin_path`;

    * `groups`, when set, must be a list of group names.

    * `state`, when set, must be `present` or `absent`.

Password and password hash values are never included in validation
error messages.

Shell catalog
-------------

The user's login shell is resolved through the internal per-OS
catalog `os_users_manager_shells`, loaded from
`vars/<distribution>.yml` (a `vars/<distribution>-<version>.yml`
file takes priority when it exists; `vars/OtherLinux.yml` is the
fallback). Each catalog entry describes one shell, keyed by its
basename:

  * `bin_path: string`
    Absolute path of the shell executable. Always set; the user's
    `shell` resolves to this path.

  * `package_name: string`
    The OS package providing the shell. Omitted for shells provided
    by the base system (the busybox shells on Alpine, the `true` and
    `false` service shells).

  * `repository_name: string`
    Optional description of the repository providing the package.
    Inert data in this role (the role installs no packages); kept
    for catalog identity with `gudron.shells`. The `ubuntu_mirror`
    variable in `vars/Ubuntu.yml` exists only so that this entry
    template renders; the role never adds repositories.

The catalog content for Ubuntu, Debian, Alpine and OtherLinux is
identical to the shell catalog of the same OS in the
[gudron.shells](https://github.com/gudron/gudron.shells) role, so
both roles can run in a single play (e.g. via the `gudron.os_users`
meta-role) without interfering with each other. Documented
deviations:

  * On Debian, `ash` maps to the `dash` package: dash is the direct
    descendant of the original ash.
  * On Ubuntu 26.04 the `ash` package does not exist in the
    distribution repositories, so `ash` maps to `/bin/dash`
    (`vars/Ubuntu-26.04.yml`).

Fedora (`vars/Fedora.yml`) is declared as a supported platform, but
it is not covered by the molecule scenario, so its catalog entries
are not verified by tests.

An unknown shell (a basename missing from the catalog) fails
input validation with an explicit error message naming the
offending shell and listing the supported ones; an entry without a
non-empty `bin_path` (e.g. a broken catalog override via extra
vars) also fails validation. There is no fallback shell: earlier
versions silently assigned `/bin/ash` to users with an
unresolvable shell, which masked catalog mismatches.

Passwords and ansible-vault
---------------------------

Plaintext user passwords must never be stored in plain variables or
inventory. Store them only in ansible-vault encrypted files, using the
`vault_` indirection pattern: the real secret lives in an encrypted
`vault` file under a `vault_`-prefixed name, while the `vars` file
references it.

1. Create a `group_vars/<group>/` directory with two files: `vars` and
   `vault`.
2. Put the real secret into the `vault` file under a `vault_`-prefixed
   name:

   ```yaml
   # group_vars/example_project/vault
   vault_example_user_password: "new_example_password"
   ```

3. Reference it from the `vars` file:

   ```yaml
   # group_vars/example_project/vars
   users_list_params:
     - name: example_user
       password: "{{ vault_example_user_password }}"
   ```

4. Encrypt the `vault` file:

   ```shell
   ansible-vault encrypt group_vars/example_project/vault
   ```

Alternatively, generate a hash beforehand (e.g.
`mkpasswd -m sha-512`) and pass it via `password_hash`, so the
plaintext password never reaches the control machine.

Dependencies
------------

  * gudron.sudo - [Role for install sudo package and manage sudo privelegies](https://github.com/gudron/gudron.sudo)

Example Playbook
----------------

    - hosts: example_project:&example_project_stage
      any_errors_fatal: "{{ any_errors_fatal | default(true) }}"
      gather_facts: True

      roles:
        - name: gudron.os_users
          vars: 
            groups_list_params:
              - name: example_group

            users_list_params:
              - name: example_user
                shell: /bin/bash
                is_sudo: true
                no_pwd_sudo: true
                password: "{{ vault_example_user_password }}"
                email: example@example.com
                groups:
                  - sudo
                  - example_group
                ssh:
                  keys:
                    - pub: /path/to/ssh/keys/ansible_example.pub
                      key_options: from="10.0.0.0/8",no-port-forwarding
                      comment: ansible_example
                    - key: "ssh-ed25519 AAAA... example@example.com"
                      exclusive: true
                      comment: ansible_example_inline

Testing
-------

The role is tested with [Molecule](https://docs.ansible.com/molecule/)
using the docker driver. Prerequisites:

  * a running docker daemon;
  * Python test dependencies from `requirements.txt`
    (`pip install -r requirements.txt`);
  * Ansible collections from `molecule/default/collections.yml`
    (`ansible-galaxy collection install -r molecule/default/collections.yml`).

Run the full test sequence:

```shell
molecule test
```

The default scenario converges the role on containers for every
supported platform listed in [Supported platforms](#supported-platforms)
(Ubuntu 22.04/24.04/26.04, Debian 10/11/12/13 and Alpine 3.23) and
verifies the security requirements: no empty or
unusable password fields for active users, correct password hashes,
untouched password hashes of pre-existing users (the default
`update_password: on_create` behaviour), locked accounts for users
without a password, correct `~/.ssh` and `authorized_keys`
permissions, and no plaintext passwords or password hashes leaking
into the Ansible output (the run log `molecule/default/ansible-output.log`
captured via `ANSIBLE_LOG_PATH` is scanned by the verify stage).

License
-------

Apache
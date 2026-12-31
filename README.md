andrewrothstein.systemd_service
=========
![Build Status](https://github.com/andrewrothstein/ansible-systemd_service/actions/workflows/build.yml/badge.svg)

Installs and configures a systemd service unit. Optionally creates a service account for it.

Installation
------------

From git, without contacting Ansible Galaxy. Add this to your `requirements.yml` and run `ansible-galaxy role install -r requirements.yml`:

```yml
- name: andrewrothstein.systemd_service
  src: https://github.com/andrewrothstein/ansible-systemd_service.git
  scm: git
  version: <commit sha>
```

Use the commit of the [release](https://github.com/andrewrothstein/ansible-systemd_service/tags) you want. A tag name also works, but a tag can be moved and a commit cannot.

From Ansible Galaxy:

```sh
ansible-galaxy role install andrewrothstein.systemd_service
```

Either way, the roles this one depends on are installed from git at the commits pinned in [meta/requirements.yml](meta/requirements.yml).

Requirements
------------

See [meta/requirements.yml](meta/requirements.yml)

Role Variables
--------------

See [defaults/main.yml](defaults/main.yml)

Dependencies
------------

See [meta/requirements.yml](meta/requirements.yml)

Example Usages
----------------

See [test.yml](test.yml)


License
-------

MIT

Author Information
------------------

Andrew Rothstein <andrew.rothstein@gmail.com>

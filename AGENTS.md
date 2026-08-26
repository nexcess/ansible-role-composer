# ansible-role-composer

Installs and configures Composer, the PHP dependency manager, on a target host.

## Architecture in a paragraph

The role exists so other playbooks can provision a host with a working `composer` binary
without repeating the install/verify/PATH-configuration steps themselves. It's a single-task-file
Ansible role. This repo, `nexcess/ansible-role-composer`, is a fork of its upstream source
`geerlingguy/ansible-role-composer` and is currently unmodified from it — nothing here is
Nexcess-specific.
`tasks/main.yml` is the only entry point: it checks whether Composer is already present, downloads
the official installer and verifies it against Composer's published signature before running it,
optionally self-updates to the configured branch, and writes a GitHub OAuth token into
`COMPOSER_HOME/auth.json` when one is configured. Two conditional sub-task files extend it:
`global-require.yml` installs `composer_global_packages` and exposes their `vendor/bin` on the
system `$PATH`, and `project-bin.yml` exposes a single project's `vendor/bin` on `$PATH`. The role
declares no dependencies in `meta/main.yml`, but it assumes PHP and git are already installed —
the Molecule test scenario satisfies that by pulling in `geerlingguy.php` and `geerlingguy.git`
before converging this role.

## File map

```
.ansible-lint              # ansible-lint config: skips rule IDs 106 and 204
.github/
  FUNDING.yml
  stale.yml                # auto-closes stale issues/PRs (inherited from upstream)
  workflows/
    ci.yml                 # lint job (yamllint + ansible-lint) + molecule job (3-distro matrix)
    release.yml            # on tag push, imports the role into Ansible Galaxy
.gitignore
.yamllint                  # max line length 140 (warning), ignores .github/stale.yml
defaults/
  main.yml                 # role variables and their defaults
LICENSE
meta/
  main.yml                 # Galaxy metadata: supported platforms, no role dependencies
molecule/
  default/
    converge.yml            # test playbook: installs PHP/git prerequisites, then geerlingguy.composer
    molecule.yml             # Docker driver; target distro set via $MOLECULE_DISTRO
    requirements.yml         # pulls in geerlingguy.php/git/repo-remi/repo-dotdeb — NOT geerlingguy.composer itself
README.md
tasks/
  global-require.yml        # installs composer_global_packages, adds their vendor/bin to $PATH
  main.yml                  # entry point: install/update Composer, write auth.json, include below
  project-bin.yml           # adds one project's vendor/bin to $PATH
templates/
  auth.json.j2              # COMPOSER_HOME/auth.json holding the GitHub OAuth token
  composer-project.sh.j2    # /etc/profile.d script exporting the project's vendor/bin
  composer.sh.j2            # /etc/profile.d script exporting the global vendor/bin
```

## Commands

```bash
yamllint .                              # lint YAML
ansible-lint                            # lint role structure/tasks
molecule test                           # full scenario: create, converge, verify, destroy
MOLECULE_DISTRO=ubuntu1804 molecule test  # pin the target distro (CI matrix: centos7, ubuntu1804, debian9)
```

`molecule/default/converge.yml` runs the role under test as `geerlingguy.composer`, but
`requirements.yml` doesn't install anything by that name and `meta/main.yml`'s `role_name` is
`composer`, not `geerlingguy.composer`. A bare `molecule test` from a checkout of this repo
only resolves the role because CI (`.github/workflows/ci.yml`) checks the code out into a
`geerlingguy.composer`-named directory first; running it from a plain `ansible-role-composer`
checkout will fail to find the role.

## Conventions

- Variables are prefixed `composer_` (see `defaults/main.yml`); `php_executable` and
  `composer_project_path` are documented in `README.md` but have no default — the former falls
  back to `php` via a `set_fact` guard in `tasks/main.yml`, the latter is required only when
  `composer_add_project_to_path` is true.
- `composer_keep_updated: true` overrides a pinned `composer_version` — self-update always
  installs the latest release. It still respects `composer_version_branch`, since that value is
  passed straight through to the `self-update` command.
- The installer is fetched over HTTPS and checksummed against `https://composer.github.io/installer.sig`
  before it runs; don't drop that verification step when editing `tasks/main.yml`.
- This role has no Nexcess-specific changes yet — before adding any, check whether the fix belongs
  upstream in `geerlingguy/ansible-role-composer` instead.

## See also

- [README.md](README.md) — role variables in full, example playbook
- [CONTRIBUTING.md](CONTRIBUTING.md) — PR process

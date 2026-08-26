# Contributing

Installs Composer, the PHP Dependency Manager, on any Linux or UNIX system.

## Development setup

See [AGENTS.md](AGENTS.md#commands) for build/test/lint commands — not repeated here.

## Opening a PR

Use this repo's PR template — link the ticket (Jira/Linear/an issue) and describe how the change
was verified.

## Before you open a PR

- [ ] `yamllint .` and `ansible-lint` pass locally
- [ ] `molecule test` passes for at least one target distro
- [ ] Docs (`README.md`/`AGENTS.md`) updated if this changes how the role is built, run, or used

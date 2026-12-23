# acasa OS

A read-only Debian image with acasa already installed.

> **Not started.** This repository holds no code yet, only its rules and checks. Work starts after acasa 1.0.

## What is planned

- An ISO built with mkosi
- Updates of the whole system with systemd-sysupdate, and a rollback when one fails

Until then, acasa installs on a Debian or Ubuntu server that you already have.

## Commands

Install [mise](https://mise.jdx.dev), then:

```bash
mise install
make check   # workflows, links and leaked secrets
```

## Contributing

Read the [contribution guide](https://github.com/acasaorg/.github/blob/main/CONTRIBUTING.md). All docs are in [docs/README.md](docs/README.md).

## Licence

[AGPL-3.0-or-later](LICENSE)

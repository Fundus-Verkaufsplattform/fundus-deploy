# AGENTS.md

## Project

Docker and Compose configuration for running Moodle 5.3 with PostgreSQL and the
Fundus plugin. See [README.md](README.md) for setup and operating instructions.

## Working agreements

- Treat the README and `.env.example` as the setup references; follow the
  documented Ubuntu WSL workflow.
- Keep `compose.dev.yml` local-only. Production uses `compose.yml` without the
  development override.
- Keep image names, tags, base-image versions, workflows, and documentation in
  sync when changing the build or release process.
- Plugin source belongs in the separate
  [`fundus` repository](https://github.com/Fundus-Verkaufsplattform/fundus).
- Keep all Fundus interface copy in German; keep identifiers, comments,
  docblocks/docstrings, and technical documentation in English.
- Set Moodle's default site language to German when changing installation or
  site configuration. The current install script does not set it explicitly.
- Follow the [style guide](docs/STYLE_GUIDE.md) and preserve existing Compose,
  shell, and workflow patterns.

## Safety and verification

- Treat `.env` as local secret configuration. Never commit or reproduce its
  values; replace example passwords as directed in the README.
- `scripts/install.sh` and `scripts/upgrade.sh` modify Moodle state. Run them
  only when required and against an isolated local stack, never production.
- After creating `.env` as documented, validate with
  `docker compose -f compose.yml config --quiet`. Include
  `-f compose.dev.yml` when validating the development override.
- Use relevant checks available in the repository. Do not invent tests or
  report checks that were not run.

## Boundaries

- Do not commit, push, publish images, or change remotes unless explicitly
  requested.
- Never add credentials, secrets, or generated local configuration.

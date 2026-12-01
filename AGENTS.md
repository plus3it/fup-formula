# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md


## Repository-specific

### Purpose

The `fup` formula installs packages from URLs. It has one state, `fup`. The state reads a dictionary of package names and URLs and installs each one with `pkg.installed` and `sources`. It reads the dictionary from the `urly-packages:lookup:pkgs` grain, and falls back to the pillar of the same name. If neither is set, it installs nothing. The test workflow runs the state with Linux `os_version` 8 and 9.

### Formula-specific files

- `tests/docker/centos6/Dockerfile` and `tests/docker/centos7/Dockerfile`: CentOS 6 and 7 images. `.github/workflows/test.yml` does not use them.

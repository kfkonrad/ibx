# ibx

[![standard-readme compliant](https://img.shields.io/badge/standard--readme-OK-green.svg?style=flat-square)](https://github.com/RichardLitt/standard-readme)

Automatically install custom tooling in `sbx` sandboxes

`ibx` is a transparent CLI wrapper around the Docker Sandbox tool (`sbx`). It passes every command through to `sbx` unchanged — except for `ibx run`, which automatically creates and provisions a repository-scoped sandbox on first use, then drops you straight into the agent on every subsequent run.

## Table of Contents

- [Install](#install)
- [Usage](#usage)
- [Maintainers](#maintainers)
- [Contributing](#contributing)
- [License](#license)

## Install

Copy `bin/ibx` somewhere on your `PATH`:

```sh
cp bin/ibx ~/.local/bin/ibx
chmod +x ~/.local/bin/ibx
```

Create a provisioning script at `~/.config/ibx/install-tools.sh` (or point `IBX_INSTALL_SCRIPT` at any existing script).
The following is a simple example of an `install-tools.sh` script:

```sh
#!/usr/bin/env bash

set -euxo pipeline

while ! sudo apt-get update; do sleep 1; done
sudo apt-get install -y nodejs npm python3-pip git curl
```

`sbx` may run `apt-get` commands at startup so you might want to loop the command as shown above.

### Environment variables

| Variable | Default | Description |
|---|---|---|
| `IBX_INSTALL_SCRIPT` | `~/.config/ibx/install-tools.sh` | Script piped into new sandboxes at creation time |
| `IBX_PREFIX` | `ibx-repo` | Prefix prepended to auto-generated sandbox names |

## Usage

```sh
# First run — creates sandbox, provisions it, then opens the agent
cd ~/projects/my-app
ibx run claude

# Subsequent runs — connects immediately, no provisioning
ibx run claude

# Explicit name bypasses lifecycle management
ibx run --name my-shared-box claude

# All other sbx commands pass through unchanged
ibx list
ibx delete ibx-repo-my-app
ibx ports ibx-repo-my-app
```

### How it works

Any subcommand other than `run` is forwarded directly to `sbx`. When `ibx run [agent]` is invoked without `--name`:

1. The current directory name is sanitized and prefixed to form a deterministic sandbox name (e.g. `ibx-repo-my-app`).
2. If the sandbox already exists, execution jumps straight to step 4.
3. The file at `$IBX_INSTALL_SCRIPT` is validated, the sandbox is created via `sbx create`, and the script is piped into it with `bash -s`. If provisioning fails, the half-created sandbox is deleted automatically.
4. The wrapper process is replaced with `sbx run --name <name> [agent]` via `exec`, so terminal controls (`Ctrl+C`, `Ctrl+D`) and signal handling work natively.

## Maintainers

[@kfkonrad](https://github.com/kfkonrad)

## Contributing

PRs accepted.

Small note: If editing the README, please conform to the
[standard-readme](https://github.com/RichardLitt/standard-readme) specification.

## License

MIT © 2026 Kevin F. Konrad

# agentbox

Run [omp](https://github.com/can1357/oh-my-pi) inside a
[microsandbox](https://github.com/superradcompany/microsandbox) (`msb`) microVM.

## Layout

- `omp-box` — the launcher; link to `~/.local/bin/omp-box` (`ln -s .../agentbox/omp-box
  ~/.local/bin/omp-box`) or add this dir to `PATH`
- `toolchain/Dockerfile` — debian-slim + git/gh/curl + the host `omp` binary
  injected via `--build-context host-tools`
- `sandbox.yaml` — VM config: mounts, `policy: public` egress, TLS inspection
- `secrets.yaml` — msb secret-substitution rules (guest sees `$MSB_*`
  placeholders; the host proxy injects real values for `allow` hosts only)
- `Taskfile.yml` — `task image:load` builds + loads the toolchain image
- `secrets.env.example` — format reference for `.env.age` contents

Per-directory secrets live at `~/.codevault/<dirname>/.env.age` (`age -p`,
host-side decrypt at VM create). Never committed.

## Requirements

- `msb` (`msb doctor` must pass; needs `/dev/kvm`)
- `age`, `docker`, `task`, `jq`, `sqlite3`
- `omp` on the host (mise `github:can1357-oh-my-pi`) — baked into the image at
  `task image:load` time

## Guest toolset

apt: git, git-lfs, gh, jq, python3+pip+venv, make, build-essential, file,
rsync, unzip/zip, podman (+crun, uidmap, fuse-overlayfs, slirp4netns).
From the host via `task image:stage-tools` (mise installs preferred since
Arch binaries may need newer glibc): omp, bat, fd, eza, yq, ruff, uv, task.
Node 24 + npm come from the `node:24-bookworm-slim` stage.

## Commands

```sh
omp-box --init          # create ~/.codevault/<basename>/.env.age
omp-box                 # create VM ompbox-<basename> if needed, run omp
omp-box --shell         # shell in the VM instead of omp
omp-box --recreate      # re-decrypt .env.age, recreate VM
omp-box --stop          # msb stop
task image:load      # rebuild toolchain after host omp updates
```

## Mounts / boundaries

| Host path                             | Guest path                     | Mode | Notes                        |
|---------------------------------------|--------------------------------|------|------------------------------|
| `$PWD` (of `omp-box` run)             | `/workspace`                   | rw   | project root                 |
| `~/.gitconfig`                        | `/root/.gitconfig`             | ro   | identity only, no creds      |
| `~/.omp/plugins` (if present)         | `/root/.omp/plugins`           | ro   | installed omp plugins        |
| `~/.omp/agent/skills` (resolved)      | `/root/.omp/agent/skills`      | ro   | skills (follows symlink)     |
| `~/.omp/agent/extensions` (if present)| `/root/.omp/agent/extensions`  | ro   | agent extensions             |
| `~/.config/omp/extensions` (if present)| `/root/.config/omp/extensions`| ro   | shared extensions            |

- Host omp config (`~/.omp/agent/config.yml`, `~/.config/omp/shared.yml`, and a
  consistent `.backup` snapshot of `~/.omp/agent/agent.db`) is copied into
  `/root/.omp` and `/root/.config/omp` at every `omp-box` start — never mounted.
  Plugins, skills, and extensions are mounted `ro`. Guest sessions and runtime
  state stay isolated inside the VM.
- `~/.codevault` is never mounted; `.env.age` is decrypted on the host before
  `msb create` and the plaintext only exists in the host process env.
- `secrets.yaml` decides where substituted secrets may go (`allow` hosts);
  guest env holds `$MSB_*` placeholders either way.

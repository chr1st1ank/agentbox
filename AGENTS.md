# agentbox

Run [omp](https://github.com/can1357/oh-my-pi) inside a
[microsandbox](https://github.com/superradcompany/microsandbox) (`msb`) microVM.

## Layout

- `omp-box` — the launcher; `task install` symlinks it to `~/.local/bin/omp-box`
  (or add this dir to `PATH`)
- `toolchain/Dockerfile` — base OS (`debian:bookworm-slim` + Node 24 + apt
  packages); host CLI tools (`omp`, `bat`, `fd`, `eza`, `yq`, `ruff`, `uv`,
  `task`) are mounted `:ro` at VM creation
- `sandbox.yaml` — VM config: resources, `policy: public` egress, TLS inspection,
  ports 8000/3000 published on `127.0.0.1`
- `Taskfile.yml` — `task doctor` checks prerequisites and runs `msb doctor`;
  `task install` runs doctor, links `omp-box`, creates the codevault; `task image`
  builds the base image, loads it into `msb`, and removes the local Docker tag so
  only BuildKit's cache + `msb`'s store remain
- `secrets.env.example` — format reference for `.env.age` contents (secret + allowed hosts per line)

Per-directory secrets live at `~/.codevault/<dirname>/.env.age` (`age -p`,
host-side decrypt at VM create). Every line is one protected secret with its own
allowed hosts (`NAME[:OPTIONS]@HOST[,HOST...]=value`), passed to `msb create
--secret`. Never committed.

## Requirements

- `msb` (`msb doctor` must pass; needs `/dev/kvm`)
- `age`, `docker`, `task`, `jq`, `sqlite3`
- `omp` on the host (mise `github:can1357-oh-my-pi`) — mounted `:ro` into
  `/usr/local/bin/omp` at VM creation (`omp-box --recreate` after host upgrades)

## Guest toolset

apt (in base image): git, git-lfs, gh, jq, python3+pip+venv, make,
build-essential, file, rsync, unzip/zip, podman (+crun, uidmap,
fuse-overlayfs, slirp4netns).
Node 24 + npm come from the `node:24-bookworm-slim` stage.
Mounted `:ro` from the host into `/usr/local/bin/` at `msb create` (mise
installs preferred since Arch binaries may link newer glibc): omp, bat, fd,
eza, yq, ruff, uv, task.

## Commands

```sh
task doctor             # check tools (omp-box --check, docker) + msb doctor
task install            # doctor, then symlink omp-box into ~/.local/bin, create ~/.codevault
omp-box --check         # report missing prerequisites (does not install anything)
omp-box --init          # create ~/.codevault/<basename>/.env.age
omp-box --edit          # decrypt .env.age, edit in vim, re-encrypt
omp-box                 # create VM ompbox-<basename> if needed, run omp
omp-box --shell         # shell in the VM instead of omp
omp-box --recreate      # re-decrypt .env.age, rebind host tool mounts, recreate VM
omp-box --stop          # msb stop
omp-box --cd            # subshell in the omp-box repo checkout (exit to return)
omp-box -h              # show usage
task image              # build base OS image and stream into msb (only when Dockerfile changes)
```

## Mounts / boundaries

| Host path                             | Guest path                     | Mode | Notes                        |
|---------------------------------------|--------------------------------|------|------------------------------|
| `$PWD` (of `omp-box` run)             | `/workspace`                   | rw   | project root                 |
| `~/.gitconfig`                        | `/root/.gitconfig`             | ro   | identity only, no creds      |
| host `omp`, `bat`, `fd`, `eza`, `yq`, `ruff`, `uv`, `task` | `/usr/local/bin/<tool>` | ro | resolved host binaries (`--mount-file`) |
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
- Each `.env.age` line is `NAME[:OPTIONS]@HOST[,HOST...]=value`; the hosts decide
  where the substituted secret may go; guest env holds `$MSB_*` placeholders.
- Corporate proxy: `omp-box` passes the host's `https_proxy`/`http_proxy` (and
  `no_proxy`) into the guest env and enables `--trust-host-cas` at VM creation;
  `OMPB_PROXY=<url|none>` overrides. msb's transparent egress and `--proxy`
  (CONNECT by IP) do not work behind Zscaler. Proxied traffic bypasses msb's TLS
  interception, so `$MSB_*` secrets are not substituted on it.

# agentbox

Toolchain and configuration for running [omp](https://github.com/can1357/oh-my-pi)
inside a [microsandbox](https://github.com/superradcompany/microsandbox) microVM.

## Layout

- `toolchain/Dockerfile` — debian-slim + Node 24 + git/gh/curl/python/podman
- `sandbox.yaml` — VM config: resources, `policy: public` egress, TLS inspection,
  ports 8000/3000 published on `127.0.0.1`
- `Taskfile.yml` — `task doctor` checks prerequisites (`omp-box --check`, `docker`)
  and runs `msb doctor`; `task install` runs doctor, then links `omp-box` into
  `~/.local/bin` and creates the codevault; `task image` builds the base image,
  loads it into `msb`, and drops the duplicate Docker image tag
- `secrets.env.example` — format reference for `.env.age` contents (secret value
  and allowed hosts in one line)

The launcher is `omp-box` in this repo (`task install` links it into
`~/.local/bin`). Per-directory encrypted secrets live in
`~/.codevault/<dirname>/.env.age` (`age -p`, host-side decryption at VM start);
each line carries its own allowed hosts.
Open a subshell in the checkout from anywhere with `omp-box --cd` (like
`chezmoi cd`; `exit` returns you to where you started).

## Requirements

- `msb` (`msb doctor` must pass; needs `/dev/kvm`), `docker`, `task`, `age`,
  `sqlite3`
- Host CLI tools installed via `mise` (`omp`, `bat`, `fd`, `eza`, `yq`, `ruff`,
  `uv`, `task`); `omp` is required, the others are skipped with a warning

`task doctor` (or `omp-box --check`) reports anything missing; it does not
install tools for you.

## First run

```sh
git clone https://github.com/chr1st1ank/agentbox.git && cd agentbox
task install                  # doctor (tools + msb doctor), link omp-box, create ~/.codevault
task image                    # once (only needed when toolchain/Dockerfile changes)
cd <project>
omp-box --init                # create ~/.codevault/<dirname>/.env.age
omp-box                       # creates VM ompbox-<dirname>, then runs omp
```

## Notes

- Host CLI tools (`omp`, `bat`, `fd`, `eza`, `yq`, `ruff`, `uv`, `task`) are
  mounted read-only into `/usr/local/bin/` at VM creation (`omp-box --recreate`
  picks up new host versions without rebuilding the image).
- Host `omp` config (`config.yml`, `shared.yml` with `~/.config/omp/` paths
  rewritten to `/root/.config/omp/`, and an `agent.db` auth snapshot) is copied
  into the guest on each `omp-box` run. Host plugins, skills, and extensions are
  mounted read-only at VM creation — guest sessions and state cannot mutate
  host `~/.omp`.
- Secrets in `.env.age` only take effect at `msb create`; `omp-box --recreate`
  after editing them. Every line is a protected secret in msb's `--secret`
  syntax: `NAME[:OPTIONS]@HOST[,HOST...]=value` (e.g.
  `GH_TOKEN@github.com,api.github.com=ghp_xxx`). The guest only gets a
  `$MSB_NAME` placeholder; the proxy substitutes the value for those hosts only.
  A line without `@hosts` is rejected. See `secrets.env.example`.
- Edit secrets with `omp-box --edit` (decrypts to RAM-backed `/dev/shm`, opens
  vim, re-encrypts; you'll be asked for the passphrase twice).
- Behind a corporate proxy (host `https_proxy`/`http_proxy` set), the VM gets the
  same proxy as env vars (plus `no_proxy`) and the host CA bundle, because the
  host has no direct internet and msb's own `--proxy` sends `CONNECT <ip>`, which
  Zscaler drops. `OMPB_PROXY=<url>` overrides, `OMPB_PROXY=none` disables;
  applied at VM creation (`--recreate`). Traffic through the proxy is opaque to
  msb, so secret substitution does not apply to it.
- `gh` auth is not configured in the guest — run `gh` from the host.

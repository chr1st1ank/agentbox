# agentbox

Toolchain and configuration for running [omp](https://github.com/can1357/oh-my-pi)
inside a [microsandbox](https://github.com/superradcompany/microsandbox) microVM.

## Layout

- `toolchain/Dockerfile` — debian-slim + git/gh/curl + the host `omp` binary
  (injected via `--build-context host-tools`, tracks mise updates on rebuild)
- `sandbox.yaml` — VM config: mounts, `policy: public` egress, TLS inspection
- `secrets.yaml` — msb secret-substitution rules (guest sees `$MSB_*`
  placeholders; the host proxy injects real values for `allow`-listed hosts)
- `Taskfile.yml` — `task image:load` builds + loads the toolchain image

The launcher is `omp-box` in this repo — link it to `~/.local/bin/omp-box` or put the
repo on `PATH`. Per-directory encrypted secrets live in
`~/.codevault/<dirname>/.env.age` (`age -p`, host-side decryption at VM start).

## First run

```sh
task image:load            # once (or after host omp updates)
cd <project>
omp-box --init                # create ~/.codevault/<dirname>/.env.age
omp-box                       # creates VM ompbox-<dirname>, then runs omp
```

## Notes

- `~/.omp` is mounted read-write in the guest — shared `agent.db` with host
  sessions. Don't run host `omp` and `omp-box` concurrently.
- Secrets in `.env.age` only take effect at `msb create`; `omp-box --recreate`
  after editing them.
- `gh` auth is not configured in the guest — run `gh` from the host.

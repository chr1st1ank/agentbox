# Multi-stage: node runtime and host binaries are injected, not apt-installed.
FROM node:24-bookworm-slim AS node
FROM debian:bookworm-slim

# Host single-binary tools staged by `task image:stage-tools` (mise builds
# preferred — Arch host binaries may link glibc > bookworm's 2.36).
COPY --from=host-tools omp bat fd eza yq ruff uv task /usr/local/bin/
COPY --from=node /usr/local/bin/node /usr/local/bin/node
COPY --from=node /usr/local/lib/node_modules /usr/local/lib/node_modules
RUN chmod 755 /usr/local/bin/omp /usr/local/bin/bat /usr/local/bin/fd \
      /usr/local/bin/eza /usr/local/bin/yq /usr/local/bin/ruff \
      /usr/local/bin/uv /usr/local/bin/task \
    && ln -s ../lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
    && ln -s ../lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
       bash ca-certificates curl git git-lfs gh jq \
       python3 python3-pip python3-venv \
       make build-essential file rsync unzip zip \
       podman crun uidmap fuse-overlayfs slirp4netns \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /workspace
CMD ["sh"]

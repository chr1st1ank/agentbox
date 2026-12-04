# Multi-stage: node runtime from official image; host CLI binaries (omp, bat,
# fd, eza, yq, ruff, uv, task) are mounted read-only at VM creation by omp-box.
FROM node:24-bookworm-slim AS node
FROM debian:bookworm-slim

COPY --from=node /usr/local/bin/node /usr/local/bin/node
COPY --from=node /usr/local/lib/node_modules /usr/local/lib/node_modules
RUN ln -s ../lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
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

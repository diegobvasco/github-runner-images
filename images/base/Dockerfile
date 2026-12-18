FROM ghcr.io/actions/actions-runner:latest

USER root

# The upstream image ships a static `docker` CLI and the buildx plugin only — no
# Compose. Without the plugin, `docker compose up --build` dies with a misleading
# "unknown flag: --build" (the bare CLI parses flags before it fails to resolve
# `compose`). docker-compose-v2 provides /usr/libexec/docker/cli-plugins/docker-compose;
# it is a client-side plugin, so the engine can still be the ARC dind sidecar.
RUN apt-get update && apt-get install -y \
    git \
    curl \
    unzip \
    sudo \
    ca-certificates \
    jq \
    make \
    build-essential \
    zstd \
    docker.io \
    docker-compose-v2 \
    && rm -rf /var/lib/apt/lists/*

# Legacy `docker-compose` spelling for workflows written against Compose v1 or
# GitHub's hosted runners (which ship both forms). The plugin behaves as the
# standalone CLI when invoked under this name.
RUN ln -s /usr/libexec/docker/cli-plugins/docker-compose /usr/local/bin/docker-compose

# Node 24 (NodeSource). The upstream image carries no Node at all; jobs get
# their per-job Node from setup-node, this is the system fallback and the
# npx/npm the Playwright layer below needs at build time.
RUN curl -fsSL https://deb.nodesource.com/setup_24.x | bash - \
    && apt-get install -y nodejs \
    && rm -rf /var/lib/apt/lists/*

# Playwright CLI + Chromium's system libraries. Keep the CLI version in sync
# with the @playwright/test the e2e suite runs (classroom-tasks pins 1.64.1):
# the CLI version decides which browser revision `install chromium` fetches.
RUN npm install --global playwright@1.64.1 \
    && playwright install-deps chromium \
    && npm cache clean --force \
    && rm -rf /var/lib/apt/lists/*

# Rust — pinned to the exact toolchain classroom-tasks' backend/Dockerfile
# builds with, so CI compiles with the same compiler as production and
# rust-cache keys stay stable. Bump the two together.
USER runner
ENV RUSTUP_HOME=/home/runner/.rustup \
    CARGO_HOME=/home/runner/.cargo \
    PATH=/home/runner/.cargo/bin:${PATH}
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \
    | sh -s -- -y --no-modify-path --profile minimal --default-toolchain 1.99.1

# The Chromium browser itself, into the runner user's cache where the e2e
# job's `playwright install` looks (~/.cache/ms-playwright). Baked here so a
# cold runner never downloads ~170 MB; a Playwright version bump just adds
# the new revision at run time.
RUN playwright install chromium

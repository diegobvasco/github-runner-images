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
    docker.io \
    docker-compose-v2 \
    && rm -rf /var/lib/apt/lists/*

# Legacy `docker-compose` spelling for workflows written against Compose v1 or
# GitHub's hosted runners (which ship both forms). The plugin behaves as the
# standalone CLI when invoked under this name.
RUN ln -s /usr/libexec/docker/cli-plugins/docker-compose /usr/local/bin/docker-compose

USER runner
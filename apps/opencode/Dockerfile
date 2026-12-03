FROM ghcr.io/anomalyco/opencode:2.4.4@sha256:6ef7f1ddb425e21d9bcae4d22dbaa32d8db588365a98e084c2f953aabfa6dabd

LABEL org.opencontainers.image.source=https://github.com/philmichel/containers
LABEL org.opencontainers.image.description="opencode with git and a small agent toolbox"

# a coding agent that can actually commit: git + gh, plus the small
# tools an agent working on a GitOps repo reaches for constantly
RUN apk add --no-cache \
    bash \
    coreutils \
    curl \
    git \
    git-lfs \
    github-cli \
    jq \
    openssh-client \
    yq

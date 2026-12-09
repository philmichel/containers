FROM ghcr.io/anomalyco/opencode:2.5.0@sha256:4d08817c271938d26ddfdc7cf8fd59e5b8b4bc02819e9107caf23215e25cf5a8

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

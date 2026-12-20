FROM ghcr.io/anomalyco/opencode:2.6.5@sha256:4e883df725e39dacf66143b813ee6cf4ecf3c4f1c8d68d32259fbe94cc0e2e4b

LABEL org.opencontainers.image.source=https://github.com/philmichel/containers
LABEL org.opencontainers.image.description="OpenCode with Git, SSH signing support and home-ops pre-commit tools"

# OpenSSH looks up the pod's numeric UID even when HOME is set.
RUN addgroup -g 1000 opencode && \
    adduser -D -u 1000 -G opencode -h /data opencode

RUN apk add --no-cache \
    actionlint \
    bash \
    coreutils \
    curl \
    git \
    git-lfs \
    github-cli \
    jq \
    nodejs \
    openssh-client \
    python3 \
    shellcheck \
    yamllint \
    yq

# Alpine's mise is older than the minimum in home-ops/.mise/config.toml.
COPY --from=ghcr.io/jdx/mise:2026.12.14@sha256:68ceb7211167d149314203a33d18f004085412d61b0187b2923b564b43586ea7 /usr/local/bin/mise /usr/local/bin/mise

# Provision the CLIs only. Install hooks in the checkout, not during npm ci.
# Use the musl wheels instead of the Alpine 3.25 package for zizmor 1.27.0 (GHSA-f42p-wjw5-97qh).
COPY package.json package-lock.json requirements.txt /opt/hooks/
RUN apk add --no-cache --virtual .build-deps npm py3-pip && \
    python3 -m pip install --no-cache-dir --prefix=/usr/local --require-hashes \
        --only-binary=:all: -r /opt/hooks/requirements.txt && \
    npm ci --prefix /opt/hooks --ignore-scripts --no-audit --no-fund && \
    apk del .build-deps && rm -rf /root/.npm
ENV PATH="/opt/hooks/node_modules/.bin:${PATH}"

# Exercise the non-root runtime on both platforms. No key or repo in the layer.
USER 1000:1000
RUN --mount=type=tmpfs,target=/tmp <<'EOF'
set -eu
HOME=$(mktemp -d)
export HOME
cd "$HOME"
actionlint -version
mise --version
shellcheck --version
zizmor --version
git init -q
git config user.name 'Build test'
git config user.email test@example.invalid
ssh-keygen -q -t ed25519 -N '' -f signing
git config gpg.format ssh
git config user.signingkey "$PWD/signing"
git config commit.gpgsign true
printf 'test@example.invalid %s\n' "$(cat signing.pub)" > allowed
printf 'root = true\n[*.yaml]\nquote_type = single\n' > .editorconfig
cat > lefthook.yml <<'HOOK'
pre-commit:
  commands:
    format:
      glob: '*.yaml'
      run: oxfmt {staged_files}
      stage_fixed: true
    lint:
      run: yamllint probe.yaml
HOOK
lefthook install
printf '%s\n' '---' 'key: 1' 'key: 2' > probe.yaml
git add probe.yaml
if git hook run pre-commit > lint.log 2>&1; then exit 1; fi
grep -q 'key-duplicates' lint.log || { cat lint.log; exit 1; }
printf '%s\n' '---' 'wal_compression: "zstd"' > probe.yaml
printf '# Test\n' > probe.md
markdownlint-cli2 probe.md
git add probe.yaml probe.md
git commit -qm 'test: check hooks and SSH signing'
git show HEAD:probe.yaml | grep -Fx "wal_compression: 'zstd'"
git -c gpg.ssh.allowedSignersFile="$PWD/allowed" verify-commit HEAD
EOF

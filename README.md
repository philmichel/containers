# containers

Customized container images for [home-ops](https://github.com/philmichel/home-ops),
following the [home-operations/containers](https://github.com/home-operations/containers)
pattern: one directory per app under `apps/`, image tags track the upstream version,
monthly scheduled rebuilds pick up base-image fixes, Renovate bumps the pinned
upstream versions (`FROM` lines and annotated `*_VERSION` envs).

Images live here only when upstream genuinely lacks something — prefer official images.

## Images

| Image                           | Upstream                                 | Why                                     |
| ------------------------------- | ---------------------------------------- | --------------------------------------- |
| `ghcr.io/philmichel/opencode`   | `ghcr.io/anomalyco/opencode`             | Git, SSH signing and pre-commit tools   |
| `ghcr.io/philmichel/baikal`     | `sabre-io/Baikal` releases               | aalmenar/baikal-docker stopped updating |
| `ghcr.io/philmichel/4kuhd-nfs`  | `alpine` + `unfs3`, `rpcbind`            | answers MOUNT v1 (OPPO UDP-203)         |
| `ghcr.io/philmichel/basalt`     | `jesdga95/basalt` source                 | upstream publishes no image             |
| `ghcr.io/philmichel/excalidraw` | `excalidraw/excalidraw` `release` branch | upstream's image stopped updating       |

`apps/opencode` now defaults to UID/GID `1000:1000` instead of root. Make sure that
identity can write to `/data` and any mounted checkouts, including `.git`. The home-ops
pod already runs as `1000:1000`. In derived images, use `USER root` for package
installation and switch back to `USER 1000:1000` afterwards.

The OpenCode image includes Git LFS, gh,
OpenSSH, mise and the home-ops hook tools: Lefthook, oxfmt, yamllint, markdownlint-cli2,
ShellCheck, actionlint and zizmor. Run `lefthook install` in the trusted checkout after
cloning or upgrading an existing workspace. Configure signing separately at runtime;
the image does not ship a signing key.

`apps/baikal` continues [aalmenar/baikal-docker](https://github.com/aalmenar/baikal-docker)
(itself a fork of [ckulka/baikal-docker](https://github.com/ckulka/baikal-docker), MIT —
license retained in `apps/baikal/LICENSE`): nginx + sury PHP + msmtp, with the Baikal
release zip baked in.

`apps/4kuhd-nfs` is a userspace NFSv3 server (unfs3) whose mountd also answers MOUNT v1,
which the OPPO UDP-203 uses to list shares and which a kernel nfsd built without NFSv2
refuses. It starts as root only for rpcbind (which drops to `rpc` after binding :111);
unfsd runs as uid 1000 via su-exec. Expects `net.ipv4.ip_unprivileged_port_start=0` and
only `SETUID`/`SETGID` capabilities. Tagged with the Alpine version; Renovate bumps the
`FROM` and the monthly rebuild refreshes the apk packages.

`apps/basalt` packages [jesdga95/basalt](https://github.com/jesdga95/basalt) (MIT, license in
`apps/basalt/LICENSE`) from upstream's linux-x64 release archive, which carries every architecture in
that release: a model a later release adds arrives with Renovate's version bump, with no Dockerfile edit. The build checks the minisign signature on
`release.json` against upstream's pinned key and the archive against that manifest's sha256, then
builds the server's `.venv` from upstream's `uv.lock`, the tree upstream's own Dockerfile produces.
amd64 only: the engine targets Blackwell sm_120. The image tag is the basalt release, which Renovate bumps. It needs an NVIDIA GPU, a v2 config at `/data/basalt_config.json` (`/data` writable:
`HOME` is there, with the server's cache and logs) and the `.basalt` pack under `/models`. Like
upstream's image it binds `0.0.0.0` with no API key unless one is configured, so restrict access
to the port (home-ops: a CiliumNetworkPolicy).

An app's `platforms` file replaces the default `linux/amd64,linux/arm64` build platforms: one
platform per line or a comma-separated list.

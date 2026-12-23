# syntax=docker/dockerfile:1
FROM nvidia/cuda:13.5.1-runtime-ubuntu24.04@sha256:3cc4d3a61405857af7a8454514808b8b7b54ff5382a0aeab99eeabe1b2512b5e AS fetch

# renovate: datasource=github-releases depName=jesdga95/basalt
ARG BASALT_VERSION=v0.11.0
# upstream's release-signing key, pinned in its docs/release-manifest.md
ARG BASALT_MINISIGN_KEY=RWRhA2IaIZdjqpYwsI09d0kn79OedZqql6BE0BIpxuM49IRvLdET+a65

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl minisign python3 \
    && rm -rf /var/lib/apt/lists/*

COPY --from=ghcr.io/astral-sh/uv:0.14.0@sha256:63f073253f2826c7776cfd6072c08003422c4ada0ed87c7edc734ad2358f2c7f /uv /usr/local/bin/uv

WORKDIR /src
RUN base="https://github.com/jesdga95/basalt/releases/download/${BASALT_VERSION}" \
    && archive="basalt-${BASALT_VERSION}-linux-x64.tar.gz" \
    && curl -fsSL --remote-name-all "${base}/release.json" "${base}/release.json.minisig" \
    && minisign -Vqm release.json -P "${BASALT_MINISIGN_KEY}" \
    && sha256=$(python3 -c 'import json, sys; r = json.load(open("release.json")); assert r["tag"] == sys.argv[1], r["tag"]; print(next(a["sha256"] for a in r["assets"] if a["name"] == sys.argv[2]))' "${BASALT_VERSION}" "${archive}") \
    && curl -fsSLO "${base}/${archive}" \
    && echo "${sha256}  ${archive}" | sha256sum -c - \
    && mkdir -p /opt/basalt \
    && tar xzf "${archive}" -C /opt/basalt --strip-components=1 --no-same-owner

WORKDIR /opt/basalt
RUN UV_PYTHON=/usr/bin/python3 UV_PYTHON_PREFERENCE=only-system UV_PYTHON_DOWNLOADS=never UV_NO_CACHE=1 \
    uv sync --frozen

FROM nvidia/cuda:13.5.1-runtime-ubuntu24.04@sha256:3cc4d3a61405857af7a8454514808b8b7b54ff5382a0aeab99eeabe1b2512b5e

LABEL org.opencontainers.image.source=https://github.com/philmichel/containers
LABEL org.opencontainers.image.description="basalt inference engine (Blackwell sm_120): upstream's signed linux-x64 release, every architecture"
LABEL org.opencontainers.image.licenses=MIT

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates libavcodec60 libavformat60 libavutil58 libswscale7 python3 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /opt/basalt

COPY --from=fetch /opt/basalt/.venv /opt/basalt/.venv
COPY --from=fetch /opt/basalt/bin /opt/basalt/bin
COPY --from=fetch /opt/basalt/serve /opt/basalt/serve
COPY --from=fetch /opt/basalt/tools /opt/basalt/tools
COPY --from=fetch /opt/basalt/data /opt/basalt/data
COPY --from=fetch /opt/basalt/pyproject.toml /opt/basalt/uv.lock /opt/basalt/
COPY --from=fetch /opt/basalt/LICENSE /opt/basalt/THIRD_PARTY_LICENSES /opt/basalt/

ENV HOME=/data \
    PYTHONUNBUFFERED=1 \
    PATH=/opt/basalt/bin:$PATH

EXPOSE 8080

ENTRYPOINT ["basalt", "serve", "--config", "/data/basalt_config.json", "--host", "0.0.0.0"]

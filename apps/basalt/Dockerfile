# syntax=docker/dockerfile:1
FROM nvidia/cuda:13.5.1-devel-ubuntu24.04@sha256:eb219cfc50a7073426a21de46fdd8756394ca71ed115b6a33963536ceb199971 AS builder

# renovate: datasource=github-releases depName=jesdga95/basalt
ARG BASALT_VERSION=v0.10.0
ARG BASALT_MODELS="qwen4exp;museglimmer"

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates cmake git python3 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /opt/basalt
ADD --keep-git-dir=true https://github.com/jesdga95/basalt.git#${BASALT_VERSION} /opt/basalt/

RUN cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBASALT_MODELS="${BASALT_MODELS}" \
    && UV_PYTHON=/usr/bin/python3 UV_PYTHON_PREFERENCE=only-system UV_PYTHON_DOWNLOADS=never \
       cmake --build build -j"$(nproc)"

FROM nvidia/cuda:13.5.1-runtime-ubuntu24.04@sha256:3cc4d3a61405857af7a8454514808b8b7b54ff5382a0aeab99eeabe1b2512b5e

LABEL org.opencontainers.image.source=https://github.com/philmichel/containers
LABEL org.opencontainers.image.description="basalt inference engine (Blackwell sm_120) built for the qwen4exp and museglimmer architectures (Qwen4-35B-A3B, Qwen3.8-Flash-Next, Muse Glimmer 1.5)"
LABEL org.opencontainers.image.licenses=MIT

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates libavcodec60 libavformat60 libavutil58 libswscale7 python3 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /opt/basalt

COPY --from=builder /opt/basalt/.venv /opt/basalt/.venv
COPY --from=builder /opt/basalt/bin /opt/basalt/bin
COPY --from=builder /opt/basalt/serve /opt/basalt/serve
COPY --from=builder /opt/basalt/tools /opt/basalt/tools
COPY --from=builder /opt/basalt/data /opt/basalt/data
COPY --from=builder /opt/basalt/pyproject.toml /opt/basalt/uv.lock /opt/basalt/
COPY --from=builder /opt/basalt/LICENSE /opt/basalt/THIRD_PARTY_LICENSES /opt/basalt/

ENV HOME=/data \
    PYTHONUNBUFFERED=1 \
    PATH=/opt/basalt/bin:$PATH

EXPOSE 8080

ENTRYPOINT ["basalt", "serve", "--config", "/data/basalt_config.json", "--host", "0.0.0.0"]

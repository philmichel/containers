# syntax=docker/dockerfile:1
FROM nvidia/cuda:13.5.0-devel-ubuntu24.04@sha256:d3fa71793540a2b76ab227ee00016e754da2758b7a51b49bc8a72543af5a8bc2 AS builder

ARG BASALT_VERSION=c12e85b59740e08b3ef54173d49669e72ff1420a
ARG BASALT_MODELS=qwen4exp

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates cmake git python3 python3-venv \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /opt/basalt
ADD --keep-git-dir=true https://github.com/jesdga95/basalt.git#${BASALT_VERSION} /opt/basalt/

RUN cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBASALT_MODELS="${BASALT_MODELS}" \
    && cmake --build build -j"$(nproc)" \
    && python3 -m venv .venv \
    && .venv/bin/pip install --no-cache-dir -r requirements.txt

FROM nvidia/cuda:13.5.0-runtime-ubuntu24.04@sha256:ba4d4e8475ced890fb26f9661daf8dae7cce9827613682eb8b8379c5ecd94eba

LABEL org.opencontainers.image.source=https://github.com/philmichel/containers
LABEL org.opencontainers.image.description="basalt inference engine (Blackwell sm_120) built for the qwen4exp architecture (Qwen4-35B-A3B, Qwen3.8-Flash-Next)"
LABEL org.opencontainers.image.licenses=MIT

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates python3 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /opt/basalt

COPY --from=builder /opt/basalt/.venv /opt/basalt/.venv
COPY --from=builder /opt/basalt/bin /opt/basalt/bin
COPY --from=builder /opt/basalt/serve /opt/basalt/serve
COPY --from=builder /opt/basalt/tools /opt/basalt/tools
COPY --from=builder /opt/basalt/data /opt/basalt/data
COPY --from=builder /opt/basalt/requirements.txt /opt/basalt/requirements.txt
COPY --from=builder /opt/basalt/LICENSE /opt/basalt/THIRD_PARTY_LICENSES /opt/basalt/

ENV HOME=/data \
    PYTHONUNBUFFERED=1 \
    PATH=/opt/basalt/bin:$PATH

EXPOSE 8080

ENTRYPOINT ["basalt", "serve", "--config", "/data/basalt_config.json", "--host", "0.0.0.0"]

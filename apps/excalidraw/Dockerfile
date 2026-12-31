# syntax=docker/dockerfile:1
FROM --platform=$BUILDPLATFORM node:26-alpine@sha256:5f34ae846dc28d3666d2929d94301a3cf79ca946c36f467525ee869dfb171e33 AS build

# renovate-branch: depName=excalidraw/excalidraw branch=release
ARG EXCALIDRAW_VERSION=69172518099dde53f96febec45971759576f4c3a

ADD https://github.com/excalidraw/excalidraw.git#${EXCALIDRAW_VERSION} /src
WORKDIR /src
RUN npm install -g "$(node -p 'require("./package.json").packageManager.split("+")[0]')" \
    && pnpm install --frozen-lockfile \
    && NODE_ENV=production pnpm build:app:docker

FROM nginx:stable-alpine-slim@sha256:2192246648c6f5e77d39051cc572201eca0eb006a4bad0347eeab4768415b682

LABEL org.opencontainers.image.source=https://github.com/philmichel/containers
LABEL org.opencontainers.image.description="Excalidraw web app, built from upstream's release branch"
LABEL org.opencontainers.image.licenses=MIT

COPY --from=build /src/LICENSE /usr/share/licenses/excalidraw/LICENSE
COPY --from=build /src/excalidraw-app/build /usr/share/nginx/html

ARG BUILD_FROM=ghcr.io/hassio-addons/base:22.1.0
# hadolint ignore=DL3006
FROM ${BUILD_FROM}

# Set shell
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Environment configuration
ENV \
    S6_KILL_GRACETIME=3000 \
    S6_SERVICES_GRACETIME=25000

# Copy Z-Wave JS UI package.json, with its lock file
COPY package.json package-lock.json /opt/

# Setup base
#
# The lock file decides what gets installed, and "npm audit signatures" fails
# the build when a registry signature or attestation does not check out. Install
# scripts have to be listed in "allowScripts" in package.json.
#
# The serial port module comes with a binary for musl, so nothing is compiled
# here. Loading it is what makes the build fail if that binary ever goes missing.
RUN \
    apk add --no-cache \
        eudev=3.2.15-r1 \
        libusb=1.0.30-r0 \
        nginx=1.30.9-r0 \
        nodejs=26.15.1-r0 \
        npm=12.2.3-r0 \
    \
    && npm ci \
        --no-audit \
        --no-fund \
        --no-update-notifier \
        --omit=dev \
        --prefix /opt \
        --strict-allow-scripts \
    && npm audit signatures --prefix /opt \
    && node -e "require('/opt/node_modules/@serialport/bindings-cpp')" \
    \
    && npm cache clean --force \
    && rm -f -r \
        /etc/nginx \
        /root/.cache \
        /root/.config \
        /root/.npmrc \
        /root/.node-gyp \
        /root/.npm \
        /tmp/.[!.]* \
        /tmp/* \
        /usr/lib/node_modules \
        /usr/local/share/.cache

# Copy root filesystem
COPY rootfs /

# Health check
HEALTHCHECK CMD curl --fail http://127.0.0.1:8099/health/zwave || exit 1

# Build arguments
ARG BUILD_ARCH
ARG BUILD_DATE
ARG BUILD_DESCRIPTION
ARG BUILD_NAME
ARG BUILD_REF
ARG BUILD_REPOSITORY
ARG BUILD_VERSION

# Labels
LABEL \
    io.hass.name="${BUILD_NAME}" \
    io.hass.description="${BUILD_DESCRIPTION}" \
    io.hass.arch="${BUILD_ARCH}" \
    io.hass.type="addon" \
    io.hass.version=${BUILD_VERSION} \
    maintainer="Franck Nijhof <opensource@frenck.dev>" \
    org.opencontainers.image.title="${BUILD_NAME}" \
    org.opencontainers.image.description="${BUILD_DESCRIPTION}" \
    org.opencontainers.image.vendor="Home Assistant Community Apps" \
    org.opencontainers.image.authors="Franck Nijhof <opensource@frenck.dev>" \
    org.opencontainers.image.licenses="MIT" \
    org.opencontainers.image.url="https://frenck.dev/home-assistant-apps" \
    org.opencontainers.image.source="https://github.com/${BUILD_REPOSITORY}" \
    org.opencontainers.image.documentation="https://github.com/${BUILD_REPOSITORY}/blob/main/README.md" \
    org.opencontainers.image.created=${BUILD_DATE} \
    org.opencontainers.image.revision=${BUILD_REF} \
    org.opencontainers.image.version=${BUILD_VERSION}

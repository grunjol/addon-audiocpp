# Upstream audio.cpp 0.9.8 (full-vulkan). Pinned by tag AND digest because the bare
# :full-vulkan tag is rebuilt from upstream main every day: without the pin, rebuilding
# the add-on would bundle commits newer than the upstream release the version names.
ARG BUILD_FROM=ghcr.io/0xshug0/audio.cpp:0.9.8-full-vulkan@sha256:b95ec590010bd613b61f4b5857c9d121cdf02c3569815ae6fe045f93a269848b
FROM ${BUILD_FROM}

# The upstream image is a plain Ubuntu runtime: unprivileged user, no HA
# helpers. We keep its /app layout untouched (binaries + per-ISA ggml libs)
# and only add the Vulkan userspace pieces and our entrypoint.
USER root
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# libvulkan1 + mesa-vulkan-drivers: the Vulkan backend links libvulkan.so.1
# from the system and needs the Intel ANV ICD to see /dev/dri.
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        espeak-ng \
        jq \
        libvulkan1 \
        mesa-vulkan-drivers \
    && rm -rf /var/lib/apt/lists/*

COPY run.sh /run.sh
RUN chmod 755 /run.sh

ENTRYPOINT []
CMD ["/run.sh"]

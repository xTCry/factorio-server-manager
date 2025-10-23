# Glibc is required for Factorio Server binaries to run
FROM ubuntu

ARG MANAGER_VERSION
ENV FACTORIO_VERSION=stable \
    MANAGER_VERSION=${MANAGER_VERSION:-none} \
    RCON_PASS=""

RUN if [ "$MANAGER_VERSION" = "none" ]; then \
      export MANAGER_VERSION=$(curl -s https://api.github.com/repos/xTCry/factorio-server-manager/releases/latest | jq -r .tag_name); \
    fi && \
    echo "Manager version: $MANAGER_VERSION"

VOLUME /opt/fsm-data /opt/factorio/saves /opt/factorio/mods /opt/factorio/config

EXPOSE 80/tcp 34197/udp

RUN apt-get update && apt-get install -y curl tar xz-utils unzip jq && rm -rf /var/lib/apt/lists/*

WORKDIR /opt

# Install FSM
RUN curl --location "https://github.com/OpenFactorioServerManager/factorio-server-manager/releases/download/$MANAGER_VERSION/factorio-server-manager-linux-$MANAGER_VERSION.zip" \
         --output /tmp/factorio-server-manager-linux_${MANAGER_VERSION}.zip \
    && unzip /tmp/factorio-server-manager-linux_${MANAGER_VERSION}.zip \
    && rm /tmp/factorio-server-manager-linux_${MANAGER_VERSION}.zip \
    && mv factorio-server-manager fsm

COPY ./entrypoint.sh /opt/entrypoint.sh

ENTRYPOINT ["/opt/entrypoint.sh"]

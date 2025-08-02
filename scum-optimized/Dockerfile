FROM debian:bullseye-slim

LABEL maintainer="impaktt@openai.com"
LABEL description="SCUM Server with Wine, DXVK and Headless support"

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    curl wget gnupg2 ca-certificates unzip tar p7zip-full \
    software-properties-common lsb-release locales \
    xvfb xauth x11-utils libx11-6 libxext6 libxrender1 libxtst6 \
    libxi6 libdbus-1-3 libgl1-mesa-glx libgl1-mesa-dri libglu1-mesa \
    mesa-utils libosmesa6 libpulse0 pulseaudio libgtk-3-0 \
    net-tools iputils-ping dnsutils socat screen \
    && rm -rf /var/lib/apt/lists/*

RUN echo "en_US.UTF-8 UTF-8" > /etc/locale.gen && \
    locale-gen && \
    update-locale LANG=en_US.UTF-8

ENV LANG en_US.UTF-8
ENV LANGUAGE en_US:en
ENV LC_ALL en_US.UTF-8

RUN dpkg --add-architecture i386 && apt-get update && \
    apt-get install -y wine64 wine32 winbind && \
    rm -rf /var/lib/apt/lists/*

ENV DXVK_VERSION 2.3
RUN mkdir -p /opt/dxvk && \
    curl -L -o /tmp/dxvk.tar.gz https://github.com/doitsujin/dxvk/releases/download/v${DXVK_VERSION}/dxvk-${DXVK_VERSION}.tar.gz && \
    tar -xf /tmp/dxvk.tar.gz -C /opt/dxvk --strip-components=1 && \
    rm /tmp/dxvk.tar.gz

RUN curl -o /usr/local/bin/winetricks https://raw.githubusercontent.com/Winetricks/winetricks/master/src/winetricks && \
    chmod +x /usr/local/bin/winetricks

ENV WINEDEBUG=-all
ENV WINEPREFIX=/root/.wine

RUN wineboot --init || true && \
    winetricks -q vcrun2022 dotnet35 corefonts dxvk && \
    wineboot --restart || true

WORKDIR /mnt/server

CMD ["bash"]

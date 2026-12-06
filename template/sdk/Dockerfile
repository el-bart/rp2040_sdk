FROM debian:13

# basic tools
RUN apt-get update && apt-get install -y --no-install-recommends \
  gdb \
  gdb-multiarch \
  python3 \
  picocom \
  git \
  ca-certificates \
  make \
  cmake \
  ninja-build \
  g++

# tools for building RP2040 Pico SDK
RUN apt-get update && apt-get install -y --no-install-recommends \
  cmake \
  gcc-arm-none-eabi \
  libnewlib-arm-none-eabi \
  build-essential \
  libstdc++-arm-none-eabi-newlib \
  pkg-config

# since Debian:13 distro's openocd supports rp2040 out of the box
RUN apt-get update && apt-get install -y --no-install-recommends \
  openocd

# install RP2040 Pico SDK
ENV PICO_SDK_PATH=/opt/pico/pico-sdk
ENV PICO_SDK_VERSION=2.3.1
RUN mkdir -p "$(dirname "$PICO_SDK_PATH")" && \
    git clone \
          -c 'advice.detachedHead=false' \
          --branch "$PICO_SDK_VERSION" \
          "https://github.com/raspberrypi/pico-sdk.git" \
          "$PICO_SDK_PATH" \
          && \
    cd "$PICO_SDK_PATH" && \
    git submodule update --init

# install picotool (required since SDK 2.0.0)
ENV PICOTOOL_PATH=/opt/pico/picotool
ENV PICOTOOL_VERSION=2.3.1
RUN mkdir -p "$(dirname "$PICOTOOL_PATH")" && \
    git clone \
          -c 'advice.detachedHead=false' \
          --branch "$PICOTOOL_VERSION" \
          "https://github.com/raspberrypi/picotool.git" \
          "$PICOTOOL_PATH"
RUN cd "$PICOTOOL_PATH" && \
    mkdir build && \
    cd build && \
    cmake -G Ninja ../ && \
    ninja && \
    ninja install

# needed for calculating GATT files for BTLE
RUN apt-get update && apt-get install -y --no-install-recommends \
  python3-pycryptodome

# misc convenience tools
RUN apt-get update && apt-get install -y --no-install-recommends \
  tree \
  vim

COPY rp2040_* /usr/local/bin/

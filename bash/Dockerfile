FROM ubuntu:24.04

ENV DEBIAN_FRONTEND noninteractive

# Based on:
#  - https://github.com/themattrix/bashup

RUN apt-get update && apt-get install -y \
    at \
    lsof \
    python3.12 \
    python3-pip \
    python3.12-dev \
    sqlite3 \
    wget \
    rsync \
    git \
    && rm -rf /var/lib/apt/lists/*

RUN mkdir /docker-scripts
COPY build-bash /docker-scripts/
COPY build-bash-versions /docker-scripts/
RUN chmod +x /docker-scripts/* \
    && mv /docker-scripts/* /usr/local/bin/ \
    && rm -rf /docker-scripts

VOLUME ["/root/cylc-flow"]

ENV LC_ALL=C.UTF-8
ENV LANG=C.UTF-8
ENV USER=root

WORKDIR /

RUN update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.12 1

ENV BASH_VERSIONS_DIR /bash
RUN mkdir $BASH_VERSIONS_DIR \
    && build-bash-versions 3.2 4.2 5.1 5.3

# Test specific historical versions:
# 3.2: default version on MacOS
# 4.2: RHEL 7 (can remove in due course)
# 5.1: RHEL 9 (can remove in due course)
# 5.3: change in behaviour of traps
# The last parameter is the priority, the highest value is picked by default.
RUN update-alternatives --install /bin/bash bash /bash/bash-3.2 1 && \
    update-alternatives --install /bin/bash bash /bash/bash-4.2 2 && \
    update-alternatives --install /bin/bash bash /bash/bash-5.1 3 && \
    update-alternatives --install /bin/bash bash /bash/bash-5.3 4 && \
    update-alternatives --force --all && \
    update-alternatives --list bash

COPY global.cylc /root/.cylc/flow/global.cylc
COPY global.cylc /root/.cylc/flow/global-tests.cylc

# To change the system bash version, use for example:
# `update-alternatives --set bash /bash/bash-4.2`
# Or if using a terminal, `update-alternatives --config bash` then choose one

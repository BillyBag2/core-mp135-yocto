FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        git \
        python3 \
        python3-pip \
        python3-pexpect \
        python3-serial \
        python3-gi \
        python3-jinja2 \
        python3-subunit \
        python3-defusedxml \
        python3-cryptography \
        python3-distutils \
        gcc \
        g++ \
        make \
        bzip2 \
        cpio \
        diffstat \
        file \
        findutils \
        gawk \
        git-core \
        iputils-ping \
        libglib2.0-dev \
        liblz4-tool \
        locales \
        libsdl1.2-dev \
        libssl-dev \
        pngcrush \
        python3-pip \
        rsync \
        schedtool \
        sudo \
        texinfo \
        unzip \
        wget \
        xz-utils \
        zstd \
        nano \
    && rm -rf /var/lib/apt/lists/*

RUN curl -o /usr/local/bin/repo https://storage.googleapis.com/git-repo-downloads/repo && \
    chmod a+x /usr/local/bin/repo

RUN locale-gen en_US.UTF-8 && \
    update-locale LANG=en_US.UTF-8

WORKDIR /yocto

COPY ./entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh

ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
CMD ["bash"]

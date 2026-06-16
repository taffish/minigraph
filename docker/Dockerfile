ARG MINIGRAPH_VERSION=0.21
ARG MINIGRAPH_INTERNAL_VERSION=0.21-r606
ARG MINIGRAPH_SOURCE_SHA256=4272447393f0ae1e656376abe144de96cbafc777414d4c496f735dd4a6d3c06a
ARG K8_VERSION=1.2
ARG K8_LINUX_64_SHA256=5cfc413ea59acb842a0f0241382e64dc543712b9529506a50a63ee93466e080e
ARG K8_LINUX_AARCH64_SHA256=e1ef93069d7d2fecd45a4a63213bd0dd2b26cbcad50103ae82c8c1d3fb871ce8
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

FROM debian:12-slim AS builder

ARG MINIGRAPH_VERSION
ARG MINIGRAPH_INTERNAL_VERSION
ARG MINIGRAPH_SOURCE_SHA256
ARG K8_VERSION
ARG K8_LINUX_64_SHA256
ARG K8_LINUX_AARCH64_SHA256
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bzip2 \
            build-essential \
            ca-certificates \
            curl \
            zlib1g-dev; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build/minigraph

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/lh3/minigraph/archive/refs/tags/v${MINIGRAPH_VERSION}.tar.gz" \
      -o minigraph.tar.gz; \
    echo "${MINIGRAPH_SOURCE_SHA256}  minigraph.tar.gz" | sha256sum -c -; \
    tar -xzf minigraph.tar.gz --strip-components=1; \
    arch="$(uname -m)"; \
    case "${arch}" in \
      x86_64|amd64) make -j"$(nproc)" ;; \
      aarch64|arm64) make -j"$(nproc)" CFLAGS="-g -Wall -Wc++-compat -std=c99 -O3" ;; \
      *) echo "Unsupported build architecture: ${arch}" >&2; exit 1 ;; \
    esac; \
    mkdir -p \
      /opt/minigraph/bin \
      /opt/minigraph/share/doc/minigraph \
      /opt/minigraph/share/man/man1 \
      /opt/minigraph/share/licenses/minigraph \
      /opt/minigraph/share/licenses/k8 \
      /opt/minigraph/share/minigraph/misc \
      /opt/minigraph/share/minigraph/testdata; \
    install -m 0755 minigraph /opt/minigraph/bin/minigraph; \
    install -m 0755 misc/mgutils.js misc/mgutils-es6.js misc/gafcall.js /opt/minigraph/bin/; \
    install -m 0644 README.md NEWS.md /opt/minigraph/share/doc/minigraph/; \
    install -m 0644 minigraph.1 /opt/minigraph/share/man/man1/minigraph.1; \
    install -m 0644 LICENSE.txt /opt/minigraph/share/licenses/minigraph/LICENSE.txt; \
    cp -R misc/* /opt/minigraph/share/minigraph/misc/; \
    cp test/MT-human.fa test/MT-orangA.fa test/MT-chimp.fa test/MT.gfa /opt/minigraph/share/minigraph/testdata/; \
    case "${arch}" in \
      x86_64|amd64) \
        k8_url="https://conda.anaconda.org/bioconda/linux-64/k8-${K8_VERSION}-h6618dc6_3.tar.bz2"; \
        k8_sha="${K8_LINUX_64_SHA256}" ;; \
      aarch64|arm64) \
        k8_url="https://conda.anaconda.org/bioconda/linux-aarch64/k8-${K8_VERSION}-h7f4e536_3.tar.bz2"; \
        k8_sha="${K8_LINUX_AARCH64_SHA256}" ;; \
    esac; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL "${k8_url}" -o k8.tar.bz2; \
    echo "${k8_sha}  k8.tar.bz2" | sha256sum -c -; \
    mkdir k8-pkg; \
    tar -xjf k8.tar.bz2 -C k8-pkg; \
    install -m 0755 k8-pkg/bin/k8 /opt/minigraph/bin/k8; \
    install -m 0644 k8-pkg/info/licenses/LICENSE.txt /opt/minigraph/share/licenses/k8/LICENSE.txt; \
    /opt/minigraph/bin/minigraph --version 2>&1 | grep -Fx "${MINIGRAPH_INTERNAL_VERSION}" >/dev/null; \
    PATH="/opt/minigraph/bin:${PATH}" /opt/minigraph/bin/gafcall.js version | grep -Fx "r112" >/dev/null

FROM debian:12-slim

ARG MINIGRAPH_INTERNAL_VERSION
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            gzip \
            libgcc-s1 \
            libstdc++6 \
            zlib1g; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/minigraph/bin/ /usr/local/bin/
COPY --from=builder /opt/minigraph/share/doc/minigraph/ /usr/local/share/doc/minigraph/
COPY --from=builder /opt/minigraph/share/man/man1/minigraph.1 /usr/local/share/man/man1/minigraph.1
COPY --from=builder /opt/minigraph/share/licenses/minigraph/ /usr/local/share/licenses/minigraph/
COPY --from=builder /opt/minigraph/share/licenses/k8/ /usr/local/share/licenses/k8/
COPY --from=builder /opt/minigraph/share/minigraph/ /usr/local/share/minigraph/

RUN set -eux; \
    minigraph --version 2>&1 | grep -Fx "${MINIGRAPH_INTERNAL_VERSION}" >/dev/null; \
    { minigraph 2>&1 || true; } | grep -F "Usage: minigraph [options] <target.gfa> <query.fa> [...]" >/dev/null; \
    { mgutils.js 2>&1 || true; } | grep -F "Usage: mgutils.js <command> [arguments]" >/dev/null; \
    { mgutils-es6.js 2>&1 || true; } | grep -F "Usage: mgutils-es6.js <command> [arguments]" >/dev/null; \
    gafcall.js version | grep -Fx "r112" >/dev/null; \
    for cmd in minigraph k8; do \
      ldd "$(command -v "$cmd")" 2>&1 | grep -F "not found" && exit 1 || true; \
    done; \
    tmp=/tmp/minigraph-check; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp"; \
    cd "$tmp"; \
    minigraph /usr/local/share/minigraph/testdata/MT-human.fa /usr/local/share/minigraph/testdata/MT-orangA.fa > out.paf 2> out.log; \
    test -s out.paf; \
    grep -F "PA#NC_002083.1X" out.paf >/dev/null; \
    gzip -c /usr/local/share/minigraph/testdata/MT-orangA.fa > query.fa.gz; \
    minigraph /usr/local/share/minigraph/testdata/MT-human.fa query.fa.gz > gz.paf 2> gz.log; \
    test -s gz.paf; \
    minigraph -cxggs -t1 -l10k /usr/local/share/minigraph/testdata/MT.gfa /usr/local/share/minigraph/testdata/MT-chimp.fa /usr/local/share/minigraph/testdata/MT-orangA.fa > out.gfa 2> ggen.log; \
    test -s out.gfa; \
    grep -F "SN:Z:MT_human" out.gfa >/dev/null; \
    minigraph -xasm -t1 -l10k --call /usr/local/share/minigraph/testdata/MT.gfa /usr/local/share/minigraph/testdata/MT-orangA.fa > call.bed 2> call.log; \
    test -s call.bed; \
    grep -F "MT_human" call.bed >/dev/null; \
    cd /; \
    rm -rf "$tmp"

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=minigraph

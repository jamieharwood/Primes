# syntax=docker/dockerfile:1
FROM ubuntu:24.04 AS build

ARG TARGETARCH
ARG BLOOD_VERSION=0.0.30
ARG DEBIAN_FRONTEND=noninteractive

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates clang curl tar \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /opt/blood
RUN set -eu; \
    arch=$(uname -m); \
    case "${arch}" in \
      x86_64) host=linux-x86_64; sum=634709a5df3dcea0b6922ad6d48c426cfe92987f1457c4a13e678ab4915cf1ab ;; \
      aarch64) host=linux-arm64; sum=db755c912a1de54152ba1cb7bebcc0cf7266356416df4f29e650df3bae96a387 ;; \
      *) echo "unsupported architecture=${arch}" >&2; exit 1 ;; \
    esac; \
    archive="blood-${BLOOD_VERSION}-${host}.tar.gz"; \
    curl -fsSL "https://github.com/anomalyco/blood/releases/download/v${BLOOD_VERSION}/${archive}" -o "/tmp/${archive}"; \
    echo "${sum}  /tmp/${archive}" | sha256sum -c -; \
    tar -xzf "/tmp/${archive}" -C /opt/blood; \
    rm -f "/tmp/${archive}"; \
    test -x /opt/blood/blood; \
    test -s /opt/blood/std-store/sysroot.k2

ENV PATH="/opt/blood:${PATH}"
ENV BLOOD_CC=clang
# Generate code for the CPU of the machine that builds the image, like -march=native.
ENV BLOOD_CPU=native

WORKDIR /opt/app
COPY package.blood main.blood sieve.blood ./
RUN blood test --release \
    && blood check \
    && blood lint \
    && blood build --opt 3 -o /opt/app/primeblood

FROM ubuntu:24.04
COPY --from=build /opt/app/primeblood /usr/local/bin/primeblood
ENTRYPOINT ["primeblood"]

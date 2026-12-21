# syntax=docker/dockerfile:1
# 基础镜像以 digest 固定，保留可读 tag；digest 保证内容不可变。由 Dependabot 创建 PR 更新，所需检查通过后合并
FROM alpine:3.25.1@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e AS download
ARG SOPS_VERSION=3.13.3
ARG TARGETARCH
WORKDIR /tmp
# hadolint ignore=DL3018
RUN apk add --no-cache ca-certificates \
    && wget -q "https://github.com/getsops/sops/releases/download/v${SOPS_VERSION}/sops-v${SOPS_VERSION}.linux.${TARGETARCH}" \
    && wget -q -O checksums.txt "https://github.com/getsops/sops/releases/download/v${SOPS_VERSION}/sops-v${SOPS_VERSION}.checksums.txt" \
    && grep " sops-v${SOPS_VERSION}.linux.${TARGETARCH}$" checksums.txt > sops-checksum.txt \
    && sha256sum -c sops-checksum.txt \
    && cp "sops-v${SOPS_VERSION}.linux.${TARGETARCH}" /tmp/sops

FROM ubuntu:26.04@sha256:a8417def3fc37c2d8cf513fe69ef871d415a45a27847779fae461c5047710edd
COPY --chmod=755 --from=download /tmp/sops /usr/local/bin/sops

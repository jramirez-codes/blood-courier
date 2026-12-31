FROM ubuntu:24.04
RUN apt-get update -qq && apt-get install -y -qq --no-install-recommends clang lld git ca-certificates curl tar gzip libc6-dev >/dev/null
ARG BLOOD_VERSION=0.0.28
ARG BLOOD_SHA256_X86_64=6722f48ec0407017595c0539682077132385607710f1657e3766884a6483365b
ARG BLOOD_SHA256_ARM64=657610f36a2c0b04148a651f2f1308f58ef304e11f2991a4b7e0ad2207db1bce
RUN case "$(dpkg --print-architecture)" in \
      amd64) arch=x86_64; sum=${BLOOD_SHA256_X86_64} ;; \
      arm64) arch=arm64; sum=${BLOOD_SHA256_ARM64} ;; \
      *) echo "no Blood archive for this architecture" >&2; exit 1 ;; \
    esac \
 && curl -fsSL -o /tmp/b.tgz https://github.com/anomalyco/blood/releases/download/v${BLOOD_VERSION}/blood-${BLOOD_VERSION}-linux-${arch}.tar.gz \
 && echo "${sum}  /tmp/b.tgz" | sha256sum -c - && mkdir -p /opt/blood && tar -xzf /tmp/b.tgz -C /opt/blood && rm /tmp/b.tgz
ENV PATH=/opt/blood:$PATH BLOOD_TOOLCHAIN=local BLOOD_TOOLCHAIN_AUTO=0

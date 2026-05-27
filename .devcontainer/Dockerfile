FROM mcr.microsoft.com/devcontainers/go:1.26-bookworm

# install go tools (for golang.go extention)
# cgo depends on gcc
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    && rm -rf /var/lib/apt/lists/*
ENV GOPATH=/home/vscode/go
USER vscode
RUN    go install golang.org/x/tools/gopls@latest \
    && go install github.com/cweill/gotests/gotests@latest \
    && go install github.com/josharian/impl@latest \
    && go install github.com/haya14busa/goplay/cmd/goplay@latest \
    && go install github.com/go-delve/delve/cmd/dlv@latest
USER root

# install fish terminal
RUN apt-get update && apt-get install -y --no-install-recommends \
    fish \
    && rm -rf /var/lib/apt/lists/*

RUN apt-get update && apt-get install -y --no-install-recommends \
    unzip \
    && rm -rf /var/lib/apt/lists/*

ARG TARGETARCH
RUN case "${TARGETARCH}" in \
    amd64) ARCH="x86_64" ;; \
    arm64) ARCH="aarch_64" ;; \
    *) echo "unsupported arch: ${TARGETARCH}" && exit 1 ;; \
    esac && \
    curl -L -o ./protoc.zip \
    "https://github.com/protocolbuffers/protobuf/releases/download/v35.0/protoc-35.0-linux-${ARCH}.zip" && \
    unzip ./protoc.zip -d /usr/local/ && \
    rm ./protoc.zip && \
    chmod +x /usr/local/bin/protoc

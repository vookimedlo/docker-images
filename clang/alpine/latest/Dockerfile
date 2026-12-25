FROM alpine:latest

LABEL maintainer="Michal Duda <github@vookimedlo.cz>"
LABEL org.opencontainers.image.authors="Michal Duda <github@vookimedlo.cz>"
LABEL org.opencontainers.image.url="https://github.com/vookimedlo/docker-images"
LABEL org.opencontainers.image.vendor="Michal Duda"
LABEL org.opencontainers.image.title="Alpine latest CLANG image"
LABEL org.opencontainers.image.description="Provides compiler, CMake, APK packaging support, libraw and exiv2."

ARG GIT_COMMIT
LABEL org.opencontainers.image.revision="${GIT_COMMIT}"

ARG BUILD_DATE
LABEL org.opencontainers.image.created="${BUILD_DATE}"

RUN apk add --no-cache \
    clang                   \
    build-base              \
    make                    \
    cmake                   \
    git                     \
    bash                    \
    abuild                  \
    desktop-file-utils      \
    libraw                  \
    libraw-dev              \
    exiv2                   \
    exiv2-dev \
&&  echo "export CXX=clang++" >> /etc/profile \
&&  echo "export CC=clang" >> /etc/profile

# Multi-platform build for the fork image (ghcr.io/birdxs/flare).
# Builds all bundled assets (including themed favicons), then compiles the
# single binary natively on the build platform and cross-compiles per target.
FROM --platform=$BUILDPLATFORM golang:1.27.4-alpine3.24@sha256:70bd7ddea8b6cbe5d6943cde279d6b67feb10cc924fb9100d1d8757c1575b280 AS builder
ARG TARGETOS
ARG TARGETARCH
ARG FLARE_VERSION=dev
ARG FLARE_COMMIT=unknown
ARG FLARE_BUILD_DATE=unknown

WORKDIR /app
ENV CGO_ENABLED=0
ENV GOFLAGS=-buildvcs=false

RUN apk add --no-cache git upx

COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN go run build/build.go
RUN GOOS=$TARGETOS GOARCH=$TARGETARCH go build \
      -ldflags "-w -s -X 'github.com/soulteary/version-kit/v4.Version=${FLARE_VERSION}' -X 'github.com/soulteary/version-kit/v4.Commit=${FLARE_COMMIT}' -X 'github.com/soulteary/version-kit/v4.BuildDate=${FLARE_BUILD_DATE}'" \
      -o flare main.go
RUN upx -9 -o flare.minify flare && mv flare.minify flare

FROM alpine:3.24.4@sha256:f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf
ENV TZ=Asia/Shanghai
RUN apk add tzdata && \
    cp /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone && \
    rm -rf /var/cache/apk/*
COPY --from=builder /app/flare /bin/flare
EXPOSE 5005
WORKDIR /app
CMD ["flare"]

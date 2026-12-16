FROM alpine:3.21 AS certs
RUN apk --no-cache add ca-certificates

FROM gcr.io/distroless/base:latest

ARG USER_UID=10001
USER ${USER_UID}

COPY --from=certs /etc/ssl/certs/ca-certificates.crt \
  /etc/ssl/certs/ca-certificates.crt

COPY _build/otelcol-demo /otelcol/otelcol-demo

ENTRYPOINT ["/otelcol/otelcol-demo"]

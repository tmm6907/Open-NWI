# Open-NWI API — multi-stage build
# Stage 1: compile + build the SQLite database from the CSV datasets
# (NWI.csv derived from EPA Smart Location Database v3; Zip_To_CBSA.csv
#  derived from Census ZCTA-county crosswalk joined to SLD county->CBSA).
FROM golang:1.20 AS builder

WORKDIR /build
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=1 go build -o nwi .

RUN mkdir -p /data && \
    DATA_ONLY=1 NWI_FLAGS=17 DB_PATH=/data/opennwi.db INTERNAL_PORT=0 ./nwi

# Stage 2: slim runtime
FROM debian:bookworm-slim
WORKDIR /app
COPY --from=builder /build/nwi /usr/local/bin/nwi
COPY --from=builder /data/opennwi.db /data/opennwi.db
# base slim image lacks a CA bundle; copy it from the builder so outbound
# HTTPS (Census geocoder) works
COPY --from=builder /etc/ssl/certs /etc/ssl/certs
ENV INTERNAL_PORT=:8090 \
    DB_PATH=/data/opennwi.db \
    NWI_FLAGS=32768
EXPOSE 8090
CMD ["nwi"]
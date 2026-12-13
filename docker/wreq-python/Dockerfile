# Wheels of wreq-python, built from the checkout bake passes as the
# `wreq-python` context (~/.crw/src/wreq-python, our fork). Its default
# feature is abi3-py311, so one wheel serves CPython 3.11 and later.
# Copy them out with:
#   docker create --name w crw-config/wreq-python:local x && docker cp w:/wheels . && docker rm w
FROM rust:1-slim-bookworm AS build
# cmake + clang for btls-sys, the vendored BoringSSL behind wreq.
RUN apt-get update \
    && apt-get install -y --no-install-recommends python3 python3-venv cmake clang libclang-dev perl make git \
    && rm -rf /var/lib/apt/lists/*
RUN python3 -m venv /opt/maturin && /opt/maturin/bin/pip install --no-cache-dir 'maturin>=1.7,<2.0'
WORKDIR /src
COPY --from=wreq-python . .
RUN /opt/maturin/bin/maturin build --release --locked --out /wheels --features jemalloc \
    --interpreter python3 \
    && ls -l /wheels

FROM scratch
COPY --from=build /wheels /wheels

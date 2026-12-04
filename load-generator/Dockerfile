FROM python:3.12-slim-bookworm AS base

FROM base AS builder
RUN apt-get -qq update \
    && apt-get install -y --no-install-recommends g++ \
    && rm -rf /var/lib/apt/lists/*

COPY ./requirements.txt .
RUN pip install --prefix="/reqs" -r requirements.txt

FROM base
WORKDIR /usr/src/app/
COPY --from=builder /reqs /usr/local
ENV PLAYWRIGHT_BROWSERS_PATH=/opt/pw-browsers
# Playwright's bundled node driver needs libatomic.so.1, which the slim base
# lacks (the builder stage got it via g++, but only /reqs is copied here).
# Install it first, then `playwright install --with-deps` pulls chromium's deps.
RUN apt-get -qq update \
    && apt-get install -y --no-install-recommends libatomic1 \
    && playwright install --with-deps chromium \
    && rm -rf /var/lib/apt/lists/*
COPY ./locustfile.py .
ENTRYPOINT ["locust", "--skip-log-setup"]

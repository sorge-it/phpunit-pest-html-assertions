# VHS records the terminal; PHP and Composer run the demo app inside it. Composer comes from a stage of
# its own, so Dependabot updates its digest too.
FROM composer:2.11.3@sha256:7300b1d7254fa3d1db0d6b30f006f7898fc768f28db6720607cb66e59566032f AS composer

FROM ghcr.io/charmbracelet/vhs:v2.0.1@sha256:fa3ee7d3a83ff04336b62cb9071ba81ad6a8ef3f55942d15b3d3cc40252b961c

RUN apt-get update \
 && apt-get install -y --no-install-recommends php-cli php-xml php-mbstring unzip git \
 && rm -rf /var/lib/apt/lists/*

COPY --from=composer /usr/bin/composer /usr/local/bin/composer

ENTRYPOINT []

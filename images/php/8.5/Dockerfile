# syntax=docker/dockerfile:1

FROM composer:2.11.3 AS composer

FROM docker:29.10.1-cli-alpine3.24 AS docker-cli

FROM php:8.5.13-fpm-alpine3.24 AS builder

LABEL org.opencontainers.image.url="https://github.com/gustavofreze/docker-images" \
      org.opencontainers.image.title="gustavofreze/php-builder" \
      org.opencontainers.image.source="https://github.com/gustavofreze/docker-images" \
      org.opencontainers.image.vendor="gustavofreze" \
      org.opencontainers.image.authors="Gustavo Freze" \
      org.opencontainers.image.licenses="MIT" \
      org.opencontainers.image.description="PHP 8.5 Composer build toolchain for application builder stages" \
      org.opencontainers.image.documentation="https://github.com/gustavofreze/docker-images/blob/main/images/php/README.md"

RUN apk add --no-cache --upgrade brotli-libs curl libcrypto3 libcurl libssl3 libxml2 openssl zlib \
    && apk add --no-cache ca-certificates git unzip libzip \
    && apk add --no-cache --virtual .build-deps ${PHPIZE_DEPS} linux-headers libzip-dev \
    && docker-php-ext-install -j"$(nproc)" bcmath pdo_mysql zip \
    && apk del .build-deps \
    && mv "${PHP_INI_DIR}/php.ini-production" "${PHP_INI_DIR}/php.ini"

COPY --from=composer /usr/bin/composer /usr/local/bin/composer

ENV COMPOSER_ALLOW_SUPERUSER=1 \
    COMPOSER_HOME=/composer

WORKDIR /var/www/html

RUN install -d -o www-data -g www-data /composer \
    && chown www-data:www-data /var/www/html \
    && git config --system --add safe.directory /var/www/html

USER 82

CMD ["php", "-a"]

FROM builder AS cli

LABEL org.opencontainers.image.title="gustavofreze/php-cli" \
      org.opencontainers.image.description="PHP 8.5 CLI tooling image: Composer, Xdebug coverage, CodeSniffer, Mess Detector, docker CLI"

ARG PHPMD_VERSION=2.15.0
ARG PHPCS_VERSION=4.0.4
ARG XDEBUG_VERSION=3.5.3
ARG PHPMD_SHA256=6a28ef55de0c753b070d1d1580bb08a0d146016f89f0eddcef60ac4fc1083544
ARG PHPCS_SHA256=4b010cd21d8bc8a17e2504792e3c77ef8259126f24caf7eafe7eddef1fa871e9
ARG PHPCBF_SHA256=0b3b8c5571543e94452f6edec0d7e924b287a64c13b73d8dcf3d25f0ee004948
ARG XDEBUG_SHA256=f073de91bea046106abf4d6071c963ea71e58571df6ce58948ceca89d121cb2d

# hadolint ignore=DL3002
USER 0

COPY --from=docker-cli /usr/local/bin/docker /usr/local/bin/docker

RUN apk add --no-cache bash curl \
    && apk add --no-cache --virtual .build-deps ${PHPIZE_DEPS} linux-headers \
    && curl -fsSL --retry 3 -o /tmp/xdebug.tgz "https://pecl.php.net/get/xdebug-${XDEBUG_VERSION}.tgz" \
    && printf '%s  /tmp/xdebug.tgz\n' "${XDEBUG_SHA256}" > /tmp/xdebug.sha256 \
    && sha256sum -c /tmp/xdebug.sha256 \
    && pecl install /tmp/xdebug.tgz \
    && docker-php-ext-enable xdebug \
    && apk del .build-deps \
    && rm -rf /tmp/pear /tmp/xdebug.tgz /tmp/xdebug.sha256

RUN curl -fsSL --retry 3 -o /tmp/phpcs.phar "https://github.com/PHPCSStandards/PHP_CodeSniffer/releases/download/${PHPCS_VERSION}/phpcs.phar" \
    && curl -fsSL --retry 3 -o /tmp/phpcbf.phar "https://github.com/PHPCSStandards/PHP_CodeSniffer/releases/download/${PHPCS_VERSION}/phpcbf.phar" \
    && curl -fsSL --retry 3 -o /tmp/phpmd.phar "https://github.com/phpmd/phpmd/releases/download/${PHPMD_VERSION}/phpmd.phar" \
    && printf '%s  /tmp/phpcs.phar\n%s  /tmp/phpcbf.phar\n%s  /tmp/phpmd.phar\n' \
        "${PHPCS_SHA256}" "${PHPCBF_SHA256}" "${PHPMD_SHA256}" > /tmp/tools.sha256 \
    && sha256sum -c /tmp/tools.sha256 \
    && install -m 0755 /tmp/phpcs.phar /usr/local/bin/phpcs \
    && install -m 0755 /tmp/phpcbf.phar /usr/local/bin/phpcbf \
    && install -m 0644 /tmp/phpmd.phar /usr/local/lib/phpmd.phar \
    && rm -f /tmp/phpcs.phar /tmp/phpcbf.phar /tmp/phpmd.phar /tmp/tools.sha256

COPY --chmod=755 bin/phpmd /usr/local/bin/phpmd

COPY conf/xdebug.ini ${PHP_INI_DIR}/conf.d/zz-gustavofreze-30-xdebug.ini
COPY conf/cli.ini ${PHP_INI_DIR}/conf.d/zz-gustavofreze-90-cli.ini

FROM php:8.5.13-fpm-alpine3.24 AS runtime

LABEL org.opencontainers.image.url="https://github.com/gustavofreze/docker-images" \
      org.opencontainers.image.title="gustavofreze/php" \
      org.opencontainers.image.source="https://github.com/gustavofreze/docker-images" \
      org.opencontainers.image.vendor="gustavofreze" \
      org.opencontainers.image.authors="Gustavo Freze" \
      org.opencontainers.image.licenses="MIT" \
      org.opencontainers.image.description="Hardened non-root PHP 8.5 FPM production runtime" \
      org.opencontainers.image.documentation="https://github.com/gustavofreze/docker-images/blob/main/images/php/README.md"

RUN apk add --no-cache --upgrade brotli-libs curl libcrypto3 libcurl libssl3 libxml2 openssl zlib \
    && apk add --no-cache ca-certificates libzip \
    && apk add --no-cache --virtual .build-deps ${PHPIZE_DEPS} linux-headers libzip-dev \
    && docker-php-ext-install -j"$(nproc)" bcmath pdo_mysql zip \
    && apk del .build-deps \
    && mv "${PHP_INI_DIR}/php.ini-production" "${PHP_INI_DIR}/php.ini" \
    && rm -f "${PHP_INI_DIR}/php.ini-development"

COPY conf/hardening.ini ${PHP_INI_DIR}/conf.d/zz-gustavofreze-10-hardening.ini
COPY conf/opcache.prod.ini ${PHP_INI_DIR}/conf.d/zz-gustavofreze-20-opcache.ini
COPY conf/fpm-shutdown.conf /usr/local/etc/php-fpm.d/zz-gustavofreze-shutdown.conf
COPY --chmod=755 bin/php-fpm-healthcheck /usr/local/bin/php-fpm-healthcheck

WORKDIR /var/www/html

RUN chown www-data:www-data /var/www/html

USER 82

HEALTHCHECK --interval=15s --timeout=5s --start-period=10s --retries=3 \
    CMD ["php-fpm-healthcheck"]

CMD ["php-fpm"]

FROM runtime AS development

LABEL org.opencontainers.image.title="gustavofreze/php-development" \
      org.opencontainers.image.description="PHP 8.5 FPM development runtime: runtime plus Xdebug, Composer, bash, and git"

ARG XDEBUG_VERSION=3.5.3
ARG XDEBUG_SHA256=f073de91bea046106abf4d6071c963ea71e58571df6ce58948ceca89d121cb2d

USER 0

COPY conf/opcache.dev.ini ${PHP_INI_DIR}/conf.d/zz-gustavofreze-20-opcache.ini
COPY conf/xdebug.ini ${PHP_INI_DIR}/conf.d/zz-gustavofreze-30-xdebug.ini
COPY conf/development.ini ${PHP_INI_DIR}/conf.d/zz-gustavofreze-90-development.ini
COPY conf/fpm-development.conf /usr/local/etc/php-fpm.d/zz-gustavofreze-development.conf

RUN apk add --no-cache bash git unzip libzip \
    && apk add --no-cache --virtual .build-deps ${PHPIZE_DEPS} curl linux-headers \
    && curl -fsSL --retry 3 -o /tmp/xdebug.tgz "https://pecl.php.net/get/xdebug-${XDEBUG_VERSION}.tgz" \
    && printf '%s  /tmp/xdebug.tgz\n' "${XDEBUG_SHA256}" > /tmp/xdebug.sha256 \
    && sha256sum -c /tmp/xdebug.sha256 \
    && pecl install /tmp/xdebug.tgz \
    && docker-php-ext-enable xdebug \
    && apk del .build-deps \
    && rm -rf /tmp/pear /tmp/xdebug.tgz /tmp/xdebug.sha256

COPY --from=composer /usr/bin/composer /usr/local/bin/composer

ENV COMPOSER_ALLOW_SUPERUSER=1 \
    COMPOSER_HOME=/composer

RUN install -d -o www-data -g www-data /composer \
    && git config --system --add safe.directory /var/www/html

USER 82

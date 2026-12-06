FROM phpdockerio/php:8.6-fpm

LABEL org.opencontainers.image.source="https://github.com/bitrixdock/bitrixdock"

RUN apt-get update \
    && apt-get -y --no-install-recommends install \
    php8.6-dev \
    php8.6-gd \
    php8.6-imagick \
    php8.6-interbase \
    php8.6-intl \
    php8.6-mcrypt \
    php8.6-memcache \
    php8.6-memcached \
    php8.6-mysql \
    php8.6-soap \
    php8.6-zip \
    && apt-get clean && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* /usr/share/doc/*

COPY ./php.ini /etc/php/8.6/fpm/conf.d/90-php.ini
COPY ./php.ini /etc/php/8.6/cli/conf.d/90-php.ini
COPY ./zz-custom.conf /etc/php/8.6/fpm/pool.d/zz-custom.conf

RUN usermod -u 2000 ubuntu
RUN usermod -u 1000 www-data

RUN echo "www-data" > /etc/cron.deny && chmod 644 /etc/cron.deny

WORKDIR "/var/www/bitrix"

# php-fpm готов, когда принимает соединения на порту 9000
HEALTHCHECK --interval=30s --timeout=10s --retries=10 --start-period=10s \
    CMD php -r 'exit(@fsockopen("127.0.0.1", 9000) ? 0 : 1);'

EXPOSE 9000

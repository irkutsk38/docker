FROM ubuntu:20.04

ENV DEBIAN_FRONTEND=noninteractive


RUN apt-get update && apt-get install -y \
    nginx \
    php-fpm \
    php-mysql \
    php-cli \
    php-mbstring \
    php-xml \
    php-curl \
    unzip \
    curl \
    git


RUN curl -sS https://getcomposer.org/installer | php && mv composer.phar /usr/local/bin/composer


WORKDIR /var/www


COPY docker/app/nginx.conf /etc/nginx/sites-available/default


RUN chown -R www-data:www-data /var/www


EXPOSE 80


RUN mkdir -p /run/php


CMD php-fpm7.4 -D && nginx -g "daemon off;"
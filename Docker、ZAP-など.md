Dockerfile-local
```
ARG TAG
FROM ${REGISTRY:-ghcr.io}/${IMAGE_NAME:-ec-cube/ec-cube2-php}:${TAG:-8.1-apache}
ARG XDEBUG
RUN apt update
RUN apt -y install inetutils-ping
RUN apt -y install telnet
RUN pecl install ${XDEBUG:-xdebug}
RUN docker-php-ext-enable xdebug
RUN composer require --ignore-platform-reqs phpstan/phpstan
RUN apt -y install iproute2
```
```
$ export TAG=7.4-apache
$ export REGISTRY=local
$ export XDEBUG=xdebug-3.1.5
$ export COMPOSE_FILE=docker-compose.yml:docker-compose.pgsql.yml:docker-compose.dev.yml:docker-compose.owaspzap.yml:docker-compose.owaspzap.daemon.yml
$ docker build -f Dockerfile-local -t local/ec-cube/ec-cube2-php:${TAG} --pull --build-arg TAG=${TAG} --build-arg XDEBUG=${XDEBUG} .
$ docker-compose up -d --build
$ docker-compose -f docker-compose.yml -f docker-compose.dev.yml -f docker-compose.owaspzap.yml up -d zap
$ docker-compose exec ec-cube composer require ec-cube2/cli:* symfony/console:* symfony/yaml:* --ignore-platform-req=php
$ docker ps
```
- コンテナ zap の STATUS が `(healthy)` となるのを待つ。
- ZAP の WEB コンソールを操作する。
  - セッションを開始する。
  - プロテクトモードに設定する。(このケースで必要か知らんけど。)
  - [API を開放する。](https://github.com/EC-CUBE/ec-cube/tree/4.1/zap/selenium/ci/TypeScript#owasp-zap-%E3%82%92-gui-%E3%83%A2%E3%83%BC%E3%83%89%E3%81%A7%E8%B5%B7%E5%8B%95%E3%81%99%E3%82%8B)
```
$ yarn install
$ yarn playwright install
$ HTTPS_PROXY=127.0.0.1:8090 HTTP_PROXY=127.0.0.1:8090 yarn test:e2e e2e-tests
```
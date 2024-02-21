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
- コンテナ zap-1 が STATUS が `(healthy)` となるのを待つ。
- ZAP の WEB コンソールから、セッションを開始する。
  - プロテクトモードに設定する。(このケースで必要か知らんけど。)
```
$ HTTPS_PROXY=127.0.0.1:8090 HTTP_PROXY=127.0.0.1:8090 yarn test:e2e e2e-tests
```
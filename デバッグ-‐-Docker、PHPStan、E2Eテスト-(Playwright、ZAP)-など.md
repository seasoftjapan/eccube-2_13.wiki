# セットアップ
Dockerfile-local を作成する。[公式リポジトリ](https://github.com/ec-cube/ec-cube2/pkgs/container/ec-cube2-php) をベースにデバッグに都合が良いよう手を加える。
```
ARG TAG
FROM ${REGISTRY:-ghcr.io}/${IMAGE_NAME:-ec-cube/ec-cube2-php}:${TAG:-8.1-apache}

RUN apt update
RUN apt -y install inetutils-ping telnet
ARG XDEBUG
RUN pecl install ${XDEBUG:-xdebug}
RUN docker-php-ext-enable xdebug
RUN apt -y install iproute2
```

php.ini を作成する。
```
; Xdebug 3 向けの設定
;xdebug.mode = debug
xdebug.mode = coverage
;xdebug.start_with_request = yes
xdebug.client_host = host.docker.internal
```

docker-compose.debug.yml を作成する。
```
version: '3'

services:
  ec-cube:
    volumes:
      - type: bind
        source: "./php.ini"
        target: "/usr/local/etc/php/conf.d/zz-composer.php.ini"
```

## PHP 7.4
```
$ export TAG=7.4-apache
$ export REGISTRY=local
$ export XDEBUG=xdebug-3.1.5
$ export COMPOSE_FILE=docker-compose.yml:docker-compose.pgsql.yml:docker-compose.dev.yml:docker-compose.owaspzap.yml:docker-compose.debug.yml
$ docker build -f Dockerfile-local -t local/ec-cube/ec-cube2-php:${TAG} --pull --build-arg TAG=${TAG} --build-arg XDEBUG=${XDEBUG} .
$ docker-compose up -d --build
$ docker-compose exec ec-cube composer require --ignore-platform-req=php phpstan/phpstan:* ec-cube2/cli symfony/console:* symfony/yaml:*
$ docker-compose ps
```

## PHP 8.1
```
$ export TAG=7.4-apache
$ export REGISTRY=local
$ export XDEBUG=xdebug-3.1.5
$ export COMPOSE_FILE=docker-compose.yml:docker-compose.pgsql.yml:docker-compose.dev.yml:docker-compose.owaspzap.yml:docker-compose.debug.yml
$ docker build -f Dockerfile-local -t local/ec-cube/ec-cube2-php:${TAG} --pull --build-arg TAG=${TAG} --build-arg XDEBUG=${XDEBUG} .
$ docker-compose up -d --build
$ docker-compose exec ec-cube composer require --ignore-platform-req=php phpstan/phpstan:* ec-cube2/cli symfony/console:* symfony/yaml:*
$ docker-compose ps
```
- コンテナ zap の STATUS が `(healthy)` となるのを待つ。
- [ZAP の WEB コンソール](http://localhost:8081/zap/)を操作する。
  - セッションを開始する。
  - プロテクトモードに設定する。(このケースで必要か知らんけど。)
  - [API を開放する。](https://github.com/EC-CUBE/ec-cube/tree/4.1/zap/selenium/ci/TypeScript#owasp-zap-%E3%82%92-gui-%E3%83%A2%E3%83%BC%E3%83%89%E3%81%A7%E8%B5%B7%E5%8B%95%E3%81%99%E3%82%8B)

Playwright をインストールする。(Docker ではなく) ローカルで実行する前提。
```
$ yarn install
$ yarn playwright install
```

# テスト実行

## PHPStan
```
$ docker-compose exec ec-cube data/vendor/bin/phpstan --memory-limit=512M analyse data/
```

## PHPUnit
```
$ docker-compose exec ec-cube data/vendor/bin/phpunit
```

## E2E テスト (Playwright)
```
$ HTTPS_PROXY=127.0.0.1:8090 HTTP_PROXY=127.0.0.1:8090 yarn test:e2e --workers=1 e2e-tests
```
- `test:e2e` は、[package.json](https://github.com/EC-CUBE/ec-cube2/blob/master/package.json) に定義されている。
- `e2e-tests` は、[ディレクトリ](https://github.com/EC-CUBE/ec-cube2/tree/master/e2e-tests)を指す。特定のファイルを指定することも可能。
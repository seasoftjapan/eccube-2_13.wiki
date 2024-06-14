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
      # /home/nob/htdocs/ec217/docker-compose.yml の定義を無効化する。
      - type: bind
        source: "./data/vendor"
        target: "/var/www/app/data/vendor"
```

## PHP 7.4
```
$ export TAG=7.4-apache
$ export REGISTRY=local
$ export XDEBUG=xdebug-3.1.5
## PostgreSQL の場合
$ export COMPOSE_FILE=docker-compose.yml:docker-compose.pgsql.yml:docker-compose.dev.yml:docker-compose.owaspzap.yml:docker-compose.debug.yml
## MySQL の場合 (未検証)
$ export COMPOSE_FILE=docker-compose.yml:docker-compose.mysql.yml:docker-compose.dev.yml:docker-compose.owaspzap.yml:docker-compose.debug.yml
$ docker build -f Dockerfile-local -t local/ec-cube/ec-cube2-php:${TAG} --pull --build-arg TAG=${TAG} --build-arg XDEBUG=${XDEBUG} .
$ docker-compose up -d --build
$ sudo rm -rf data/vendor/
$ git restore composer.json composer.lock yarn.lock
$ docker-compose exec ec-cube composer require --dev --ignore-platform-req=php --with-all-dependencies phpstan/phpstan:* ec-cube2/cli symfony/console:* symfony/yaml:*
$ docker-compose exec -T ec-cube php -ddisplay_errors=1 data/vendor/bin/eccube eccube:fixtures:generate --products=5 --customers=1 --orders=5
## PostgreSQL の場合
$ docker-compose exec postgres psql --user=eccube_db_user eccube_db -c "UPDATE dtb_customer SET email = 'zap_user@example.com' WHERE customer_id = (SELECT MAX(customer_id) FROM dtb_customer WHERE status = 2 AND del_flg = 0);"
## MySQL の場合 (未検証)
$ docker-compose exec mysql mysql --user=eccube_db_user --password=password eccube_db -e "UPDATE dtb_customer SET email = 'zap_user@example.com' WHERE customer_id = (SELECT customer_id FROM (SELECT MAX(customer_id) FROM dtb_customer WHERE status = 2 AND del_flg = 0) AS A);"
$ yarn install
$ docker-compose ps
```

https://github.com/EC-CUBE/ec-cube2/pull/886 をベースに整理中
```
$ export TAG=8.1-apache
$ export REGISTRY=local
$ export -n XDEBUG
$ export COMPOSE_FILE=docker-compose.yml:docker-compose.pgsql.yml:docker-compose.dev.yml:docker-compose.debug.yml

$ docker build -f Dockerfile-local -t local/ec-cube/ec-cube2-php:${TAG} --pull --build-arg TAG=${TAG} --build-arg XDEBUG=${XDEBUG} .
$ docker compose down
$ docker compose up -d --wait --build --remove-orphans

$ sudo rm -rf data/vendor/
$ git restore composer.json composer.lock yarn.lock

$ docker compose exec -T ec-cube composer install
$ docker compose exec -T ec-cube composer require ec-cube2/cli "dev-master@dev" -W
$ docker compose exec -T ec-cube composer update 'symfony/*' -W

# ダミーデータ生成
$ docker compose exec -T -e DBSERVER=postgres ec-cube ./eccube_install.sh pgsql
$ docker compose exec -T postgres psql --user=eccube_db_user eccube_db -c "DELETE FROM dtb_customer"
$ docker compose exec -T ec-cube php -ddisplay_errors=1 data/vendor/bin/eccube eccube:fixtures:generate --products=5 --customers=1 --orders=5
$ docker compose exec -T postgres psql --user=eccube_db_user eccube_db -c "UPDATE dtb_customer SET email = 'zap_user@example.com' WHERE NOT EXISTS (SELECT * FROM dtb_customer WHERE email = 'zap_user@example.com' AND status = 2 AND del_flg = 0) AND customer_id = (SELECT MAX(customer_id) FROM dtb_customer WHERE status = 2 AND del_flg = 0);"
# 主に後日実行用途
$ docker compose exec -T postgres psql --user=eccube_db_user eccube_db -c "UPDATE dtb_order SET create_date = create_date + (SELECT CURRENT_TIMESTAMP - MAX(create_date) FROM dtb_order);"

# playwright をインストール
$ yarn install
$ yarn run playwright install --with-deps chromium
$ yarn playwright install-deps chromium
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

ダミーデータを生成する。[不具合でできない。](https://xoops.ec-cube.net/modules/newbb/viewtopic.php?viewmode=thread&topic_id=28070&forum=4&post_id=111890#forumpost111890)

## PHP 8.1
```
$ export TAG=8.1-apache
$ export REGISTRY=local
$ export -n XDEBUG
以下は PHP 7.4 と同じ。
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

### ZAPを使わない。インストーラーは対象外
```
$ yarn test:e2e --workers=1 --timeout=45000 e2e-tests/test/admin e2e-tests/test/front_guest e2e-tests/test/front_login
```
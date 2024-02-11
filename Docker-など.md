```
$ export TAG=7.4-apache
$ docker build -f Dockerfile-local -t local/ec-cube/ec-cube2-php:${TAG} --pull --build-arg TAG=${TAG} .
$ export COMPOSE_FILE=docker-compose.yml:docker-compose.pgsql.yml:docker-compose.dev.yml:docker-compose.owaspzap.yml:docker-compose.owaspzap.daemon.yml
$ export REGISTRY=local
$ export XDEBUG=xdebug-3.1.5
$ docker build -f Dockerfile-local -t local/ec-cube/ec-cube2-php:${TAG} --pull --build-arg TAG=${TAG} --build-arg XDEBUG=${XDEBUG} .
$ docker-compose up -d --build
$ docker-compose -f docker-compose.yml -f docker-compose.dev.yml -f docker-compose.owaspzap.yml up -d zap
```

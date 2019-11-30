When you working with docker image, it is a vital part of your build that reduce size of your docker image, this can be achieve by few ways. first and for most important is reduce layers.
In your Dockerfile, each RUN command create a new layer, e.g.
```
FROM debian:stable

WORKDIR /var/www

RUN apt-get update
RUN apt-get -y --no-install-recommends install curl
RUN apt-get -y --no-install-recommends install ca-certificates

RUN curl https://raw.githubusercontent.com/gadiener/docker-images-size-benchmark/master/main.go -o main.go

RUN apt-get purge -y curl
RUN apt-get purge -y ca-certificates
RUN apt-get autoremove -y
RUN apt-get clean
```
 
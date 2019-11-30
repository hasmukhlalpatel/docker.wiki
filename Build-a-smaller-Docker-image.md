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
Once you image is built, you can view all the layers created with following command
```
docker history <image name>
```
or 
```
docker images <image> --format "{{.Repository}}:{{.Tag}} {{.Size}}"
```

This command shows the different layers and their sizes. 
By adding layers, it keeps all the changes between RUN commands or each statements it increase size of your docker image.

Good practice is, to combine all the commands/ statements in a single command by adding / end of each line in the Dockerfile will be consider as single layer at build time.  
```
FROM debian:stable

WORKDIR /var/www

RUN apt-get update && \
    apt-get -y --no-install-recommends install curl \
        ca-certificates && \
    curl https://raw.githubusercontent.com/gadiener/docker-images-size-benchmark/master/main.go -o main.go && \
    apt-get purge -y curl \
        ca-certificates && \
    apt-get autoremove -y && \
    apt-get clean
```
Once you image is built, you can view all the layers created with following command
```
docker history <image name>
```
This command shows less layers then previous build. 

```
apt-get autoremove -y && \
    apt-get clean
```

As you can see the last both commands used to clean unnecessary files,   It’s very important to delete temporary files that do not serve the purpose of the image, such as the package manager’s cache. These files increase the size of the final image without giving any advantage.

In Alpine OS, you can use apk --no-cache add <package> when installing a package to bypass the use of the cache.

**Command docker build --squash -t <image name> **
This command allows you to merge the new layers into one layer during the build time.
**Use .dockerignore file**
.dockerignore file has a syntax like the .gitignore file used by the Git tool.
```
bin
vs
.env
.git
.cache
*.md
```

**use COPY . /var/www**
to copy specific file inot an image

**Use the multi-stage builds feature**

**Choose the right base image**
-Alpine-based image are very small because they built around musl, libc and busybox. This makes it smaller and more resource efficient than traditional GNU/Linux distributions. smallest size is around 5MB.
-Debian and CentOS are based on glibc. these image are abound 100MB+

These two libraries should implement the same interface with the kernel but they have different goals:
-glibc is the most common and faster;
-musl uses less space and is written with a focus on security.


build Dotnet image
https://github.com/dotnet/dotnet-docker/tree/master/samples/dotnetapp
https://github.com/dotnet/dotnet-docker/blob/master/samples/dotnetapp/dotnet-docker-selfcontained.md

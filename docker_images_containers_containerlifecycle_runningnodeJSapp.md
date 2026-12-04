# Docker Practical Labs --- Assignment Solutions

**Environment:** Kali Linux\
**Topic:** Docker Images, Containers, Container Lifecycle, and Running a
Node.js Application

------------------------------------------------------------------------

## Lab Setup --- Docker Verification

Docker installation was verified using the following commands:

``` bash
docker --version
docker info
```

The installed Docker version was displayed by the first command.
Detailed information about the Docker Engine, storage driver, runtime,
images, and containers was displayed by the second command.

> The installation instructions supplied in the original lab were
> intended for Ubuntu. Since Kali Linux is being used, the installation
> procedure appropriate for the installed distribution should be
> followed.

------------------------------------------------------------------------

## Lab 1 --- Pulling and Inspecting an Image

### 1.1 Nginx image download

The Nginx image was downloaded from Docker Hub using:

``` bash
docker pull nginx:latest
```

During the download, the image layers were displayed separately. Each
layer was downloaded and extracted as required.

### 1.2 Local image listing

The downloaded image was verified using:

``` bash
docker images
```

The repository name, tag, image ID, creation date, and image size were
displayed.

### 1.3 Image inspection

Detailed image metadata was inspected using:

``` bash
docker image inspect nginx:latest
```

The `RootFS` section was examined to identify the SHA256 digests
associated with the image layers.

The layer information was also displayed directly using:

``` bash
docker image inspect --format='{{json .RootFS.Layers}}' nginx:latest
```

### 1.4 Image history

The image history was viewed using:

``` bash
docker image history nginx:latest
```

The recorded image history entries, commands, and associated sizes were
displayed.

**Result:** The Nginx image was downloaded and inspected. Its metadata,
layer information, and build history were examined.

------------------------------------------------------------------------

## Lab 2 --- Running the First Container

### 2.1 Running Nginx in the foreground

The Nginx container was started in the foreground using:

``` bash
docker run nginx
```

The container output was displayed in the terminal. The container was
stopped by pressing `Ctrl+C`.

### 2.2 Running Nginx in detached mode

A container named `my-nginx` was created and started in detached mode
using:

``` bash
docker run -d --name my-nginx -p 8080:80 nginx
```

The following options were used:

-   `-d` was used to run the container in the background.
-   `--name my-nginx` was used to assign a name to the container.
-   `-p 8080:80` was used to map host port `8080` to container port
    `80`.
-   The `nginx` image was used to create the container.

### 2.3 Testing the web server

The Nginx server was tested using:

``` bash
curl http://localhost:8080
```

The default Nginx welcome page was expected to be returned. The same
result could also be viewed by opening `http://localhost:8080` in a
browser.

### 2.4 Checking running containers

The running container was verified using:

``` bash
docker ps
```

The container ID, image, command, status, and port mapping were
displayed.

**Result:** The Nginx container was started in detached mode and its web
server was accessed through host port `8080`.

------------------------------------------------------------------------

## Lab 3 --- Executing Commands Inside a Running Container

An interactive Bash shell was opened inside the running Nginx container
using:

``` bash
docker exec -it my-nginx bash
```

The following commands were executed inside the container:

``` bash
whoami
hostname
cat /etc/os-release
ls /etc/nginx/
cat /etc/nginx/nginx.conf
ls /usr/share/nginx/html/
cat /usr/share/nginx/html/index.html
```

The current user, container hostname, operating-system information,
Nginx configuration files, and default web page were examined.

The running processes were checked using:

``` bash
ps aux
```

Only the processes visible within the container's process namespace were
displayed. The host's complete process list was not exposed inside the
container.

The interactive shell was exited using:

``` bash
exit
```

The container continued running after the shell was exited.

**Result:** The Nginx container was accessed through an interactive
shell, and its filesystem, configuration, and running processes were
examined.

------------------------------------------------------------------------

## Lab 4 --- Viewing Container Logs and Inspecting Details

### 4.1 Viewing container logs

The container logs were displayed using:

``` bash
docker logs my-nginx
```

The logs were followed continuously using:

``` bash
docker logs -f my-nginx
```

The live log display was stopped by pressing `Ctrl+C`. The container
itself was not stopped by this action.

### 4.2 Inspecting container information

Detailed container information was retrieved using:

``` bash
docker inspect my-nginx
```

The following fields were examined:

-   `State` was checked to identify the container's current status.
-   `Config.Image` was checked to identify the image used to create the
    container.
-   `NetworkSettings.IPAddress` was checked to identify the container's
    internal IP address, if assigned.
-   `Mounts` was checked to identify attached volumes or bind mounts.

Individual values could also be displayed using:

``` bash
docker inspect --format='{{.State.Status}}' my-nginx
docker inspect --format='{{.Config.Image}}' my-nginx
docker inspect --format='{{.NetworkSettings.IPAddress}}' my-nginx
```

**Result:** The container logs and detailed runtime configuration were
examined.

------------------------------------------------------------------------

## Lab 5 --- Practising the Container Lifecycle

### 5.1 Stopping the container

The Nginx container was stopped using:

``` bash
docker stop my-nginx
```

The container was then checked using:

``` bash
docker ps
docker ps -a
```

The stopped container was omitted from `docker ps` but remained visible
in `docker ps -a`.

### 5.2 Starting an existing container

The stopped container was started again using:

``` bash
docker start my-nginx
docker ps
```

Its running status was verified.

### 5.3 Creating a container without starting it

A new container named `test-nginx` was created using:

``` bash
docker create --name test-nginx -p 9090:80 nginx
```

Its created status was verified using:

``` bash
docker ps -a
```

The container was then started using:

``` bash
docker start test-nginx
docker ps
```

The Nginx service was tested through the mapped host port:

``` bash
curl http://localhost:9090
```

### 5.4 Stopping and removing containers

Both containers were stopped and removed using:

``` bash
docker stop my-nginx test-nginx
docker rm my-nginx test-nginx
```

Their removal was verified using:

``` bash
docker ps -a
```

### 5.5 Removing the image

The Nginx image was removed using:

``` bash
docker rmi nginx:latest
```

An image cannot normally be removed while it is still referenced by an
existing container. Therefore, dependent containers were removed before
the image-removal operation was performed.

**Result:** Container creation, starting, stopping, and removal were
practised. The difference between `docker run`, `docker create`, and
`docker start` was observed.

------------------------------------------------------------------------

## Lab 6 --- Docker Cleanup Commands

### 6.1 Removing stopped containers

Stopped containers were removed using:

``` bash
docker container prune
```

### 6.2 Removing unused images

Dangling images were removed using:

``` bash
docker image prune
```

### 6.3 Removing unused Docker resources

Unused containers, networks, dangling images, and build cache were
removed using:

``` bash
docker system prune
```

The confirmation prompt was reviewed before the cleanup operation was
approved.

### 6.4 Checking Docker disk usage

Docker disk usage was displayed using:

``` bash
docker system df
```

The disk space consumed by images, containers, volumes, and build cache
was reported.

**Result:** Docker cleanup operations were examined, and disk usage was
checked.

------------------------------------------------------------------------

# Assignment 11 --- Running a Node.js Application in a Container

## Objective

A simple Node.js HTTP server was run inside a Docker container by using
the official `node:20-alpine` image. The application was executed
without creating a Dockerfile.

## Step 1 --- Creating the application file

A project directory was created on the host machine:

``` bash
mkdir -p ~/node-docker-app
cd ~/node-docker-app
```

A file named `app.js` was created with the following code:

``` javascript
const http = require('http');

const PORT = 3000;

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end(`Hello from Node.js inside Docker!\nHostname: ${require('os').hostname()}\n`);
});

server.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

An HTTP server was configured to listen on port `3000`. When a request
was received, a plain-text response containing a greeting and the
hostname was returned.

## Step 2 --- Running the application inside a Node.js container

The following command was executed from the project directory:

``` bash
docker run -it --rm \
  --name node-app \
  -p 3000:3000 \
  -v "$(pwd):/app" \
  -w /app \
  node:20-alpine \
  node app.js
```

The following options were used:

  -----------------------------------------------------------------------
  Option                              Purpose
  ----------------------------------- -----------------------------------
  `-it`                               An interactive terminal was
                                      attached to the container.

  `--rm`                              The container was configured to be
                                      removed automatically after it
                                      exited.

  `--name node-app`                   The container was assigned the name
                                      `node-app`.

  `-p 3000:3000`                      Host port `3000` was mapped to
                                      container port `3000`.

  `-v "$(pwd):/app"`                  The current host directory was
                                      mounted inside the container at
                                      `/app`.

  `-w /app`                           `/app` was set as the container's
                                      working directory.

  `node:20-alpine`                    The official Node.js 20
                                      Alpine-based image was selected.

  `node app.js`                       The application was executed using
                                      Node.js.
  -----------------------------------------------------------------------

The application file was accessed from the host through a bind mount.
Therefore, a separate copy of `app.js` was not required inside the
image.

The terminal remained attached while the server was running.

## Step 3 --- Testing the Node.js application

A second terminal was opened on the host machine. The server was tested
using:

``` bash
curl http://localhost:3000
```

The following response was expected:

``` text
Hello from Node.js inside Docker!
Hostname: <container-hostname>
```

The hostname value was expected to vary depending on the container.

The application could also be accessed through:

``` text
http://localhost:3000
```

## Step 4 --- Verifying container execution

The running container was checked using:

``` bash
docker ps
```

The `node-app` container was expected to appear in the list.

An interactive shell was opened inside the running container using:

``` bash
docker exec -it node-app sh
```

The following commands were executed:

``` sh
node --version
cat /etc/os-release
ls /app
hostname
```

The Node.js version, Alpine Linux information, mounted application
files, and container hostname were examined.

The shell was exited using:

``` sh
exit
```

The main Node.js server continued running because only the additional
interactive shell was exited.

## Step 5 --- Stopping the application

The first terminal, where the Node.js server was running, was selected.
The server was stopped by pressing `Ctrl+C`.

Since the container had been started with the `--rm` option, it was
automatically removed after the main process exited.

The removal was verified using:

``` bash
docker ps -a
```

The `node-app` container was expected to be absent from the container
list.

**Result:** A Node.js HTTP server was executed inside a Docker container
without a Dockerfile. The application was accessed through port mapping,
and the host directory was made available inside the container through a
bind mount.

------------------------------------------------------------------------

# Assignment Checklist --- Answers

## 1. What is the difference between `docker run` and `docker start`?

The `docker run` command is used to create a new container from an image
and start it. The `docker start` command is used to start a container
that has already been created but is currently stopped.

Therefore, a new container is created when `docker run` is executed,
whereas an existing container is restarted when `docker start` is
executed.

## 2. What does the `-v` flag do in the given command?

The `-v` flag is used to mount a host directory or Docker volume inside
a container.

In the given command:

``` bash
-v "$(pwd):/app"
```

The current working directory on the host is mounted at `/app` inside
the container. As a result, the `app.js` file stored on the host can be
accessed by the Node.js process inside the container.

## 3. What does `-w /app` do?

The `-w /app` option is used to set `/app` as the working directory
inside the container.

Consequently, the command `node app.js` is executed from `/app`, and the
application file can be located without specifying its full path.

## 4. Why is `node:20-alpine` smaller than `node:20`?

The `node:20-alpine` image is based on Alpine Linux, which is a
lightweight Linux distribution. Fewer base operating-system components
are included compared with the standard `node:20` image.

As a result, the Alpine-based image is generally smaller and requires
less storage and download bandwidth. However, compatibility requirements
for some native packages should also be considered because Alpine uses
`musl` rather than the commonly used `glibc`.

## 5. What happens to the container when `Ctrl+C` is pressed, and why?

When `Ctrl+C` is pressed in the terminal attached to the Node.js server,
an interrupt signal is sent to the foreground process. The Node.js
server is therefore stopped.

Since the container was created with the `--rm` option, the container is
automatically removed after its main process exits. If `--rm` had not
been specified, the stopped container would normally have remained
available until it was manually removed.

## 6. What does the hostname in the `curl` response represent?

The hostname is returned by the `os.hostname()` function inside the
Node.js application.

In this exercise, the hostname represents the hostname visible from
inside the container. By default, Docker assigns a hostname based on the
container ID. Therefore, the returned hostname provides an indication
that the application is running inside the container's environment.

------------------------------------------------------------------------

# Quick Reference Card

## Image Commands

  Command                        Description
  ------------------------------ --------------------------------------
  `docker pull IMAGE`            An image is downloaded.
  `docker images`                Locally available images are listed.
  `docker image history IMAGE`   The image history is displayed.
  `docker image inspect IMAGE`   Image metadata is displayed.
  `docker rmi IMAGE`             An image is removed.

## Container Commands

  --------------------------------------------------------------------------
  Command                                Description
  -------------------------------------- -----------------------------------
  `docker run IMAGE`                     A new container is created and
                                         started.

  `docker run -d IMAGE`                  A container is run in detached
                                         mode.

  `docker run --rm IMAGE`                A container is automatically
                                         removed after it exits.

  `docker run -p HOST:CONTAINER IMAGE`   A host port is mapped to a
                                         container port.

  `docker run -v HOST:CONTAINER IMAGE`   A host path or volume is mounted
                                         inside a container.

  `docker run -w /path IMAGE`            A working directory is configured
                                         inside a container.

  `docker ps`                            Running containers are listed.

  `docker ps -a`                         All containers are listed.

  `docker stop NAME`                     A running container is stopped.

  `docker start NAME`                    An existing container is started.

  `docker create IMAGE`                  A container is created without
                                         being started.

  `docker rm NAME`                       A stopped container is removed.

  `docker exec -it NAME sh`              An interactive shell is opened
                                         inside a running container.

  `docker logs NAME`                     Container logs are displayed.

  `docker inspect NAME`                  Container metadata is displayed.
  --------------------------------------------------------------------------

## Cleanup Commands

  Command                    Description
  -------------------------- -----------------------------------------
  `docker container prune`   All stopped containers are removed.
  `docker image prune`       Dangling images are removed by default.
  `docker system prune`      Unused Docker resources are removed.
  `docker system df`         Docker disk usage is displayed.

------------------------------------------------------------------------

# Concepts Learned

1.  **Docker image:** A read-only template from which containers are
    created.
2.  **Docker container:** An isolated runtime instance created from an
    image.
3.  **Image layers:** An image is composed of layers that can be reused
    by other images.
4.  **Detached mode:** A container is run in the background using the
    `-d` option.
5.  **Port mapping:** A host port is mapped to a container port using
    the `-p` option.
6.  **Container access:** Commands are executed inside a running
    container using `docker exec`.
7.  **Container logs:** Application output is viewed using
    `docker logs`.
8.  **Container inspection:** Runtime and configuration details are
    retrieved using `docker inspect`.
9.  **Bind mounts:** Host files and directories are made accessible
    inside containers using `-v`.
10. **Working directory:** The directory used for command execution is
    configured using `-w`.
11. **Automatic removal:** A container is removed after its main process
    exits when `--rm` is specified.
12. **Isolation:** Processes and resources are isolated and managed
    through Linux kernel features such as namespaces and cgroups.

------------------------------------------------------------------------

## Personal Completion Record

The following table can be updated with the actual execution status and
observations.

  -----------------------------------------------------------------------
  Exercise                Status                  Evidence / observations
  ----------------------- ----------------------- -----------------------
  Docker installation and Completed / Pending     Docker version and
  verification                                    engine information

  Lab 1 --- Pull and      Completed / Pending     Image ID and layer
  inspect Nginx                                   information

  Lab 2 --- Run Nginx     Completed / Pending     Successful HTTP
                                                  response

  Lab 3 --- Execute       Completed / Pending     Container filesystem
  commands inside a                               and process
  container                                       observations

  Lab 4 --- Logs and      Completed / Pending     Log output and
  inspection                                      inspected fields

  Lab 5 --- Container     Completed / Pending     Create, start, stop,
  lifecycle                                       and remove operations

  Lab 6 --- Cleanup       Completed / Pending     Cleanup commands and
                                                  disk usage

  Assignment 11 ---       Completed / Pending     Successful HTTP
  Node.js container                               response

  Assignment questions    Completed / Pending     Answers reviewed
  -----------------------------------------------------------------------

> **Submission note:** Actual terminal outputs and screenshots should be
> added if execution evidence is required. Expected output examples are
> illustrative and should not be presented as captured results unless
> they were actually observed.

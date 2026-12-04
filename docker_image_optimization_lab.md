# Docker Image Optimization Lab: Building and Running an Optimized Node.js Express Application

## 1. Introduction

In this practical lab, a simple Node.js application using the Express framework was containerized with Docker. Three Docker image versions were created and compared to demonstrate how Dockerfile structure, build caching, build-context filtering, multi-stage builds, lightweight base images, and non-root execution can improve a container image.

The first image was built using a straightforward Dockerfile. The second image was reorganized to improve Docker layer caching and reduce unnecessary rebuild work. A `.dockerignore` file was then introduced to exclude irrelevant files from the build context. Finally, a production-oriented image was created by using a multi-stage build, an Alpine-based Node.js image, production-only dependencies, and a dedicated non-root user.

The final image was run as a container, its application endpoints were tested, its runtime user and security restrictions were checked, and its image metadata was inspected.

### 1.1 Objectives

The following objectives were covered:

- A basic Node.js Express application was created and run.
- A Docker image was built using a simple Dockerfile.
- Docker layer caching was improved by separating dependency installation from application-source copying.
- Unnecessary files were excluded from the Docker build context.
- A multi-stage Docker build was implemented.
- A lightweight Alpine-based Node.js image was used.
- Only production dependencies were installed.
- A dedicated non-root user was configured for the application.
- The running container and its endpoints were verified.
- Docker image history and configuration metadata were inspected.
- The created containers and images were cleaned up after testing.

---

## 2. Lab Environment and Prerequisites

The lab was performed on a Linux system with Docker installed. A Node.js application using Express was used as the sample application.

The following tools were required:

| Tool | Purpose |
|---|---|
| Linux terminal | Running commands and managing project files |
| Docker Engine | Building and running container images |
| Node.js | Running the application locally and inside the container |
| npm | Managing Node.js packages |
| Express | Providing the application's HTTP server |

Docker availability was checked with:

```bash
docker --version
docker info
```

The Docker version was displayed, and information about the Docker Engine was returned. This confirmed that Docker was installed and available for the lab.

The application project directory was used for all subsequent operations:

```bash
cd ~/express-docker
```

> **Note:** The commands and file paths in this report reflect the project setup used during the practical. If a different project directory was selected, the corresponding path should be substituted.

---

## 3. Step 1 — Creating and Testing the Express Application

### 3.1 Initializing the Node.js project

A project directory was created and entered. The Node.js project was initialized with npm:

```bash
mkdir -p ~/express-docker
cd ~/express-docker
npm init -y
```

The `npm init -y` command was used to generate a default `package.json` file without requiring the project details to be entered interactively.

The `package.json` file was used to store project metadata, scripts, and dependency information. It also served as an important input to the Docker build process because the dependency installation step was based on this file.

### 3.2 Installing Express

The Express framework was installed as a project dependency:

```bash
npm install express
```

After installation, Express was recorded in the project's dependency list, and the `node_modules` directory was created locally. The `package-lock.json` file was also generated or updated to record the resolved dependency versions.

### 3.3 Creating the application source file

A source directory was created, and the application file was placed inside it:

```bash
mkdir -p src
```

The Express server was implemented in `src/server.js`. The application listened on port `3000` and exposed a main route and a health-check route.

The application returned a response from the root route (`/`) containing a message, the current environment, and the container hostname. A separate `/health` route was provided to return a simple health status.

The application was started locally:

```bash
node src/server.js
```

The server startup message was displayed in the terminal. The application was then tested from another terminal:

```bash
curl http://localhost:3000
curl http://localhost:3000/health
```

The root route returned the application response, while the health-check route returned a successful status response.

### 3.4 Purpose of the health-check endpoint

A health-check endpoint is useful because it provides a simple way to determine whether an application is responding. It can be queried by a developer, monitoring system, reverse proxy, or orchestration platform.

In this lab, `/health` was used as a basic application-level verification endpoint. It should not be interpreted as a complete check of every dependency or external service.

**Step 1 result:** The Express application was created, started locally, and tested successfully before it was containerized.

---

## 4. Step 2 — Building the First Docker Image (Version 1)

### 4.1 Creating `Dockerfile.v1`

A basic Dockerfile was created to containerize the application:

```dockerfile
FROM node:20

WORKDIR /app

COPY . .

RUN npm install

EXPOSE 3000

CMD ["node", "src/server.js"]
```

### 4.2 Explanation of the Dockerfile instructions

**`FROM node:20`**

The official Node.js 20 image was selected as the base image. A base image provides the operating-system environment and runtime tools required by the application. Since the application was written in Node.js, a Node.js image was used.

**`WORKDIR /app`**

The working directory inside the image was set to `/app`. Subsequent relative file paths and commands were evaluated from this directory. If the directory did not already exist, it was created.

**`COPY . .`**

All files available in the Docker build context were copied into the `/app` directory inside the image. At this stage, no `.dockerignore` file had yet been used to filter the build context. Therefore, files that were not required at runtime could also be included if they were present in the project directory.

**`RUN npm install`**

The project's npm dependencies were installed during image construction. The resulting dependency files were stored in the image.

**`EXPOSE 3000`**

Port `3000` was documented as the port on which the application was expected to listen. This instruction does not publish the port to the host by itself. Host-to-container port mapping must be configured when the container is started.

**`CMD ["node", "src/server.js"]`**

The default command to be executed when a container was started from the image was specified. The application was therefore started by running the Node.js process.

### 4.3 Building the first image

The image was built with the following command:

```bash
docker build -f Dockerfile.v1 -t express-v1 .
```

The command was interpreted as follows:

- `docker build` was used to build an image.
- `-f Dockerfile.v1` selected the first Dockerfile.
- `-t express-v1` assigned the image the tag `express-v1`.
- `.` specified the current directory as the build context.

After the build completed, the image was checked:

```bash
docker images
```

The first image was successfully created.

<details>
<summary><strong>Observed result</strong></summary>

| Image | Observed size |
|---|---:|
| `express-v1` | Approximately 1.1 GB |

</details>

### 4.4 Why was the first image large?

The standard `node:20` base image contains more operating-system and runtime components than this small application requires. In addition, the entire build context was copied into the image by `COPY . .`.

The first Dockerfile also placed the dependency installation after the complete project copy. As a result, a change to any copied project file could invalidate the cache for the subsequent `npm install` instruction.

The first image therefore provided a useful baseline against which the later optimizations could be compared.

**Step 2 result:** The basic Docker image `express-v1` was built successfully, and an image size of approximately 1.1 GB was observed.

---

## 5. Step 3 — Improving Docker Layer Caching (Version 2)

### 5.1 Why was the first Dockerfile reorganized?

Docker builds images by processing Dockerfile instructions in sequence. Build results can be cached and reused when the relevant instruction and its inputs have not changed.

In the first Dockerfile, all project files were copied before dependencies were installed:

```dockerfile
COPY . .
RUN npm install
```

This arrangement meant that a change to an application source file could invalidate the cache for the `COPY` instruction. Since the dependency installation instruction followed it, the dependency installation could also need to be run again.

However, application-source changes usually do not require the project's dependencies to be installed again. The Dockerfile was therefore reorganized so that dependency files were copied and installed separately from application source files.

### 5.2 Creating `Dockerfile.v2`

The following Dockerfile was created:

```dockerfile
FROM node:20

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm install

COPY src/ ./src/

EXPOSE 3000

ENV NODE_ENV=production

CMD ["node", "src/server.js"]
```

### 5.3 Explanation of the improved Dockerfile

**`FROM node:20`**

The same Node.js base image was retained so that the effect of the Dockerfile restructuring could be observed without changing the base image.

**`WORKDIR /app`**

The application working directory was set to `/app`.

**`COPY package.json package-lock.json ./`**

Only the npm dependency manifest and lock file were copied first. These files describe the project's dependencies and their resolved versions.

**`RUN npm install`**

The dependencies were installed after the dependency files had been copied. If only application source files were changed later, this dependency-installation layer could be reused from the build cache, provided the dependency files and relevant build conditions remained unchanged.

**`COPY src/ ./src/`**

The application source directory was copied separately. Changes to files under `src/` could therefore be handled by rebuilding the source-copy layer and subsequent layers without necessarily reinstalling dependencies.

**`EXPOSE 3000`**

The application's listening port was documented.

**`ENV NODE_ENV=production`**

The `NODE_ENV` environment variable was set to `production`. Node.js libraries and applications can use this variable to determine which environment is active.

**`CMD ["node", "src/server.js"]`**

The application startup command was configured.

### 5.4 Building the second image

The second image was built:

```bash
docker build -f Dockerfile.v2 -t express-v2 .
```

The image was then listed:

```bash
docker images
```

The second image was successfully built.

<details>
<summary><strong>Observed result</strong></summary>

| Image | Observed size |
|---|---:|
| `express-v2` | Approximately 1.1 GB |

</details>

### 5.5 Verifying the build cache

To demonstrate the caching improvement, the application source file was modified. The response message was changed to:

```text
Hello from Optimized Docker Image!
```

The image was built again using the same command:

```bash
docker build -f Dockerfile.v2 -t express-v2 .
```

During the rebuild, Docker was able to reuse the dependency-installation layer because the dependency manifest and lock file had not changed. The application source-copy layer and subsequent instructions were processed as required.

This demonstrated that the dependency installation did not need to be repeated merely because the application source had changed.

### 5.6 Why did the image size remain almost the same?

The second Dockerfile improved build efficiency, but it continued to use the same standard `node:20` base image. It also retained the installed dependencies in the final image.

Build caching primarily reduces repeated build work and build time. It does not automatically remove files from an image or reduce the amount of data stored in the final image.

**Step 3 result:** The second image was built successfully. Dependency installation was separated from source copying, and the dependency layer was reused when only the application source was modified. The image size remained approximately 1.1 GB.

---

## 6. Step 4 — Excluding Unnecessary Files with `.dockerignore`

### 6.1 Purpose of `.dockerignore`

When `docker build` is executed, the files in the specified build context are made available to the builder. Sending unnecessary files can increase the amount of data transferred to the builder and can make builds less efficient.

A `.dockerignore` file was introduced to exclude files and directories that were not required for building the application image.

### 6.2 Creating `.dockerignore`

The following entries were added:

```dockerignore
node_modules/
npm-debug.log
.git/
.gitignore
.env
.env.*
Dockerfile*
.dockerignore
coverage/
*.test.js
```

### 6.3 Explanation of the entries

| Entry | Purpose |
|---|---|
| `node_modules/` | Excludes locally installed Node.js packages. Dependencies are installed inside the image instead. |
| `npm-debug.log` | Excludes an npm debug log file if it is present. |
| `.git/` | Excludes Git repository metadata, which is not required by the running application. |
| `.gitignore` | Excludes the Git ignore configuration file. |
| `.env` | Excludes a local environment file that may contain configuration or secrets. |
| `.env.*` | Excludes environment files with additional suffixes, such as `.env.local`. |
| `Dockerfile*` | Excludes Dockerfile files from the build context. The selected Dockerfile is still read by the Docker builder. |
| `.dockerignore` | Excludes the ignore file itself from the build context. |
| `coverage/` | Excludes test coverage output. |
| `*.test.js` | Excludes JavaScript test files matching this pattern. |

> **Security note:** Excluding `.env` files from the build context helps prevent accidental inclusion of local secrets. Secrets should still be supplied through an appropriate runtime secret-management mechanism rather than being embedded in an image.

### 6.4 Rebuilding the image

The second image was rebuilt:

```bash
docker build -f Dockerfile.v2 -t express-v2 .
```

During the build, the context was filtered according to the `.dockerignore` rules. The build output showed the context being transferred to the builder.

The image was checked again:

```bash
docker images
```

### 6.5 Difference between `.dockerignore` and Dockerfile `COPY`

The `.dockerignore` file filters the build context before files are sent to the builder. It does not remove files from image layers that have already been created.

The Dockerfile also determines which files are copied into the image. In Version 2, the following instructions were already used:

```dockerfile
COPY package.json package-lock.json ./
COPY src/ ./src/
```

These instructions selectively copied the dependency files and source directory rather than copying the entire project directory.

Therefore, `.dockerignore` and selective `COPY` instructions serve related but different purposes:

- `.dockerignore` prevents excluded files from being included in the build context.
- `COPY` determines which available files are copied into the image and where they are placed.

**Step 4 result:** The `.dockerignore` file was added, and the Version 2 image was rebuilt successfully with unnecessary files excluded from the build context.

---

## 7. Step 5 — Creating a Production-Oriented Multi-Stage Image (Version 3)

### 7.1 Why was a multi-stage build introduced?

The first two images were based on the standard `node:20` image and were approximately 1.1 GB in size. A smaller production image was required.

A multi-stage build was introduced to separate dependency installation from the final runtime image. The dependencies were installed in one stage, and only the required application files and installed dependencies were copied into the final stage.

An Alpine-based Node.js image was selected to reduce the base-image footprint. Production-only dependencies were installed, and a dedicated non-root user was configured to run the application.

### 7.2 Creating the final `Dockerfile`

The following Dockerfile was used:

```dockerfile
# Stage 1: Dependencies
FROM node:20-alpine AS deps

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci --omit=dev \
    && npm cache clean --force


# Stage 2: Production
FROM node:20-alpine AS production

RUN addgroup -S appgroup \
    && adduser -S appuser -G appgroup

WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY src/ ./src/
COPY package.json ./

RUN chown -R appuser:appgroup /app

USER appuser

ENV NODE_ENV=production
ENV PORT=3000

EXPOSE 3000

CMD ["node", "src/server.js"]
```

### 7.3 Explanation of Stage 1 — Dependency installation

**`FROM node:20-alpine AS deps`**

The official Node.js 20 Alpine image was selected as the first build stage. The stage was named `deps` so that files produced in this stage could be referenced later.

Alpine Linux is a lightweight Linux distribution. Its smaller base image can reduce the size of containers when the application's dependencies are compatible with it.

**`WORKDIR /app`**

The working directory was set to `/app`.

**`COPY package.json package-lock.json ./`**

The npm dependency manifest and lock file were copied into the dependency stage. Application source files were not copied at this point because they were not required to install the dependencies.

**`RUN npm ci --omit=dev && npm cache clean --force`**

The `npm ci` command was used to perform a clean and reproducible dependency installation based on the lock file.

The `--omit=dev` option was used to omit development dependencies from the installed dependency tree. This was suitable for a production-oriented image because development-only packages were not required to run the application.

The npm cache was then cleared with:

```bash
npm cache clean --force
```

This reduced unnecessary cached package data in the dependency stage. More importantly, only the required installed dependency directory was copied into the final stage; the entire dependency-stage filesystem was not copied.

### 7.4 Explanation of Stage 2 — Production image

**`FROM node:20-alpine AS production`**

A new stage was started using the Alpine-based Node.js image. This became the final image stage.

The dependency stage was not automatically included in its entirety. Only explicitly copied files from the dependency stage were included.

**Creating a dedicated group and user**

```dockerfile
RUN addgroup -S appgroup \
    && adduser -S appuser -G appgroup
```

A system group named `appgroup` and a system user named `appuser` were created.

The application was not intended to run as the default root user. A separate account was therefore created for running the Node.js process.

**`WORKDIR /app`**

The working directory was set to `/app` in the final stage.

**Copying the installed dependencies**

```dockerfile
COPY --from=deps /app/node_modules ./node_modules
```

The installed `node_modules` directory was copied from the `deps` stage into the final stage. The `--from=deps` option identified the source stage.

Only the required dependency directory was copied. Other files from the dependency stage, such as its temporary build context or package cache, were not copied by this instruction.

**Copying application files**

```dockerfile
COPY src/ ./src/
COPY package.json ./
```

The application source directory and package manifest were copied into the final image. Other project files were not included through these instructions.

**Changing ownership**

```dockerfile
RUN chown -R appuser:appgroup /app
```

Ownership of the application directory and its contents was assigned to `appuser` and `appgroup`. This allowed the configured application user to access the application files.

**Selecting the runtime user**

```dockerfile
USER appuser
```

The user for subsequent runtime instructions and the default container process was set to `appuser`. Consequently, the application was configured to run without root privileges.

**Setting environment variables**

```dockerfile
ENV NODE_ENV=production
ENV PORT=3000
```

The application environment was set to `production`, and the application port was set to `3000`.

**`EXPOSE 3000`**

Port `3000` was documented as the application's container port. Host port publishing was still required when the container was started.

**`CMD ["node", "src/server.js"]`**

The Node.js application startup command was configured as the default container command.

### 7.5 Building the third image

The final image was built using:

```bash
docker build -t express-v3 .
```

Since the default Dockerfile was named `Dockerfile`, the `-f` option was not required.

The image was listed:

```bash
docker images
```

The build completed successfully, and the final image was created.

### 7.6 Comparing the three image sizes

The observed image sizes were:

| Version | Main optimization | Observed image size |
|---|---|---:|
| `express-v1` | Basic Dockerfile using standard Node.js image | Approximately 1.1 GB |
| `express-v2` | Improved layer ordering and dependency caching | Approximately 1.1 GB |
| `express-v3` | Alpine base image, multi-stage build, production dependencies, selective copying | Approximately 140 MB |

The approximate reduction from 1.1 GB to 140 MB was calculated as follows:

\[
\text{Reduction} =
\frac{1100 - 140}{1100} \times 100
\]

\[
\text{Reduction} \approx 87.3\%
\]

Therefore, the final image was approximately **87% smaller** than the first image, based on the reported rounded sizes.

### 7.7 Why was Version 3 significantly smaller?

The reduction was achieved through several combined optimizations:

1. **Alpine base image:** A smaller base image was used instead of the standard Node.js image.
2. **Multi-stage build:** A separate dependency stage was used, and only selected files were copied into the final stage.
3. **Production dependencies:** Development dependencies were omitted through `npm ci --omit=dev`.
4. **Selective copying:** Only the installed dependencies, application source, and package manifest were copied into the final stage.
5. **Reduced build-stage residue:** The final image was not created by copying the entire dependency stage.

The non-root user configuration improved the security posture of the container. It was not the main reason for the reduction in image size.

> **Compatibility note:** Alpine uses musl libc rather than the glibc environment commonly found in many other Linux distributions. Some native Node.js dependencies may require additional packages or may behave differently on Alpine. The final image should therefore be tested with the application's actual dependencies.

> **Version note:** Node.js 20 was used to match the lab requirements. Node.js 20 has reached its scheduled end of life as of 2026. For a new production deployment, a currently supported Node.js LTS release should be selected after application compatibility has been verified.

**Step 5 result:** The multi-stage production image `express-v3` was built successfully. Its observed size was approximately 140 MB, compared with approximately 1.1 GB for each of the first two images.

---

## 8. Step 6 — Running and Verifying the Final Container

### 8.1 Starting the container

The final image was started as a detached container:

```bash
docker run -d --name express-app -p 3000:3000 express-v3
```

The command was interpreted as follows:

- `docker run` created and started a container from an image.
- `-d` ran the container in detached mode, allowing it to run in the background.
- `--name express-app` assigned the container the name `express-app`.
- `-p 3000:3000` mapped host port `3000` to container port `3000`.
- `express-v3` identified the image from which the container was created.

The container status was checked:

```bash
docker ps
```

The running container was displayed in the output.

### 8.2 Understanding port mapping

The port mapping:

```bash
-p 3000:3000
```

was specified in the format:

```text
-p HOST_PORT:CONTAINER_PORT
```

The first port represented the port on the Linux host, while the second port represented the port inside the container.

Because both values were set to `3000`, requests sent to port `3000` on the host were forwarded to port `3000` inside the container.

The `EXPOSE 3000` Dockerfile instruction alone would not have published the port. The `-p` option was responsible for making the container port accessible through the host.

### 8.3 Testing the root endpoint

The root endpoint was tested:

```bash
curl http://localhost:3000
```

The response confirmed that the application was running inside the container. The response included the updated message:

```text
Hello from Optimized Docker Image!
```

The application response also exposed the environment and container hostname, as implemented in the Express application.

### 8.4 Testing the health endpoint

The health-check endpoint was tested:

```bash
curl http://localhost:3000/health
```

A successful health response was returned:

```json
{
  "status": "ok"
}
```

This confirmed that the health-check route was reachable through the published host port.

### 8.5 Checking container logs

The container logs were retrieved:

```bash
docker logs express-app
```

The application startup message was displayed. The logs could therefore be used to confirm that the Node.js server had started and to troubleshoot application-level problems.

Logs can also be followed continuously with:

```bash
docker logs -f express-app
```

The `-f` option follows new log output. The command can be stopped with `Ctrl+C` without necessarily stopping the container.

### 8.6 Verifying the effective user

The identity used by a command executed inside the container was checked:

```bash
docker exec express-app whoami
```

The following username was returned:

```text
appuser
```

This verified that the configured non-root account was being used for the executed command.

The configured image user could also be checked with:

```bash
docker inspect express-app --format '{{.Config.User}}'
```

The output was expected to identify `appuser`.

### 8.7 Testing the non-root permission restriction

A write operation was attempted in the protected `/etc` directory:

```bash
docker exec express-app touch /etc/test
```

The operation was denied because the application process was running as the non-root `appuser` account and did not have permission to create the requested file in that protected directory.

This test demonstrated that the application was not running with unrestricted root privileges.

The test was useful as a basic permission check. It did not prove that the container was completely secure. Container security also depends on image maintenance, application security, Linux capabilities, mounted volumes, network configuration, runtime settings, and the host environment.

### 8.8 Additional process inspection

The processes running inside the container could be inspected with:

```bash
docker top express-app
```

This command displayed the processes associated with the container from the host.

**Step 6 result:** The final container was started successfully. The root and health endpoints were tested, logs were inspected, the effective user was verified as `appuser`, and a write attempt in `/etc` was denied.

---

## 9. Step 7 — Inspecting Image History and Configuration

After the final image had been built and tested, its history and configuration were inspected to understand how the image had been constructed and which runtime settings had been stored in its metadata.

### 9.1 Inspecting image history

The following command was executed:

```bash
docker image history express-v3
```

The command displayed the image's recorded build history, including Dockerfile-related instructions and their associated image-size contributions where applicable.

The history helped demonstrate that the final image had been built through multiple stages and instructions.

It should be noted that not every Dockerfile instruction creates a filesystem layer of its own. Instructions that primarily configure image metadata, such as `ENV`, `EXPOSE`, `USER`, and `CMD`, can appear in image history without adding a filesystem layer in the same way as instructions that modify the filesystem.

### 9.2 Inspecting complete image metadata

The image configuration was inspected with:

```bash
docker inspect express-v3
```

A detailed JSON document was returned. It contained information about the image, including its configuration, environment variables, default command, working directory, exposed ports, and configured user.

Since the complete output can be lengthy, selected properties were inspected separately.

### 9.3 Inspecting selected configuration fields

The environment, user, and exposed-port configuration were filtered with:

```bash
docker inspect express-v3 | grep -A5 -E '"Env"|"User"|"ExposedPorts"'
```

This allowed the relevant configuration sections to be located in the inspection output.

### 9.4 Verifying the configured user

The configured user was checked directly:

```bash
docker inspect express-v3 --format '{{.Config.User}}'
```

The following value was expected:

```text
appuser
```

This confirmed that `appuser` had been recorded as the image's configured runtime user.

### 9.5 Verifying environment variables

The image environment variables were inspected:

```bash
docker inspect express-v3 --format '{{json .Config.Env}}'
```

The output included the environment configuration. In particular, the following variables had been set in the Dockerfile:

```text
NODE_ENV=production
PORT=3000
```

Additional variables inherited from the base image could also be present.

### 9.6 Verifying the exposed port

The exposed-port configuration was checked:

```bash
docker inspect express-v3 --format '{{json .Config.ExposedPorts}}'
```

The output identified:

```json
{
  "3000/tcp": {}
}
```

This confirmed that port `3000/tcp` had been documented in the image configuration.

As previously explained, this metadata does not publish the port on the host. Port publishing is configured when a container is started, for example with `-p 3000:3000`.

**Step 7 result:** The image history and configuration were inspected successfully. The configured user, production environment variables, and exposed application port were verified.

---

## 10. Step 8 — Cleaning Up Containers and Images

After the verification process had been completed, the lab resources could be removed to avoid retaining unnecessary containers and images.

### 10.1 Stopping the running container

The application container was stopped:

```bash
docker stop express-app
```

The container was stopped gracefully.

### 10.2 Removing the container

The stopped container was removed:

```bash
docker rm express-app
```

Removing a container does not automatically remove the image from which it was created.

### 10.3 Removing the lab images

The three images created during the lab were removed:

```bash
docker rmi express-v1 express-v2 express-v3
```

The command targeted the images by their tags. An image cannot be removed while it is still required by an existing container unless the relevant container is removed first or force removal is used.

### 10.4 Verifying cleanup

The remaining containers were checked:

```bash
docker ps -a
```

The remaining images were checked:

```bash
docker images | grep express
```

If no matching image tags or lab containers were displayed, the corresponding lab resources had been removed.

**Step 8 result:** The lab container was stopped and removed, and the three lab images were removed after verification.

---

## 11. Results and Comparison

The following table summarizes the main changes and results observed during the lab.

| Feature | Version 1 | Version 2 | Version 3 |
|---|---|---|---|
| Base image | `node:20` | `node:20` | `node:20-alpine` |
| Dependency installation | `npm install` | `npm install` | `npm ci --omit=dev` |
| Dependency files copied separately | No | Yes | Yes |
| Source copied separately | No | Yes | Yes |
| `.dockerignore` used | Not initially | Yes | Yes |
| Multi-stage build | No | No | Yes |
| Dedicated non-root user | No | No | Yes |
| Observed image size | ~1.1 GB | ~1.1 GB | ~140 MB |
| Main improvement | Baseline | Better build caching | Smaller production image and non-root runtime |

### 11.1 Main observations

**Build caching was improved in Version 2.** Dependency files were copied and processed before application source files. Consequently, source-code changes did not necessarily require the dependencies to be installed again.

**The `.dockerignore` file reduced unnecessary build-context content.** Files such as local dependencies, Git metadata, environment files, and test artifacts were excluded from the context.

**The multi-stage build reduced the final image size.** Only the required dependency directory and application files were copied from the dependency stage into the final stage.

**The Alpine base image reduced the base-image footprint.** A lightweight base image was used for the final runtime environment.

**Production-only dependencies were installed.** Development dependencies were omitted from the final dependency installation.

**The application was configured to run as a non-root user.** The effective user was verified as `appuser`, and the attempted write to `/etc/test` was denied.

### 11.2 Image-size reduction

The reported image sizes were rounded values. Based on those values, the final image was approximately 960 MB smaller than the first image, representing an approximate reduction of 87.3%.

The exact size displayed by Docker may vary depending on the image version, architecture, dependency tree, and local image metadata.

---

## 12. Important Docker Concepts Learned

### 12.1 Docker image versus Docker container

A Docker image is a packaged template containing the application, runtime, dependencies, and configuration needed to create a container.

A container is a running or stopped instance created from an image. Multiple containers can be created from the same image.

In this lab, `express-v3` was the image, while `express-app` was the container created from it.

### 12.2 Docker layers and build cache

Docker processes Dockerfile instructions in order. Filesystem changes are represented through image layers, and reusable build results can be cached.

When dependency files are copied and installed separately from application source files, the dependency-installation result can be reused if its inputs remain unchanged.

This is why dependency installation was moved before the source-copy instruction in Version 2.

### 12.3 Build context

The build context is the set of files made available to the Docker builder for a build. The current directory was used as the build context through the final `.` in commands such as:

```bash
docker build -t express-v3 .
```

A `.dockerignore` file was used to exclude unnecessary content from that context.

### 12.4 Multi-stage builds

A multi-stage build allows different stages to be used for different purposes. In this lab, dependencies were installed in a stage named `deps`, while the final runtime image was created in a separate stage named `production`.

Only selected files were copied from the dependency stage. This prevented the complete build-stage environment from being carried into the final image.

### 12.5 Non-root container execution

Running an application as a non-root user follows the principle of least privilege. If the application is compromised, the process does not automatically receive the permissions of the root user inside the container.

A non-root user does not eliminate all container-security risks. Additional security controls and careful configuration are still required.

### 12.6 `EXPOSE` versus `-p`

`EXPOSE` documents the port expected to be used by the application inside the container. It does not publish that port on the host.

The `-p` option on `docker run` establishes host-to-container port mapping. In this lab, port `3000` was published with:

```bash
-p 3000:3000
```

---

## 13. Conclusion

In this practical lab, a Node.js Express application was containerized and optimized through a series of Dockerfile improvements.

Initially, a basic Docker image was created using the standard Node.js base image. The Dockerfile was then reorganized so that dependency installation could be cached independently from application source changes. A `.dockerignore` file was introduced to prevent unnecessary files from being included in the build context.

A multi-stage Dockerfile was subsequently implemented. An Alpine-based Node.js image was used, production dependencies were installed, and only the required application files and dependencies were copied into the final stage. A dedicated non-root user was also configured for running the application.

The final image was successfully built with an observed size of approximately 140 MB, compared with approximately 1.1 GB for the first two images. This represented an approximate image-size reduction of 87.3%, based on the reported rounded sizes.

The final container was started, the root and health-check endpoints were tested, application logs were inspected, and the non-root execution configuration was verified. The image history and configuration metadata were also inspected. Finally, the lab container and images were removed.

Through this exercise, the importance of Docker layer caching, build-context filtering, multi-stage builds, lightweight base images, production-only dependencies, and least-privilege container execution was demonstrated.

---

## 14. Key Commands Reference

The following commands were used or referenced throughout the lab.

| Purpose | Command |
|---|---|
| Check Docker version | `docker --version` |
| Check Docker Engine | `docker info` |
| Build Version 1 | `docker build -f Dockerfile.v1 -t express-v1 .` |
| Build Version 2 | `docker build -f Dockerfile.v2 -t express-v2 .` |
| Build Version 3 | `docker build -t express-v3 .` |
| List images | `docker images` |
| Start final container | `docker run -d --name express-app -p 3000:3000 express-v3` |
| List running containers | `docker ps` |
| Test root endpoint | `curl http://localhost:3000` |
| Test health endpoint | `curl http://localhost:3000/health` |
| View container logs | `docker logs express-app` |
| Check effective user | `docker exec express-app whoami` |
| Test protected write | `docker exec express-app touch /etc/test` |
| Inspect container processes | `docker top express-app` |
| View image history | `docker image history express-v3` |
| Inspect image metadata | `docker inspect express-v3` |
| Inspect configured user | `docker inspect express-v3 --format '{{.Config.User}}'` |
| Inspect environment | `docker inspect express-v3 --format '{{json .Config.Env}}'` |
| Inspect exposed ports | `docker inspect express-v3 --format '{{json .Config.ExposedPorts}}'` |
| Stop container | `docker stop express-app` |
| Remove container | `docker rm express-app` |
| Remove lab images | `docker rmi express-v1 express-v2 express-v3` |

---

## 15. Final Verification Checklist

- [x] Node.js Express application created and tested locally.
- [x] First Docker image built successfully.
- [x] Second Dockerfile reorganized to improve layer caching.
- [x] Dependency-layer cache reuse verified after a source change.
- [x] `.dockerignore` created and used during a rebuild.
- [x] Multi-stage production Dockerfile created.
- [x] Alpine-based final image built successfully.
- [x] Production-only dependency installation configured.
- [x] Dedicated non-root user configured.
- [x] Final image size observed at approximately 140 MB.
- [x] Final container started and listed as running.
- [x] Root and health-check endpoints verified.
- [x] Container logs inspected.
- [x] Effective runtime user verified as `appuser`.
- [x] Write attempt in `/etc` denied.
- [x] Image history and configuration inspected.
- [x] Container and lab images cleaned up.

---

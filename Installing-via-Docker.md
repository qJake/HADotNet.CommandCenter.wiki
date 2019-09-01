# Installing Via Docker

## Using the Public Image (Recommended)

HACC can be loaded from a public image on **Docker Hub**, find it at: **[qjake/hacc](https://hub.docker.com/r/qjake/hacc)**

Run the following commands:

```cmd
docker pull qjake/hacc
docker run -p 8095:8095 qjake/hacc
```

Browse to [http://localhost:8095/](http://localhost:8095/) and HACC should load. Wasn't that easy? 😁

## Building Your Own Docker Image From Source

### With Linux Containers

This will build a local docker image on your machine of choice.

**⚠ Note:** This command pulls the current HEAD version of the *master* branch which may be unstable. If you know what you're doing, change the URL, referencing the [docker build documentation](https://docs.docker.com/engine/reference/commandline/build/#git-repositories) to add a git tag or branch to the end to pull a stable version (e.g. `...HADotNet.CommandCenter.git#v0.3.2`).

Run this command:

```bat
docker build -f Docker/Linux/Dockerfile github.com/qJake/HADotNet.CommandCenter.git
```

Optionally, include `-t youruser/hacc` to tag the image.

You should then be able to run it.

## Next Steps

Once HACC is up and running, perform the [[initial system setup|Initial System-Setup]].
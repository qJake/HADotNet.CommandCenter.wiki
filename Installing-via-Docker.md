# Installing Via Docker

## Using the Public Image (Recommended)

Run the following commands:

```cmd
docker pull qjake/hacc
docker run -p 8095:8095 qjake/hacc
```

Browse to [http://localhost:8095/](http://localhost:8095/) and HACC should load.

## Building Your Own Docker Image From Source

### With Linux Containers

Run this command:

```bat
docker build -f Docker/Linux/Dockerfile github.com/qJake/HADotNet.CommandCenter.git
```

Optionally, include `-t youruser/hacc` to tag the image.

You should then be able to run it.

## Next Steps

Once HACC is up and running, perform the [[initial system setup|Initial System-Setup]].
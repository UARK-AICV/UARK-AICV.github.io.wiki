### Using GUI Apps with Docker

1. Allow local X11 connections
```bash 
xhost local:root
```

2. Run docker with options 
- Intel GPU

```bash 
# Run docker image with following options
docker run --device=/dev/dri:/dev/dri \
    -v /tmp/.X11-unix:/tmp/.X11-unix -e DISPLAY
```

- NVIDIA GPU

```bash
# Run docker image with following options
docker run  --gpus 'all,"capabilities=compute,utility,graphics"' \
    -v /tmp/.X11-unix:/tmp/.X11-unix -e DISPLAY
```

- CPU rendering (without a GPU)

```bash
# Run docker image with following options
docker run -v /tmp/.X11-unix:/tmp/.X11-unix -e DISPLAY
```

### Copying files from Docker container to host

In order to copy a file from a container to the host, you can use the command

```bash
docker cp <containerId>:/file/path/within/container /host/path/target
```
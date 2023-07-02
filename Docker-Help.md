### Copying files from Docker container to host

In order to copy a file from a container to the host, you can use the command

```bash
docker cp <containerId>:/file/path/within/container /host/path/target
```
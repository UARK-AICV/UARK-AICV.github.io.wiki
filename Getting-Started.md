# SSH Configuration
## 1. generate private and public keys
```
ssh-keygen
```

`id_rsa` is the private key and `id_rsa.pub` is the public key.

## 2. ssh config
Open `~/.ssh/config` and add the Host lists like the following. All servers in the lab can be accessed via `turing` outside the campus network. Change the `[uark_name]`, `[server_name]`, and `[user_name]` accordingly. 

```
Host turing
  HostName turing.csce.uark.edu
  User [uark_name]
  IdentityFile ~/.ssh/id_rsa

Host [server_name]
  HostName [server_name].ddns.uark.edu
  User [user_name]
  IdentityFile ~/.ssh/id_rsa
  ProxyCommand ssh turing -W %h:%p
```

## 3. copy the public key to the remote server
* Linux shell
```
ssh-copy-id usr_name@host
```

* Windows Powershell
```
type $env:USERPROFILE\.ssh\id_rsa.pub | ssh host "cat >> .ssh/authorized_keys"
```

# Configure the Environment
## Preparing Docker Image
### 1. Write a Dockerfile

Create a `Dockerfile` for your project. Below is an example.

```
FROM nvcr.io/nvidia/pytorch:20.09-py3
RUN apt-get update && apt-get upgrade -y && \
    apt-get install -y --no-install-recommends \
    build-essential \
    ca-certificates \
    cmake \
    curl \
    git \
    graphviz \
    less \
    libbz2-dev \
    libffi-dev \
    liblzma-dev \
    libncurses5-dev \
    libncursesw5-dev \
    libreadline-dev \
    libsqlite3-dev \
    libssl-dev \
    llvm \
    make \
    openssh-client \
    python-openssl \
    tk-dev \
    tmux \
    unzip \
    vim \
    wget \
    xz-utils \
    zip \
    zlib1g-dev \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

RUN pip install --upgrade pip setuptools

ENV HOME /root
WORKDIR $HOME
RUN pip install pyopenjtalk spleeter jupyter wandb
```

| description                         | command       | example                                |
|-------------------------------------|---------------|----------------------------------------|
| Base image                          | FROM          | FROM name/web:ver1.0                   |
| Maintainer                          | MAINTAINER    | MAINTAINER name                        |
| Environment variables               | ENV           | ENV KEY=VALUE                          |
| Execute specified command           | RUN           | RUN yum -y install httpd               |
| Add file to the image               | ADD           | ADD index.html /var/www/html/index.html|
| Specify port number                 | EXPOSE        | EXPOSE 3306                            |
| Command to run when the container starts | CMD      | CMD ["service","httpd","start"]        |
| Specify the current working directory | WORKDIR    | WORKDIR /var/www/html                  |
| Specify volume                       | VOLUME      | VOLUME /var/log/httpd                  |

### 2. Build Docker Image
Generate Docker image from Dockerfile:
```bash 
docker build -t $REGISTRY_UNAME/$IMAGE_NAME -f /dir_name/of/Dockerfile
```

### 3. Register the image on DockerHub

[Docker Hub](https://hub.docker.com/) is a service provided by Docker for finding and sharing container images. 

You can push your image to the hub as: 
```bash   
docker login && docker push $REGISTRY_UNAME/$IMAGE_NAME
```

## Using Singularity
Setup your code with the GitHub repository:
```bash 
git clone $REMOTE_REPO
cd $REPO_NAME
```

Running scripts with docker file from singularity:
```bash 
singularity run --bind $PWD:$PWD --bind: /data:/data \
--nv docker://$REGISTRY_UNAME/$IMAGE_NAME:$TAG \ 
python train.py
```

# Copying Data to Server
> DO NOT COPY THE DATA TO HOME DIRECTORY!
> MAKE SURE YOU COPY TO THE ALLOCATED DATA DIR

You can use `rsync` command to copy the data 
```bash 
rsync -av  --progress --partial --append ./src [server1]:/dst
```

Following are the useful options.
```bash 
# Archive options
-a, --archive    # archive (-rlptgoD)

-r, --recursive
-l, --links      # copy symlinks as links
-p, --perms      # preserve permissions
-t, --times      # preserve times
-g, --group      # preserve group
-o, --owner      # preserve owner
-D               # same as --devices --specials

# Transfer options
-z, --compress
-n, --dry-run
    --partial   # allows resuming of aborted syncs
    --bwlimit=RATE    # limit socket I/O bandwidth

# Display options
-v, --verbose
-h, --human-readable
-P, --progress  # same as --partial --progress
```
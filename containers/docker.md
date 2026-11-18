# Docker

Docker is basically a way to create and manage containers.

## Containers vs VMs

Containers are lightweight compared to VMs, which load the entire kernel and operating system and can consume large amounts of resources.

Containers use the host OS and the resources it provides to allow reproducibility:

- able to produce the same output on all OS (Linux, macOS, Windows)

Essentially solving "works on my machine".

Containers also take hundreds to thousands of MB, compared to tens of GB for a VM.

## Image

A packaged template containing an application's filesystem, dependencies, and runtime requirements. You build or download it. It is essentially the bare bones of a new OS built on top of the host OS to act as a separate OS.

> [!note]
> A container is not a lightweight OS, even though it often acts like one:
>
> - no kernel, no init/systemd, no hardware abstraction, no boot path; it is just isolated.
>   A container cannot run without the host OS.

## Containers

A running instance of an image is a container. A single image can have many running instances (containers); removing a container does not remove the image or its persistent database data.

We usually manage containers with `docker`:

```shell
docker ps      # list running containers
docker ps -a   # list all containers
docker images  # local downloaded images
```

To download or delete an image:

```shell
docker pull nginx:latest   # download an image
docker images
docker run nginx           # create + start the container
```

There exists a image registry (like Docker Hub) where you can download images, and you can also create & publish your own images.

## Image Registry

An image registry is a place to store and share images. [Docker Hub](https://hub.docker.com) is the default public registry, but you can also use private registries.

You can create your own image registry using [Docker Registry](https://docs.docker.com/registry/) and handle your own images on Github or GitLab.

## Compose and Compose services

Compose is a tool that runs and manages multiple containers.

A Compose service is a named component in a Compose file that defines how to run one or more containers: image, ports, environment, volumes, and startup dependencies. Compose can run it alongside other services, link them, or leave them isolated.

The Compose file as a whole is a reproducible description of an application's runtime environment. Compose manages the set of services (for example `db`, `backend`, `frontend`), runs them as containers, wires their networks, injects config, and handles startup order through `depends_on` (or the equivalent).

> [!note]
> A service and a container are often used interchangeably, but they are distinct: a container is an instance of a service in Compose.

### Self-check

In one sentence, explain the difference between an image, a container, and a Compose service.

**Answer:** an image holds the filesystem and dependencies; it is like an ISO (no boot, kernel, or hardware abstraction). A container is the running instance of an image; removing the container does not remove the image, just as deleting an OS does not delete its ISO. Compose manages multiple containers: a Compose service defines how to run a container (image, ports, dependencies, network linking), and Compose runs those services as containers.

## Basic commands

```bash
docker ps   # list all running containers
# docker exec <container-name> command [options]
docker exec <container-name> cat /etc/os-release   # see the container OS
```


<img width="932" height="558" alt="docker-resource-limits" src="https://github.com/user-attachments/assets/1010a37d-0b8a-4bee-91c1-e66b16345bc2" />

# Docker: Up & Running

## Introduction

#### What is a Docker image?
According to the Docker docs, an image is a lightweight, standalone, executable package that includes everything necessary to run a piece of software. This includes the code, runtime libraries, environment variables, and configuration files.

#### What is a container?
The Docker docs define a container as a runtime instance of an image. In other words, it's what the image becomes once it has been executed.

For more information on containers and images, visit the [Explanation of Containers docs](https://docs.docker.com/get-started/#a-brief-explanation-of-containers).

#### What is Docker Compose?
Docker Compose is a tool for defining and running multi-container Docker applications.

For more information on Docker Compose, visit the [Docker Compose docs]()

## Building An Image With Docker-Compose
This section will discuss how one can build the multi-application image(s), using the `docker-compose` tool.

`docker-compose -f docker-compose.dev.yml build`

This command-line builds the multi-application image from the `docker-compose.dev.yml` file. If the `-f` flag is omitted, it defaults to `docker-compose.yml`.

## Running A Container With Docker-Compose
This section will discuss how one can run the multi-application image, using the `docker-compose` tool.

`docker-compose -f docker-compose.dev.yml up`

This command-line runs the multi-application image from the `docker-compose.dev.yml` file. If the `-f` flag is omitted, it defaults to `docker-compose.yml`.

Note: when this command is ran, it will (re)build - if necessary - and start-up the container afterwards.

## Cleaning Up Containers & Images

### Containers
Before cleaning up any Docker containers, it is recommended that no container(s) are up-and-running. To see if there are any containers that are up-and-running, run the following command-line:

`docker ps`

Note: This command will display a list of up-and-running containers. But, to see all available containers, append the `-a` flag to the command. [Visit the command-line ps docs](https://docs.docker.com/v1.11/engine/reference/commandline/ps/) for more info.

Now, to exit any up-and-running containers, run the following command:
`docker-compose -f docker-compose.dev.yml down`

This command-line exits the multi-application containers from the `docker-compose.dev.yml` file. If the `-f` flag is omitted, it defaults to exiting the containers from `docker-compose.yml`.

Once you have verified that all of the containers are exited, to clean up the exited-containers, runt the following command:

`docker rm $(docker ps --all --filter="status=exited" --quiet)`

Optionally, there's an NPM command that has been made available in this project for convenience purposes:
`npm run docker-rm-old-containers`

### Images
Having too many stored images can have an impact on your storage space. One way to alleviate this is by removing dangling images. To remove dangling images, run the following command:

`docker rmi $(docker images --filter="dangling=true" --quiet)`

Optionally, there's an NPM command that has been made available in this project for convenience purposes:
`npm run docker-rm-dangling-imgs`

### Both

Finally, for convenience purposes, this project provides an NPM command that cleans up both the exited-containers and the dangling-images: `npm run docker-cleanup`

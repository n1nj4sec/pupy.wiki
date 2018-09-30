# Installing Pupy via Docker Compose:

The recommended way to install Pupy is via Docker Compose. With with compose, it should be possible to run Pupy on any Docker-supported platform.

> Docker is a software platform that allows you to build, test, and deploy applications quickly. Docker packages software into standardized units called containers that have everything the software needs to run including libraries, system tools, code, and runtime. Using Docker, you can quickly deploy and scale applications into any environment and know your code will run.

## Docker Supported Platforms:
- Windows 10
- Mac
- CentOS
- Debian
- Fedora
- Ubuntu

We only maintain installation instructions for Debian-based Linux hosts. Please adapt these instructions for all other platforms. 

For the most current information, please reference [Docker's official supported platforms](https://docs.docker.com/install/#supported-platforms).

## Installation:
1. Clone the repository.
    - Until compose support is merged upstream, please clone https//github.com/Strazzom/pupy.
2. Install all dependencies and configure environment.
    - `./install.sh`
3. Start pupy.
    - Run `./pupy_start_compose.sh` from the pupy subdirectory.

# Docker usage:
## Temporarily exiting the Docker container shell

To detach from the current container:
- Hit Ctrl+p and Ctrl+q

To attach to the container again:
- Type `docker attach pupy`

## Shutting down Pupy

If you would like to safely shut down the Pupy server and Docker container, please do the following:
1. Type `exit` in Pupy shell.

Alternatively:
1. Hit Ctrl+p and Ctrl+q to escape the docker container shell.
2. Type `docker stop pupy` to shutdown the container.

## Starting Pupy
1. `docker start -ai pupy`

# Additional notes:

These instructions are only a brief overview of some of the possible docker commands and configurations. If you are not familiar with the platform, it is highly recommended to review the [documentation](https://docs.docker.com/get-started/).

## Docker Compose

In the future, installation will be highly automated via Docker Compose.
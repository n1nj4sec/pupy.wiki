# Installing Pupy via Docker Compose:

The recommended way to install Pupy is via Docker Compose. With compose, it should be possible to run Pupy on any Docker-supported platform.

> Docker is a software platform that allows you to build, test, and deploy applications quickly. Docker packages software into standardized units called containers that have everything the software needs to run including libraries, system tools, code, and runtime. Using Docker, you can quickly deploy and scale applications into any environment and know your code will run.

## Docker Supported Platforms:
- Windows 10
- Mac
- CentOS
- Debian
- Fedora
- Ubuntu

We only maintain installation instructions for Debian 9 and Kali Linux hosts. Please adapt these instructions for all other platforms.

For the most current information, please reference [Docker's official supported platforms](https://docs.docker.com/install/#supported-platforms).

## Installation:
1. Clone the repository.
    - Until compose support is merged upstream, please clone [this repository](https//github.com/alxchk/pupy).
2. Install all dependencies and configure environment.
    - `./install.sh`
        - Note: For unsupported operating systems, please adapt the install script to download and install dependencies for your platform.
3. Start pupy.
    - Run `./start-compose.sh` from the pupy subdirectory.
        - Note: If you receive [this](https://techoverflow.net/2017/03/01/solving-docker-permission-denied-while-trying-to-connect-to-the-docker-daemon-socket/) error, you need to log out and back in. This will only happen right after installation.

# Compose usage:
## Temporarily exiting the Docker container shell

To detach from the current container:
- Hit `Ctrl+pq`

To attach to the container again:
- Type `docker attach pupy`

## Shutting down Pupy

If you would like to safely shut down the Pupy server and Docker container, please do the following:
1. Type `exit` in Pupy shell.

Alternatively:
1. Hit `ctrl+pq` to escape the docker container shell.
2. Type `docker stop pupy` to shutdown the container.

## Starting Pupy
1. `./pupy_start_compose.sh`

# Additional notes:

These instructions are only a brief overview of some of the possible docker commands and configurations. If you are not familiar with the platform, it is highly recommended to review the [documentation](https://docs.docker.com/get-started/).
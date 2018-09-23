# Installing Pupy via Docker:

The recommended way to install Pupy is via Docker. With Docker, it should be possible to run Pupy on any Docker-supported platform.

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
1. Download the Docker installer script with: `curl -fsSL https://get.docker.com > docker_installer.sh`
2. Before executing the file, please verify that the content has not been tampered with in transit, as there is no automatic integrity checking.
3. As root, run: `chmod +x && ./docker_installer.sh`
4. (Optional) If you wish to be able to execute Docker as a user other than root, run: `usermod -aG docker user`
5. Once the Docker installation completes, run `docker pull alxchk/pupy:unstable` to pull the Pupy docker image.
6. Create projects folder. `mkdir -p /tmp/projects`.
7. Start pupy in a Docker container: 
```docker run -it --entrypoint /opt/pupy/pupysh.py -w /projects -v /tmp/projects:/projects -u pupy --name pupy -p 443:8443 alxchk/pupy:unstable```.
Please note, that **-p 443:8443** specification of port mappings. You **can/should** change them according to your setup, permissions and so on.
8. Set your external IP. `config set -w pupyd external YOUR_REAL_IP_HERE`. Docker uses own private network, so it may help pupy to provide correct defaults.
9. Provide a password to encrypt configuration when prompted.
10. You have now successfully installed Pupy.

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
1. `docker start pupy`
2. `docker attach pupy`

# Additional notes:

These instructions are only a brief overview of some of the possible docker commands and configurations. If you are not familiar with the platform, it is highly recommended to review the [documentation](https://docs.docker.com/get-started/).

## Docker Compose

In the future, installation will be highly automated via Docker Compose.
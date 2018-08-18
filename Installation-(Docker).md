# Installing Pupy via Docker:

The recommended way to install Pupy is via Docker. With Docker, it should be possible to run Pupy on any Docker-supported platform.

> Docker is a software platform that allows you to build, test, and deploy applications quickly. Docker packages software into standardized units called containers that have everything the software needs to run including libraries, system tools, code, and runtime. Using Docker, you can quickly deploy and scale applications into any environment and know your code will run.

# Docker Supported Platforms:
- Windows 10
- Mac
- CentOS
- Debian
- Fedora
- Ubuntu

We only maintain installation instructions for Debian-based Linux hosts. Please adapt these instructions for all other platforms. 

For the most current information, please reference [Docker's official supported platforms](https://docs.docker.com/install/#supported-platforms).

# Installation:
1. Download the Docker installer script with: `curl -fsSL https://get.docker.com > docker_installer.sh`
2. Before executing the file, please verify that the content has not been tampered with in transit, as there is no automatic integrity checking.
3. As root, run: `chmod +x && ./docker_installer.sh`
4. (Optional) If you wish to be able to execute Docker as a user other than root, run: `usermod -aG docker user`
5. Once the Docker installation completes, run `docker pull alxchk/pupy:unstable` to pull the Pupy docker image.
6. Start pupy in a Docker container: `docker run -it --entrypoint bash --name pupy -p 8443:8443 alxchk/pupy:unstable`
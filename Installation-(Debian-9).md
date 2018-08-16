# High level overview

To use pupy three major parts required:
1. Management software (server side) - **pupysh**
2. Agent software (client side) - pupy/payload_templates/*pupy*.*
3. Python libraries for various OS/CPU combinations - pupy/payload_templates/*OS*-*CPU*.zip

(1) written in python, so only python extensions and C libs/headers required to build them should be installed.

(2) and (3) should be built using special [environment](https://github.com/alxchk/docker-old-tc) to be able to work with wide ABI combinations. The environment requires docker.

## Docker

**Next commands should be executed with user root.**

[Original instructions](https://docs.docker.com/install/linux/docker-ce/debian/#set-up-the-repository).

The actual username should be used instead of `user` argument.

```
apt-get install apt-transport-https ca-certificates curl gnupg2 software-properties-common
curl -fsSL https://download.docker.com/linux/debian/gpg | apt-key add -
add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/debian $(lsb_release -cs) stable"
apt-get update && apt-get install docker-ce
usermod -aG docker user
```

## pupysh system-wide dependencies

**Next commands should be executed with user root.**

```
apt-get install git libssl1.0-dev libffi-dev python-dev \
	python-pip tcpdump python-virtualenv
```

## pupy setup 

**Next commands should be executed with non-root user.**

The script `pupy/create-workspace.py` will create virutalenv in selected folder (pupyws in our example).
The script also will create symlinks to pupysh at `~/.local/bin`.

```
git clone --recursive https://github.com/alxchk/pupy
cd pupy && ./create-workspace.py pupyws
```

After sucessfull deployment pupy can be used in next ways:
1. `export PATH=$PATH:~/.local/bin; pupysh`
2. `pupyws/bin/pupysh`
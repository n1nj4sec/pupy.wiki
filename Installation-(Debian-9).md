# High level overview

Three major components are required to use Pupy:
1. Management software (server side)
     - `pupysh`
2. Agent software (client side)
     - `pupy/payload_templates/*pupy*.*`
3. Python libraries for various OS/CPU combinations
     - `pupy/payload_templates/*OS*-*CPU*.zip`

(1) The server is written in python, so only the python extensions and C libraries/headers required to build them should be installed.

The agent (2) and OS/CPU Python libraries (3) should be built using a special [environment](https://github.com/alxchk/docker-old-tc) to be able to work with many ABI combinations. The environment requires docker.

## Docker
The original instructions that these are based on can be found [here](https://docs.docker.com/install/linux/docker-ce/debian/#set-up-the-repository).

The following commands should be executed as the root user:

```
apt-get install apt-transport-https ca-certificates curl gnupg2 software-properties-common
curl -fsSL https://download.docker.com/linux/debian/gpg | apt-key add -
add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/debian $(lsb_release -cs) stable"
apt-get update && apt-get install docker-ce
```

For the following command, the actual username should be substituted for `<username>`.

```
usermod -aG docker <username>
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
# Overview:

This is a bug testing report dealing with Qubes specific issues from #639 on the main project and #2 on the alxchk fork.

There are two issues:


1. `[+] Build sources-linux with toolchain alxchk/tc-linux64` fails with the error described in the issues. This is universal across Qubes versions.
2. The VM crashes when it gets to "installing python packages". This may or may not be Qubes 3.2 specific.

Note: This page is a work in progress. _Do not delete._
Note 2: After each crash, VM was rebooted.

# Exact steps to replicate environment:

- Create fully updated Debian 9 Qubes PV VM with a docker install on Qubes 3.2.
- Install dependencies from the [installation page](https://github.com/n1nj4sec/pupy/wiki/Installation-(Debian-9)) for Debian 9.
- Clone repository with: `git clone --recursive https://github.com/alxchk/pupy`

# Testing:

1. CD to cloned repo and run: `./create-workspace.py pupyws`

Result: 

```
user@pupy-testbedV2:~/pupy$./create-workspace.py pupyws
[+] Pupy at /home/user/pupy
[+] Compile common templates
/home/user/pupy

[+] Build sources with toolchain alxchk/tc-windows
[+] Install python packages
```

Followed by the VM crashing.

2. Replaced line 20 in `pupy/client/sources-linux/build-docker.sh` with `strace -ff -o python-log $PYTHON -m pip install --upgrade pip`.
3. Run: `./create-workspace.py pupyws`

Result:
- `client/sources/build-docker.sh: 20: client/sources/build-docker.sh: strace: not found`
- However, install runs normally for a bit before the next crash.

4. Run `sudo apt install strace`
5. Run: `./create-workspace.py pupyws`

Result: Same as last result.

6. Change strace to /usr/bin/strace in line 20 from `pupy/client/sources-linux/build-docker.sh`.

Result:
- `client/sources/build-docker.sh: 20: client/sources/build-docker.sh: strace: not found`
- Install runs normally for a bit before the next crash (slightly longer this time).

Note: Change to `client/sources/build-docker.sh` is meant to solve issue 1. Does not solve crashing issue.

7. Run `qvm-prefs -s <vm-name> kernelopts "nopat vsyscall=emulate"` from Dom0 to enable vsyscall in VM.
8. Revert changes to `client/sources/build-docker.sh`.
9. Run: `./create-workspace.py pupyws`

Result:
- Crash

10. Run `qvm-prefs -s <vm-name> kernelopts "nopat nokaslr vsyscall=emulate"`
11. Run: `./create-workspace.py pupyws`

Result:
- Crash

12. Disable dynamic memory balancing for VM and set RAM to 2048MB.
13. Run: `./create-workspace.py pupyws`

Result:
- Crash (much faster this time)

14. Reboot computer (host).
15. Run: `./create-workspace.py pupyws`

Result:

```
[+] Build sources with toolchain alxchk/tc-windows
ERRO[0002] error waiting for container: context canceled 
Error response from daemon: id already in use
Traceback (most recent call last):
  File "./create-workspace.py", line 168, in <module>
    main()
  File "./create-workspace.py", line 78, in main
    ], env=env, cwd=os.path.join(args.pupy_git_folder, 'client'))
  File "/usr/lib/python2.7/subprocess.py", line 186, in check_call
    raise CalledProcessError(retcode, cmd)
subprocess.CalledProcessError: Command '['/home/user/pupy/client/build-docker.sh']' returned non-zero exit status 1
```

16. `docker container prune`
17. Run: `./create-workspace.py pupyws`

Result:
- Crash

18. Run: `./create-workspace.py pupyws` again.

Result:

- Crash

19. Increase private storage size by 6GB, system storage size by 4GB, and RAM by 2GB.
20. Run: `./create-workspace.py pupyws`

Result:

- Crash

21. `sudo apt-get install openjdk-8-jre`
22. `./create-workspace.py pupyws`

Result:

- Crash

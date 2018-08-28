This is documenting how to replicate the steps I took to set up Pupy in a Debian 9 x64 VM.

WIP:

1. Download the 64 bit Debian stable image from osboxes.org
2. Extract it.
3. Create new virtual machine and use the VDI file you downloaded as the disk.
4. Set RAM to 2048MB
5. Enable PAE/NX in the virtual machine processor settings.
6. Boot machine (default password: "osboxes.org", all accounts.)
7. Run `apt update && apt upgrade` as root. (You may need to kill hung auto update processes, do `ps -aux | grep apt` for the list, kill as needed).
8. Edit apt sources to install from mirror (broken on VM from osboxes)
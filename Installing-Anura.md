## Installing Anura

> [!IMPORTANT]  
> Anura will not build on Windows. Please use a Linux VM or WSL.

### Easy Install (When in a codespace)

-   Run `bash codespace-basic-setup.sh`

**NOTE**: If you are not in a codespace skip to the regular installation steps.

**NOTE**: This does NOT build RootFS.

### Installation

-   Make sure you have `rustup` and run the command: `rustup target add wasm32-unknown-unknown`
-   You also need to have a C compiler, inotifytools and a decent version of java installed
-   Clone the repository with `git clone --recursive`
-   Then, `make all`

*   NOTE: You can use `make all -B` instead if you want to force a full build.

### Building ROOTFS

-   Make sure you have `Docker` installed and running.
-   Run `make rootfs`
-   Make sure to add yourself to the Docker group using `usermod -a -G docker $USER`
-   (Special Use Case) In the event that you should need to override/manually add the initrd and kernel, remember to keep track of the file names of initrd and vmlinuz in build/images/debian-boot/. Then, copy them to the Anura root directory and rename them to initrd.img and bzimage respectively.(See the extended instructions [here](./documentation/Kernel_Override.md).)


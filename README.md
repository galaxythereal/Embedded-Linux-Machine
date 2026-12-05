# Embedded Linux dev container

A VS Code dev container for embedded Linux and bare-metal Arm work: Ubuntu with
`build-essential`, the GNU Arm Embedded toolchain (`gcc-arm-none-eabi`), QEMU, Git and Python,
plus Docker-in-Docker and the C/C++ and Python extensions.

## Use

1. Install Docker and the VS Code *Dev Containers* extension.
2. Open this folder in VS Code and choose **Reopen in Container**.

`devcontainer.json` builds from Microsoft's Ubuntu base image and installs the toolchain in
`postCreateCommand`. `.devcontainer/Dockerfile` installs the same tools on `ubuntu:22.04` if
you prefer to build the image yourself.

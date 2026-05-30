# docker_prototype

A minimal Go project demonstrating a simple container-like runtime using Linux namespaces and cgroups.

This project creates a child process in new UTS, PID, and mount namespaces, chroots into a provided `ubuntu-rootfs` filesystem, mounts `/proc`, and writes the process into a `pids` cgroup.

## Requirements

- Linux host system with kernel namespace support
- Root privileges to create namespaces, chroot, mount filesystems, and modify cgroups
- Go toolchain installed (`go`)
- Optional: a Linux VM such as VirtualBox if you want to test this from a non-Linux host

> This project is intended for Linux. If you do not have a native Linux machine, use a Linux VM in VirtualBox or a similar hypervisor.

## Installation

1. Clone or copy the repository into a Linux environment.
2. Install Go if it is not installed:

```bash
sudo apt update
sudo apt install -y golang-go
```

3. Confirm the Go toolchain is available:

```bash
go version
```

4. (Optional) If you are using VirtualBox, create and boot a Linux VM, then copy this project into the VM or mount the project folder into the VM.

## Build

From the project root:

```bash
cd /home/aryan-purohit/Downloads/docker_prototype
go build -o docker_prototype main.go
```

## Usage

Run the program as root to start a container-like child process:

```bash
sudo ./docker_prototype run /bin/bash
```

This will:

- print `Running [...]`
- create a `my-container` cgroup under the pids controller
- launch a `/bin/bash` shell inside new UTS, PID, and mount namespaces
- chroot into `ubuntu-rootfs`
- mount `/proc`

## Testing

1. Build the binary:

```bash
go build -o docker_prototype main.go
```

2. Run the container with a shell:

```bash
sudo ./docker_prototype run /bin/bash
```

3. Inside the shell, verify the namespace isolation:

- Check the hostname:
  ```bash
  hostname
  ```
  It should print `container`.

- Check the PID namespace:
  ```bash
  ps -ef
  ```
  The shell should appear as PID 1.

- Check that `/proc` is mounted:
  ```bash
  mount | grep proc
  ```

4. Exit the shell to return to the host.

## Notes

- The project depends on kernel cgroup support. If `/sys/fs/cgroup/pids` does not exist, the runtime may need a compatible cgroup layout.
- Running as non-root will fail because creating namespaces, chroot, and mounts require elevated privileges.
- If you use a VM, choose a Linux distribution that exposes `/sys/fs/cgroup` properly.


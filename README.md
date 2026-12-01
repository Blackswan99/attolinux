# AttoLinux

*Linux reduced to its functional minimum.*

AttoLinux is an open-source experimental project investigating the smallest source-code footprint of a modern Linux system with interactive shell access, IPv4 networking and SSH.

## Initial target

- Linux LTS, x86-64, single virtual CPU, QEMU/KVM and VirtIO networking
- BusyBox, musl libc, Dropbear SSH with public-key authentication
- Initramfs, static IPv4, Ethernet, ARP, ICMP, TCP and UDP
- No GUI or loadable kernel modules

## Roadmap

1. Establish a reproducible upstream baseline.
2. Minimize kernel configuration and boot a working userspace.
3. Measure compiled source files and source lines (excluding comments and blanks).
4. Remove unnecessary source files and conditional code with regression tests.
5. Investigate architectural simplifications without sacrificing security isolation.

## Acceptance criteria

Every reduction must preserve successful builds, boot, shell, IPv4 connectivity, SSH login and process isolation. Report source footprint, binary size, RAM and boot time separately. Keep upstream security updates traceable.

## Source and build instructions

The [kernel fork](https://github.com/Blackswan99/attolinux-kernel) contains the Linux sources. This repository tracks the build configuration, initramfs setup, QEMU tests and measurement scripts in the workflow files under `.github/workflows/`.

### Build in GitHub Actions

Open [Actions](https://github.com/Blackswan99/attolinux/actions), select a workflow, then choose **Run workflow** on `main` and open the resulting run.

| Workflow | What it builds and checks |
| --- | --- |
| [Kernel baseline](.github/workflows/kernel-baseline.yml) | `x86_64_defconfig` reference and source count |
| [Tiny kernel smoke test](.github/workflows/kernel-tiny.yml) | `tinyconfig` kernel, BusyBox shell and ICMP over VirtIO IPv4 in QEMU |
| [Tiny kernel SSH test](.github/workflows/kernel-ssh.yml) | Tiny kernel, Alpine BusyBox and Dropbear, and public-key access to a non-root PTY shell in QEMU |

Each run reports the kernel commit, configuration, file counts and image sizes in its job summary. The small report artifact includes the kernel configuration and source inventory. The QEMU workflows also include their test logs.

### Build the reference kernel locally

Run on an x86-64 Ubuntu 24.04 host from a clean working directory.

```bash
sudo apt-get update
sudo apt-get install -y git build-essential flex bison bc libelf-dev libssl-dev

kernel_commit=fa3ff5a9ce6f5ada4510bda0d8b891018a0be4b7
git init kernel
git -C kernel remote add origin https://github.com/Blackswan99/attolinux-kernel.git
git -C kernel fetch --depth=1 origin "$kernel_commit"
git -C kernel checkout --detach FETCH_HEAD
cd kernel
make ARCH=x86_64 x86_64_defconfig
make ARCH=x86_64 -j"$(nproc)" bzImage
```

The local kernel image is `kernel/arch/x86/boot/bzImage` relative to the starting directory. For a local Tiny or SSH build, follow the corresponding workflow steps in order. The SSH workflow additionally uses Docker to prepare the musl-based guest files and OpenSSH to drive the test.

## Status

All measurements below use Linux 6.12.120 at `fa3ff5a9c`.

| Configuration | Compiled C/assembly files | Code lines | `bzImage` bytes | Validation |
| --- | ---: | ---: | ---: | --- |
| `x86_64_defconfig` | 2,922 | 1,789,168 | 13,612,544 | [Reference build](https://github.com/Blackswan99/attolinux/actions/runs/46706722633) |
| `tinyconfig` + shell and IPv4 | 855 | 557,126 | 1,483,776 | [QEMU BusyBox and ICMP test passed](https://github.com/Blackswan99/attolinux/actions/runs/46711724384) |

[SSH test run #2](https://github.com/Blackswan99/attolinux/actions/runs/46717945338) confirmed guest boot, IPv4 and Dropbear public-key authentication. The PTY shell assertion failed. See the [SSH workflow runs](https://github.com/Blackswan99/attolinux/actions/workflows/kernel-ssh.yml) for the latest verification.

`cloc` counts complete compiled C and assembly files, including inactive conditional blocks. Headers, generated sources and host build tools are excluded. The count excludes userspace and represents the measured source footprint of this configuration.

## License

GPL-2.0-only for AttoLinux project code; upstream components retain their own licenses.

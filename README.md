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
| `tinyconfig` + shell, IPv4 and SSH | 908 | 579,573 | 1,573,888 | [QEMU Dropbear public-key login and non-root PTY shell passed](https://github.com/Blackswan99/attolinux/actions/runs/46721063665) |

The compressed SSH test initramfs adds 1,205,980 bytes.

### Minimum tested guest RAM

AttoLinux passed the full SSH test at **20 MiB** of guest RAM after lowering the fixed kernel load address. Both variants used Linux 6.12.120, QEMU (`pc`, TCG), one virtual CPU and the same BusyBox, musl and Dropbear package versions. The check covers boot, IPv4 ICMP, Dropbear public-key authentication and command execution in a non-root PTY shell.

| Fixed kernel load address | Smallest verified guest RAM | Next lower tested size |
| ---: | ---: | --- |
| 16 MiB | 30 MiB, 2/2 passes | 29 MiB, 0/2 passes. QEMU exited before the SSH check. |
| 2 MiB | 20 MiB, 4/4 passes across two runs | 19 MiB, 0/2 passes. Both boots panicked out of memory. |

The kernel configurations differed only in `CONFIG_PHYSICAL_START`. See the [load-address comparison](https://github.com/Blackswan99/attolinux/actions/runs/46727299453) and the [19 MiB confirmation](https://github.com/Blackswan99/attolinux/actions/runs/46730073372/job/142938690651). Each variant passed its 128 MiB control. These values apply to the tested QEMU configuration.

`cloc` counts complete compiled C and assembly files, including inactive conditional blocks. Headers, generated sources and host build tools are excluded. The count excludes userspace and represents the measured source footprint of this configuration.


### Headless IPv4-only kernel

Enable **Compare baseline and headless kernels at a 2 MiB load address** in the SSH workflow to repeat the comparison. The headless profile disables IPv6, virtual terminals and the input, serio and HID subsystems. Both profiles passed the same IPv4 and non-root SSH PTY test at 20 MiB and failed at 19 MiB.

| Profile | Compiled C/assembly files | Code lines | `bzImage` bytes | Lowest verified guest RAM |
| --- | ---: | ---: | ---: | ---: |
| Baseline | 908 | 579,573 | 1,573,888 | 20 MiB |
| Headless | 840 | 514,971 | 1,373,184 | 20 MiB |

The headless kernel saved 200,704 bytes and 64,602 counted code lines. Its compressed kernel and initramfs total 2,579,673 bytes. See the [comparison run](https://github.com/Blackswan99/attolinux/actions/runs/46736730733).

### Gzip-only initramfs support

Select **Compare headless kernels with and without extra initramfs decoders** in the SSH workflow. Both profiles use the 2 MiB kernel load address and the same gzip-compressed initramfs layout. The `headless-gzip` profile disables bzip2, LZMA, XZ, LZO, LZ4 and Zstandard decoding for external initramfs archives. The kernel image itself still uses XZ.

| Profile | Compiled C/assembly files | Code lines | `bzImage` bytes | Lowest verified guest RAM |
| --- | ---: | ---: | ---: | ---: |
| Headless | 840 | 514,971 | 1,373,184 | 20 MiB |
| Headless, gzip-only initramfs | 814 | 504,641 | 1,307,648 | 20 MiB |

The gzip-only profile saves 64 KiB of compressed kernel size. The kernel and initramfs total 2,514,136 bytes. Both profiles passed twice at 20 MiB and failed twice at 19 MiB. See the [decoder comparison run](https://github.com/Blackswan99/attolinux/actions/runs/49611524575).

## License

GPL-2.0-only for AttoLinux project code; upstream components retain their own licenses.

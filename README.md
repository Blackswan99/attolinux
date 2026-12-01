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

## Status

Phase 0: project initialization. No minimum footprint has been measured yet.

## License

GPL-2.0-only for AttoLinux project code; upstream components retain their own licenses.

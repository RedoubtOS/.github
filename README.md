# RedoubtOS

RedoubtOS is a self-hosted NAS operating system. It updates through A/B
slots with automatic rollback when an update fails, runs on a read-only
base system, and is built with Buildroot, systemd-repart, RAUC, and GRUB.
RedoubtOS is pre-alpha and actively developed.

This repository is the organization profile for RedoubtOS on GitHub.

## Repository map

- [builder](https://github.com/RedoubtOS/builder) — image builder:
  reproducible Buildroot-based images for x86_64 and aarch64.
- [redoubtd](https://github.com/RedoubtOS/redoubtd) — control plane:
  Go daemon and Preact UI for storage, shares, and A/B updates.

Additional private repositories exist.

## Status

Pre-alpha. No released images yet. Expect rough edges; the project is
under active development and interfaces are not stable yet.

## Contact

- Email: security@redoubtos.org — transitional contact alias until the
  domain email is live.
- GitHub issues in each repository.

## License

Each repository carries its own license (GPL-2.0 / GPL-3.0). See the
LICENSE file of the repository you are interested in.
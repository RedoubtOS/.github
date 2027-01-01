# RedoubtOS

RedoubtOS is an open, lightweight, immutable NAS operating system for small home servers. It keeps the system base read-only, uses A/B whole-system updates with automatic rollback, and provides storage and share management through one control plane.

## Get RedoubtOS

For download and installation guidance, visit the official [RedoubtOS website](https://redoubtos.org/) and its [download page](https://redoubtos.org/download/). Back up the target disk before installing an image; installation replaces the whole disk.

## Sources

Source code is maintained in the [RedoubtOS GitHub organization](https://github.com/RedoubtOS), including:

- [builder](https://github.com/RedoubtOS/builder) — Buildroot-based image builder.
- [redoubtd](https://github.com/RedoubtOS/redoubtd) — control-plane daemon and web UI.

## Contributing

Start with the repository's `README.md` and its contribution guide, if one exists (`.github/CONTRIBUTING.md`). The `site` and `updates` repositories keep their contribution rules in `README.md`.

Fork or clone the relevant repository, create a focused branch, make the change with relevant tests, and open a pull request. Use signed-off commits (`git commit -s`) in accordance with the [Developer Certificate of Origin](https://developercertificate.org/), and follow the repository's review instructions. Do not force-push `main`.

## General contact

- Project contact: [contact@redoubtos.org](mailto:contact@redoubtos.org).

## Security and Code of Conduct

- Security reports: [security@redoubtos.org](mailto:security@redoubtos.org). Do not post confidential vulnerability reports in public GitHub issues.
- Code of Conduct concerns: [coc@redoubtos.org](mailto:coc@redoubtos.org).

## Licenses

The [MIT LICENSE](../LICENSE) applies only to this repository's original organization profile and applicable project templates; it does not relicense third-party materials or RedoubtOS components. Each RedoubtOS component has its own license: see the [RedoubtOS license page](https://redoubtos.org/license/) and the `LICENSE` file in the relevant component repository.

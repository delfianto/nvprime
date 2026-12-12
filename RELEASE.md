# nvprime 0.4.3-1

Initial proper Arch Linux package release.

## Install

```bash
sudo pacman -U nvprime-0.4.3-1-x86_64.pkg.tar.zst
```

## Package

- Package: `nvprime`
- Version: `0.4.3-1`
- Architecture: `x86_64`
- Installs: /usr/bin/nvprime and /usr/bin/nvprimed
- Package group: `tc`

The package belongs to the `tc` group. To hold these locally built packages at their
installed version, add this to `/etc/pacman.conf`:

```ini
IgnoreGroup = tc
```

## Contents

- Installs the `nvprime` client and the privileged `nvprimed` D-Bus daemon.
- Ships the systemd unit, D-Bus policy, and `/etc/nvprime.toml`; local config edits survive upgrades.

## Notes

See docs/installation.md for migration from a previous source install.

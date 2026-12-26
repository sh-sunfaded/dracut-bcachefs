# dracut-bcachefs

A dracut module for booting Void Linux from a bcachefs root filesystem. bcachefs-tools ships a hook for initramfs-tools but nothing for dracut, and this fills that gap.

> **Tested on one machine only.** Void Linux (musl, x86_64) with kernel 7.2.8 booted from a single-device bcachefs root, using an earlier package revision (0.1.0_2). The current revision has been checked by building images, not by booting. Keep a working initramfs and boot entry before trying it.

## What it does

- Puts the bcachefs kernel module, its dependencies, the bcachefs tools and the udev rule into the initramfs.
- Stops the dracut run if the target kernel has no bcachefs module, for example after a failed DKMS build. Otherwise you could end up with an image that cannot mount your root.

## Install

You need a local checkout of [void-packages](https://github.com/void-linux/void-packages).

```sh
git clone https://github.com/sh-sunfaded/dracut-bcachefs
cd dracut-bcachefs
./scripts/sync-to-void-packages.sh /path/to/void-packages
cd /path/to/void-packages
./xbps-src pkg dracut-bcachefs
sudo xbps-install --repository=hostdir/binpkgs dracut-bcachefs
```

Then build the initramfs and check that bcachefs is in it before you point your bootloader at it.

```sh
sudo dracut --force --kver <version> /boot/initramfs-<version>.img
lsinitrd /boot/initramfs-<version>.img | grep -i bcachefs
```

## Known issues

- **`root=UUID=` may be wrong.** On the test machine, dracut's hostonly mode stored a different UUID from the one needed to boot. Building with `--no-hostonly-cmdline` and setting `root=` in the bootloader worked.
- **Every new kernel needs its own bcachefs module.** If dracut stops with a missing-module error, fix the DKMS build first.
- **Not tested:** multi-device or encrypted roots, booting on glibc, and other distributions.

The full test record, including kernel versions and remaining gaps, is in [docs/verification.md](docs/verification.md).

## Repository layout

| Path | Contents |
|---|---|
| `module.d/70bcachefs/` | The dracut module |
| `xbps/dracut-bcachefs/` | Void package template |
| `scripts/` | Copies the module and template into void-packages |
| `contrib/` | Helper for deploying to an ESP with the Sprout bootloader (never run end to end) |
| `patches/` | Patch for building bcachefs-tools on musl |

This is an independent project for personal and research use. Changes are not submitted upstream.

## License

[GPL-2.0-or-later](LICENSE), same as dracut. The structure follows dracut's own btrfs and dm modules.

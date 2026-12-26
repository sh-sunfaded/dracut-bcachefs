# Verification record

See the [README](../README.md) for an overview and installation.

## Verified configuration

One machine, one setup. This is not a compatibility guarantee.

musl (initramfs booted):

| Item | Version |
|---|---|
| OS | Void Linux (musl), x86_64 |
| Kernel | 7.2.8_1 |
| bcachefs module | v1.39.6-2-g772d5cd02021 (DKMS, built from upstream master) |
| bcachefs-tools (in initramfs) | 1.36.1_1 (Void package) |

- An initramfs built with `--add bcachefs --no-hostonly-cmdline` booted
  a bcachefs root read-write with `version_upgrade=none`. That image was
  built with package revision 0.1.0_2, before the missing-module check
  existed.
- Revision 0.1.0_3 (with the check), tested by building into /tmp only:
  - Kernel with a bcachefs module (7.2.8_1): the build succeeds, logs
    the module version, and the image contains bcachefs.ko.zst.
  - Kernel without one (7.2.7_1): dracut stops with
    "installkernel failed in module bcachefs", exits 1, and writes no
    image.

Other kernels on the same musl host (initramfs build only, written to /tmp,
not booted):

| Kernel | bcachefs module | Result |
|---|---|---|
| 7.2.3_1 | v1.39.4-39-g42cb08fe01fa | build succeeds, image has the module and its dependencies |
| 6.18.52_1, 6.18.53_1, 6.18.54_1 | 1.36.1 | build succeeds, image has the module and its dependencies |
| 6.18.49_1, 7.2.0_1, 7.2.6_1, 7.2.7_1, 7.3.0-rc4_1+ | none | dracut stops with "no bcachefs module found", exit 1, no image |
| 6.18.50_1 | file present (v1.39.4-39-g42cb08fe01fa) but absent from modules.dep | dracut stops with "bcachefs.ko exists ... but is not in its module index (try: depmod -a)", exit 1, no image |

glibc (initramfs build only, not booted):

| Item | Version |
|---|---|
| OS | Void Linux (glibc) in a Bedrock stratum, x86_64 |
| dracut | 112_1 |
| Kernel / module | 7.2.8_1, v1.39.6-2-g772d5cd02021 (shared /lib/modules) |
| bcachefs-tools | 1.36.1_1 (Void package) |

- The module directory was copied into the stratum by hand (identical to
  this repository); the xbps package was not built on glibc.
- Kernel with a bcachefs module (7.2.8_1): the build succeeds and the image
  contains bcachefs.ko.zst, its module dependencies (raid6_pq, xor,
  lz4hc_compress, libchacha, libpoly1305), /usr/bin/bcachefs, the
  fsck/mount symlinks, the udev rule, the timeout hook, and every library
  `ldd` lists for bcachefs.
- Kernel without one (7.2.7_1): dracut stops with
  "installkernel failed in module bcachefs", exits 1, writes no image.

## Notes

- `--no-hostonly-cmdline` does not write `rd.driver.pre=bcachefs` into
  the image. If you use that option on a machine slow enough to hit the
  race the btrfs module guards against, add `rd.driver.pre=bcachefs` to
  the bootloader's kernel options.
- In hostonly mode, dracut stored `root=UUID=` as bcachefs's sub-UUID on
  the verified machine, while booting uses the primary UUID. The
  workaround used was `--no-hostonly-cmdline` with `root=` set in the
  bootloader. The cause was not traced into dracut itself.
- A new kernel needs a bcachefs module built for it. If the DKMS build
  fails, the initramfs build now stops; fix the DKMS build first.
- Running dracut inside a Bedrock stratum also pulls Bedrock's
  /bedrock/cross stubs and firmware into the image (seen on both musl and
  glibc). The image that booted on musl contains them too.
- Module paths differ between kernels: on 6.18.x raid6_pq and xor are under
  lib/raid6/ and crypto/, on 7.2.x under lib/raid/raid6/ and lib/raid/xor/.
  The dependencies are resolved by module name, so the module itself does not
  care; scripts that grep paths must not hardcode them.
- A kernel whose bcachefs.ko is on disk but missing from modules.dep (as with
  6.18.50_1 here) is treated like a missing module: dracut resolves modules
  through that index, so the build would otherwise produce an image without
  the module. Running `depmod -a <kernel>` would index it; this was not done
  for the kernel above.

## Not verified

- Booting an initramfs built with revision 0.1.0_3. An image built with it
  was compared with the image that booted: the bcachefs binary, module,
  udev rule and timeout hook have identical SHA-256 prefixes (first 16 hex
  digits). The only differences found were 8 unversioned lib*.so symlinks
  (the two checked, libblkid.so and libaio.so, belong to -devel packages)
  and device-node timestamps. The booted image and this one were both
  built before the comment edits in module.d/.
- Booting an initramfs built on glibc.
- Building the xbps package on a glibc host.
- Whether an existing /boot/initramfs-<version>.img survives intact when
  the missing-module check aborts a run, and how the Void kernel-install
  hook behaves in that case.
- Multi-device and encrypted bcachefs roots.
- Whether the timeout hook ever runs in practice (it is in the image;
  no boot has hit the timeout).
- Booting with a bcachefs-tools newer than 1.36.1 inside the initramfs.
- Other distributions.

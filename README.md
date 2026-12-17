# Mali Bifrost kernel driver

This is the Arm Mali Bifrost kbase kernel driver, release `g29p1-12eac0`, taken from
the [Rockchip Linux kernel](https://github.com/rockchip-linux/kernel)
(`drivers/gpu/arm/bifrost`, branch `develop-6.12`) and modified to build
as an external module against mainline kernels.

It exposes the `/dev/mali0` device with the kbase 11.x (job manager) user/kernel
interface, for the proprietary Mali userspace libraries (for example the Rockchip g24p0 libraries for the Mali-G31 and Mali-G52).

Supported GPUs: Mali-G31, G51, G52, G71, G72, G76, the job manager Valhall
GPUs such as the Mali-G57 (and the Midgard GPUs still supported by this
driver version).

## Changes compared to the Rockchip kernel

- The Rockchip vendor kernel hooks (OPP selection, system monitor) are
  only used when `CONFIG_ROCKCHIP_OPP` is enabled. On other kernels the
  generic `devicetree` platform is used, with the OPP core scaling the
  clock and the `mali` supply.
- The default configuration of out-of-tree builds is set by `Kbuild`
  (see `drivers/gpu/arm/bifrost/Kbuild.defaults`).
- The reset lines of the GPU node (`resets`) are deasserted, as needed
  by the Allwinner SoCs.
- The `arm,mali-valhall-jm` compatible of the mainline device trees, used
  for the Mali-G57 of the Allwinner A523, is supported.
- Compatibility with Linux 4.9 to 7.3.

The kernel tree layout is kept, to make it easy to compare with and to
update from the Rockchip kernel.

## Status

Build-tested on arm64 with Linux 4.9, 4.14, 4.19, 5.4, 5.10, 5.15, 6.1, 6.6,
6.12, 6.18 and 7.3 and, for 4.9, 5.4 and 7.3, on arm. **Not tested on
hardware yet.**

Page migration is not available with Linux 6.17 and later.

## Kernel configuration

The kernel needs `CONFIG_PM_DEVFREQ`, `CONFIG_DEVFREQ_THERMAL`,
`CONFIG_DEVFREQ_GOV_SIMPLE_ONDEMAND` and `CONFIG_DMA_SHARED_BUFFER`.

The mainline DRM driver for the same GPUs (`CONFIG_DRM_PANFROST`) must be
disabled or not loaded, as it binds to the same device tree node.

## Device tree

The mainline device tree binding is used: [arm,mali-bifrost.yaml](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/devicetree/bindings/gpu/arm,mali-bifrost.yaml).

## Build and installation

```
make KDIR=<linux build directory> ARCH=<arm|arm64> CROSS_COMPILE=<prefix>
make KDIR=<linux build directory> INSTALL_MOD_PATH=<target directory> modules_install
```

The module is `bifrost_kbase.ko`.

## License

GPL-2.0, see `LICENSE`.

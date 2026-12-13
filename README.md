# meta-edgefirst-nxp

EdgeFirst support for NXP's own i.MX boards: the i.MX 8M Plus EVK and FRDM, and the i.MX 95 EVK, FRDM and FRDM Pro. It builds on [meta-edgefirst](https://github.com/EdgeFirstAI/meta-edgefirst) and [meta-edgefirst-imx](https://github.com/EdgeFirstAI/meta-edgefirst-imx), and is used by the `edgefirst-imx-*` branches of [EdgeFirstAI/yocto](https://github.com/EdgeFirstAI/yocto).

| Layer | Collection | Depends on | Series |
|-------|------------|------------|--------|
| `imx/` | `edgefirst-nxp-imx` | `edgefirst-imx` | walnascar, wrynose |

## imx/

- **Apt updates.** The layer turns `EDGEFIRST_APT_FEED` on and points `edgefirst-apt-config` at the EdgeFirst NXP feed: `EDGEFIRST_FEED_URI ?= "https://repo.edgefirst.ai/nxp"`, keyring `edgefirst-nxp-apt.gpg`. Each branch's `site.conf` sets `EDGEFIRST_VERSION` and `EDGEFIRST_FEED_BSP`; publishing lives in the yocto branch.
- **i.MX 95 19x19 EVK camera.** A `linux-imx` patch adds the `imx95-19x19-evk-os08a20-isp-adv7535` device tree (os08a20 sensor with the NEO ISP, and ADV7535 HDMI), builds it, and copies it to the boot partition. Select it with `fdtfile` in the U-Boot environment.

## License

This layer is licensed under the [Apache License 2.0](LICENSE).

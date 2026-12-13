# meta-edgefirst-nxp

EdgeFirst support for NXP's own i.MX EVK and FRDM boards. Generic EdgeFirst software lives in `meta-edgefirst`, shared i.MX content in `meta-edgefirst-imx`.

## Rules

- Only content specific to NXP's boards or the NXP feed goes here; anything every i.MX vendor can use belongs in `meta-edgefirst-imx`.
- Per-branch values (`EDGEFIRST_VERSION`, `EDGEFIRST_FEED_BSP`) stay in each yocto branch's `site.conf` template.
- Never search `BBLAYERS` for another layer's files.
- Comments say only what the code does. No ticket keys, history or plan vocabulary in anything committed.
- Update `README.md` and `CHANGELOG.md` with every change to the layer's content.

# Pinned kernel DTS include (read-only evidence)

`ipq5018.dtsi` is the **upstream Linux 6.12** file (used by the OpenWrt
25.12 / ImmortalWrt / FanchmWrt lines) and `ipq5018-6.18.dtsi` is the
**upstream Linux 6.18** file (used by the NSS edma line, which needs
`mdio0`/`mdio1`/`prng`/`qpic_bam`/`tsens` labels), both fetched verbatim:

```sh
curl -o reference/kernel/ipq5018.dtsi \
  https://raw.githubusercontent.com/torvalds/linux/v6.12/arch/arm64/boot/dts/qcom/ipq5018.dtsi
curl -o reference/kernel/ipq5018-6.18.dtsi \
  https://raw.githubusercontent.com/torvalds/linux/v6.18/arch/arm64/boot/dts/qcom/ipq5018.dtsi
```

Why it lives here: the port DTS references labels that the kernel base tree
defines but that the OpenWrt tree only re-patches (`xo_board_clk`,
`blsp1_uart1`, …). Without a kernel checkout, `tools/verify_device_patch.py`
cannot tell a typo'd `&label` from a kernel-provided one, so it resolves the
port DTS against the tree's own `patches-<ver>/` **plus** the pinned files
here (the script reads every `*.dtsi` in this directory; a label resolves if
any pinned kernel defines it).

Re-fetch them (and update this note) when a line moves to a newer kernel.

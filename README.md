# OnePlus 9 Pro (LE2120) handoff fixture

This branch contains host-side test data for the `lemonadep` device series.
The kernel pull request has a separate history. None of these files belongs
in a boot partition.

## Source

`lemonadep-stock-redacted.dtb` was captured from `/sys/firmware/fdt` on the
Chinese OnePlus 9 Pro, project 19815. The handset ran ColorOS
`LE2120_13.1.0.100(CN01)` (F.23, Android 13) with the stock 5.4.210 kernel
and root access on slot A. It is the bootloader's live tree, including
the selected overlay, RAM and initrd bounds.

The capture was repacked after dropping `/hypervisor` and
`/chosen/kaslr-seed`. The only boot arguments kept were
`androidboot.prjname`, `androidboot.slot_suffix`, `androidboot.dtb_idx`,
`androidboot.dtbo_idx` and `androidboot.project_codename`. This excludes the
serial number, verified boot metadata and unrelated command-line values.
The original and the redacted capture produce identical handoff output.

## Reproduce

Use the kernel PR checkout, with an arm64 build of `lemonadep` and
`FIXTURE` pointing to a download of this directory. These physical bounds
are for the tested Image. Adjust the end for a different build.

```sh
(cd "$FIXTURE" && sha256sum -c SHA256SUMS)
devices/handoff/test \
    "$OBJDIR/arch/arm64/boot/dts/qcom/sm8350-oneplus-lemonadep.dtb" \
    "$FIXTURE/lemonadep-stock-redacted.dtb" 0xa0080000 0xa3330000
```

The expected exit status is 0, with 11 memory ranges, 27 reservations
and the slot suffix and initrd preserved. The expected status with a
different phone is 2. `handoff.txt` records the built-in board in the first
column and the stock capture in the second. `original` is the private input.
The final six cases are synthetic changes to the public capture.

`build.txt` records the final PR build and `devices/check` run.
`clean-v111.txt` is the separate clean `Image modules dtbs` build from the
device test series before the patches were reordered. Host paths in the
logs are abbreviated to `OBJDIR` and `SRC`.

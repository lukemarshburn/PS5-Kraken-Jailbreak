# artifacts/nexhen — bundled HEN

`bootstrapper.elf` is the PS5 build of **nexHEN v1.10** (`nexHEN-PS5.elf`),
pushed by `host.py` / `Tester/server.py` on **Load HEN**.

| Field | Value |
|---|---|
| Upstream | https://github.com/ItsJokerZz/nexHEN |
| Release | v1.10 (`https://github.com/ItsJokerZz/nexHEN/releases/download/v1.10/nexHEN-PS5.elf`) |
| Size | 2,108,872 bytes |
| SHA-256 | `7ca88ac3bb30e45476188df820c33b652bb245baf06f8c910ea5a714c26e131b` |
| License | GNU GPL v3.0 or later |

The file is the upstream release asset, unmodified and renamed. Verify it with:

```sh
sha256sum artifacts/nexhen/bootstrapper.elf
# 7ca88ac3bb30e45476188df820c33b652bb245baf06f8c910ea5a714c26e131b
```

## Why this HEN, and the ordering requirement

nexHEN needs a kernel exploit but no per-firmware port, so it runs on 14.00/14.10
behind `probe757`/`probe1410`. Its **own** bundled kstuff-ng is the stock upstream
v1.05 build, whose FPKG policy stops at 13.60 (`KSTUFF_FPKG_MAX_FIRMWARE 0x1360`),
and `source/bootstrapper/source/main.cpp` refuses it above that. On 14.x the
FPKG/FSELF patches therefore come from the no-TF **P3 kstuff**
(`../kstuff/kstuff-ng-14.00-notf-fpkgp2-p3.elf`) sent by `host.py` seconds
earlier: it hooks `SYS_mprotect`, so nexHEN's `kernel_patched()` probe succeeds
and nexHEN skips its own copy and writes `/system_tmp/kstuff_done`.

Consequences:

- Keep `AUTO_KSTUFF` on; `--no-kstuff` costs FPKG support.
- Do not load nexHEN over a running AniketosHEN. nexHEN's `stop_other_hens()`
  matches only `etaHEN` and `onion_` prefixes, so Aniketos' daemon survives and
  both HENs fight over ShellUI. One Load HEN per jailbreak.

## Known gaps on 14.10

- FPKG patch install works (EchoStretch/kstuff-ng#89), FPKG **launch** is
  unverified and has been reported failing with `CE-100096-6`.
- Host-side HEN status strings and `artifacts/shellui-reset/shellui-toolbox.elf`
  are Aniketos-shaped; the reset helper's success check falls back to a plain
  liveness probe under nexHEN.

## Updating

Replace `bootstrapper.elf` with a newer `nexHEN-PS5.elf`, update the size and
SHA-256 above and in `bootstrapper.elf.sha256`. Re-check `kKstuffNg` in
`source/bootstrapper/source/main.cpp`: once upstream lists `0x1400`/`0x1410` and
ships a 14.x kstuff, the P3 pre-send becomes optional rather than required.

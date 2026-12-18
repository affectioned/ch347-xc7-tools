# ch347-xc7-tools

Two zero-install Python scripts for working with Xilinx 7-series FPGAs
over a CH347 USB-JTAG dongle:

| Script         | What it does                                                          |
| ---            | ---                                                                   |
| `read-dna.py`  | Read the 57-bit Device DNA. Independent of the running bitstream.     |
| `flash.py`     | Write a `.bin` to the on-board SPI flash via a `bscan_spi` proxy.     |

Both scripts shell out to OpenOCD and share a single `.ch347_runtime/`
cache that's auto-populated on first run from official upstream sources
(a WCH-patched openocd build vendored via kilmu1337/DMA-Flash-Tools, the
`.cfg` scripts that match that build, and quartiq's bscan_spi proxies).
No manual install of OpenOCD, libusb, or proxy bitstreams.

> **Disclaimer — educational / offline use.** These scripts are provided
> for education, personal experimentation, and offline bring-up/repair of
> FPGA hardware you own or are authorized to work on. Reading the Device
> DNA and flashing SPI bitstreams are standard, vendor-documented JTAG
> operations. Use them only on your own devices or where you have explicit
> permission, and in accordance with the licenses of the third-party
> files they download (listed below) and any applicable law. No warranty:
> JTAG/flash operations can brick hardware — you run them at your own risk.

> **Note:** the `.cfg` files come from the same WCH-patched openocd
> build, **not** from openocd-org/openocd mainline. Mainline has no
> `xilinx-xc7.cfg` at all, and its `jtagspi.cfg` uses newer command
> syntax that this build rejects.
>
> **Why an older build?** The newest `WCHSoftGroup/ch347` openocd calls a
> `CH347DLL.DLL` export (`CH347GetSerialNumber`) that the shipping WCH
> driver package doesn't provide, so it dies at init with a bare
> `Jtag_init error` **even when the cable, power, and FPGA are all fine**.
> We pin the older build (0.12.0+dev, 2023-12-29) that only uses exports
> present in the common CH341PAR / CH347 driver package.

## Why this exists

CH347 is a cheap (~$10) USB JTAG dongle that runs at up to 60 MHz —
much faster than the FT2232-class clones — but using it with Xilinx
parts means you have to chase down WCH's patched OpenOCD build, the
right `xilinx-xc7.cfg` / `jtagspi.cfg`, a matching `bscan_spi_xc7a*.bit`
proxy, and figure out the openocd Tcl plumbing yourself. None of that
is hard, but it's all undocumented and the WCH OpenOCD build is hidden
in a subdirectory of an otherwise opaque vendor repo.

These scripts wrap that flow so reading a DNA or flashing a bitstream
is one command and no manual setup.

## Requirements

- **Windows.** The vendored `openocd.exe` is a Windows binary. Linux
  port is a matter of swapping the WCH base URL for a system OpenOCD
  install — PRs welcome.
- **Python 3.8+**, standard library only.
- **CH347 dongle** wired to the FPGA's JTAG header (TCK / TMS / TDI /
  TDO / GND). Bringup tips:
  - On Captain DMA / Squirrel / similar PCIleech-style boards the JTAG
    header is the one **closest to the gold finger** — the other one
    is the FT601 DATA port. Wrong header = silent timeout.
  - The FPGA needs power. On PCIe cards that means either the card is
    seated in a powered slot, or you're feeding it through an external
    12V / 3.3V harness.
- **WCH CH347 driver + `CH347DLL.DLL`** installed:
  <https://www.wch-ic.com/products/CH347.html>
  The WCH openocd build loads `CH347DLL.DLL` (user-mode) at runtime and
  needs the CH347 kernel driver bound to the dongle — CH347 mode 1 (vid
  `1a86` pid `55dd`) has no in-box Windows driver. Device Manager should
  show a `CH347-JTAG` interface after install. Neither piece is
  auto-installable: the DLL is proprietary (not redistributed here) and a
  kernel driver can't be a dropped file. If you'd rather not install the
  package system-wide, you can drop a matching **32-bit** `CH347DLL.DLL`
  into `.ch347_runtime/` (openocd finds it next to `openocd.exe`), but the
  kernel driver still has to be installed. Both scripts print these exact
  steps if the DLL or device is missing.

## Quick start

```bash
git clone https://github.com/affectioned/ch347-xc7-tools
cd ch347-xc7-tools

# Read the silicon DNA
python read-dna.py

# Flash a bitstream sitting next to flash.py
python flash.py

# Flash a bitstream from a custom search dir, recursively
python flash.py --search-dir C:\builds

# Skip auto-detect, point at a specific .bin (still IDCODE-checked)
python flash.py --bitstream C:\builds\latest\top.bin
```

First invocation downloads about 4 MB of vendored binaries + cfgs into
`.ch347_runtime/`. Subsequent runs are instant.

## `read-dna.py`

Reads the 57-bit Device DNA — a per-die unique identifier burned at the
silicon foundry. Useful for per-card licensing / anti-clone protection,
per-die calibration data lookup, or RMA tracking.

```
$ python read-dna.py
Reading DNA over JTAG via CH347...

DNA            : 0x07C6D420441A85C
binary         : 000011111000110110101...

Bake it into your design as a 57-bit constant — e.g.
    parameter [56:0] EXPECTED_DNA = 57'h07C6D420441A85C;
or whatever your build system expects (HDL, Verilog header,
Tcl define, .vh include, etc).
```

JTAG goes straight to the dedicated DNA shift register — independent of
configuration state, so it works even when the running bitstream is
failing to configure or holding the device in reset.

## `flash.py`

Writes a `.bin` to the on-board SPI flash via the FPGA's BSCAN_SPI
proxy. What it does, in order:

1. **Probe** — runs `openocd init; shutdown` (~2 s), parses the JTAG
   IDCODE, maps it to xc7a35t / 75t / 100t / 200t.
2. **Find candidate `.bin`s** — recursively scans every `--search-dir`
   (defaults to the script dir). For each `.bin` it parses out the
   IDCODE the bitstream targets (Type-1 write to register `0x0C`) and
   keeps only ones that match the card. Picks the newest by mtime.
3. **Confirm** — prints the chosen `.bin`, prompts for Enter (accept) /
   paste a different path / Ctrl+C (abort).
4. **Compatibility check** — re-runs the IDCODE compare on the final
   selection (catches a wrong-chip `.bin` pasted at the override
   prompt). **Refuses to flash on mismatch** rather than bricking boot.
5. **Flash** — runs `openocd flash write_image erase ...` against the
   matching `bscan_spi_xc7a<part>.bit` proxy. Runs at 2 MHz JTAG by
   default for headroom on long or noisy cables.

Skip the auto-detect with `--bitstream FILE` if you already know what
you want flashed. The IDCODE check still runs — the script will not
write a wrong-family bitstream regardless of how you point at it.

After flashing, **power-cycle the card** for the new bitstream to load.
JTAG-loaded bitstreams are volatile; the SPI flash boot is what brings
the new firmware live.

### Adding new parts

Edit `CHIP_BY_IDCODE` near the top of `flash.py`. Mask is `0x0FFFFFFF`
(clears the top-nibble silicon revision). Currently shipped:

| IDCODE (masked) | xc7a part |
| ---             | ---       |
| `0x0362D093`    | 35t       |
| `0x03632093`    | 75t       |
| `0x03631093`    | 100t      |
| `0x0363E093`    | 200t      |

You'll also need a `bscan_spi_xc7a<part>.bit` in
[quartiq/bscan_spi_bitstreams](https://github.com/quartiq/bscan_spi_bitstreams)
to back the new entry; the script grabs whichever proxy matches at
flash time.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| `Not find CH347DLL.DLL` | WCH's CH347 package isn't installed — see Requirements. Install it, or drop a 32-bit `CH347DLL.DLL` into `.ch347_runtime/` |
| `CH347 open error` | DLL loaded but no device: kernel driver not bound, dongle unplugged, in use elsewhere, or not in mode 1 (JTAG) |
| `Jtag_init error` (openocd exits at once) | A newer openocd is in `.ch347_runtime/` that wants a `CH347DLL.DLL` export your driver lacks (`CH347GetSerialNumber`). **Not** a hardware fault. Delete `.ch347_runtime/` to restore the pinned build, or update WCH's driver package |
| `openocd timed out after 30s` | CH347 driver missing, JTAG cable on the wrong header, or FPGA not powered |
| `JTAG-DP STICKY ERROR` / wrong IDCODE | Bitstream targets a different chip — `flash.py` will catch this and refuse to write |
| First-run download fails | Behind a corporate proxy / no internet; fetch the missing files manually and drop them into `.ch347_runtime/` |
| Flash "verify failed" mid-write / truncated DNA read | Cable too long or noisy — lower the JTAG speed further (`SPEED_KHZ` in `flash.py`, `adapter speed` in `read-dna.py`) to 1000 |
| `couldn't find an IDCODE write in <foo>.bin` | Not a Xilinx 7-series `.bin`, or it's bit-reversed (`.bit` vs `.bin`), or corrupt |

JTAG speed is 2 MHz in both scripts (`SPEED_KHZ = 2000` in `flash.py`,
`adapter speed 2000` in `read-dna.py`). Higher settings (5–10 MHz) are
possible on short, good cables, but CH347 rounds 10 MHz up to 15 MHz and
can corrupt DR scans / SPI writes on noisy wiring. Raise both if you
want more speed and your cable is clean.

## Where the vendored files come from

| File | Source | License |
| --- | --- | --- |
| `openocd.exe`, `libusb-1.0.dll`, `libhidapi-0.dll` | [kilmu1337/DMA-Flash-Tools](https://github.com/kilmu1337/DMA-Flash-Tools) `Flash Tools/` — an older WCH-patched openocd build (see *Why an older build?* above) | GPL-2.0+ (OpenOCD), LGPL-2.1 (libusb / libhidapi) |
| `xilinx-xc7.cfg`, `jtagspi.cfg` | [kilmu1337/DMA-Flash-Tools](https://github.com/kilmu1337/DMA-Flash-Tools) `Flash Tools/` — cfgs matching that build's command syntax (mainline's don't) | GPL-2.0+ |
| `xilinx-dna.cfg` | [WCHSoftGroup/ch347](https://github.com/WCHSoftGroup/ch347) `OpenOCD_CH347/scripts/fpga` — not in the DMA repo; build-independent (irscan/drscan only) | GPL-2.0+ |
| `bscan_spi_xc7a*.bit` | [quartiq/bscan_spi_bitstreams](https://github.com/quartiq/bscan_spi_bitstreams) | BSD-2-Clause |
| `CH347DLL.DLL` + CH347 kernel driver | [wch-ic.com CH347](https://www.wch-ic.com/products/CH347.html) — **not** auto-downloaded; install once (see Requirements) | WCH proprietary |

These are *cached*, not bundled — the scripts download them on first
run from their canonical upstream URLs. This repo redistributes
nothing; the code in here (the two scripts + this README) is MIT.

## Contributing

PRs welcome — especially:

- Linux / macOS support (system openocd path detection).
- Additional `xc7a*` part IDs.
- Kintex-7 / Virtex-7 / Spartan-7 IDCODE tables.
- Faster JTAG-speed tuning (CH347 can go to 60 MHz; we're conservative
  at 10).

## License

MIT — see [LICENSE](LICENSE). The third-party files this code
downloads are governed by their own upstream licenses (listed above).

# ToDo 📝

## Open questions ❓

- [x] **`&M`**: only in future hmc20 / hmc30 releases (2027+). Documented.
- [x] **Ping**: the usual ping is `&%`, and the answer `&%` is the echo of both characters (RP6 captures). Documented in CLI-Protocol 3.1.
- [x] **`&d`**: format `yy.mm.dd HH:MM:SS` confirmed with a capture (FS-G v2.210).
- [x] **Log timeout**: 10 s, tested (`LogChecksumWaitLimit` = 200 × 50 ms). The 6 s in the old protocol texts is out of date. Documented in CLI-Protocol 3.7.
- [x] **Auto Send** needs the `&=` handshake: tested. Documented in CLI-Protocol 3.9.
- [ ] add a real Auto Send capture (the 2023 example has made-up checksums)
- [x] **UART settings**: 9600 8N1 (older devices) / 115200 8N1 (newer, e.g. with Proteus III), can differ per device. Documented.
- [ ] list of baud rates per device type (optional). Seen so far: BMA2 v2.213 115200, RH2 v2.210 9600, FS-G v2.210 9600
- [x] **`&H`** humidity tag: only `BLO`, `BRC`, `FLSO`, `HGT`, `LFTD`. Documented in CLI-Protocol 3.3.1.
- [x] `&m` capture from an `&H` device: [BLO v2.110](./references/blo-v2.110-captures.md) (standard format) and [LFTD-60 v2.200](./references/lftd60-captures.md) (LFTD format).
- [x] **`<ETX>`** for automatic logs: confirmed with RH2 `&L` / `&S`. Only the 1st record block starts with `<ETX>`; later records start with `No.: n` (no date/time). Documented in CLI-Protocol 3.6.1.
- [x] **LFTD-60 over TCP port 5000**: external serial-to-Ethernet converter (Lantronix / WIZnet) on the UART. Documented in CLI-Protocol 1.3.
- [ ] note the converter settings (port 5000, UART baud rate on the converter side) per installation (optional)
- [x] ~~LFTD-60 v2.xxx~~: that capture was from a **BLO v2.110** device. Renamed.
- [ ] **LFTD**: does newer LFTD firmware also use the special format (`&C` including the echo `m`, no `<TAB>`)? Only v2.200 has been captured.
- [ ] **LFTD-60 v2.200**: is the missing `<CR><LF>` real, or was it removed by the TCP tool? (The checksum including the echoed `m` is confirmed.)
- [x] **RH2 IRT mode**: IRT = infrared temperature. Only a temperature is measured, so `&F` is sent empty. Documented in CLI-Protocol 3.3.2.
- [ ] other devices or modes that send empty tags? (optional)
- [x] **Serial number / command UART**: `&` activates the receiving UART as the command UART, `&&` = activate only, `%` is answered only on the active command UART. Documented in CLI-Protocol 1.3.1 and 3.2.
- [x] **UART architecture** (mobile: FTDI + Bluetooth; BMA2: printer + shared Bluetooth/FTDI; BLO / some LF-TD: serial-to-Ethernet). Documented in CLI-Protocol 1.3.
- [ ] **BMA2 shared UART**: how is the UART shared between Bluetooth and FTDI USB-UART (both in parallel, or switched when Bluetooth connects)? What happens if both send at the same time?
- [ ] which UART is the default command UART after power-up on devices **without** an exposed UART (Bluetooth only)?
- [ ] list of devices with an exposed UART (FTDI / serial-to-Ethernet) vs. internal only
- [x] `"SN: "` prefix: only on `HM9`, `RP1`, `RP4`, `RP6`, `GF2` (customer special versions are not documented here). Documented in CLI-Protocol 3.2.1.

## Documentation 📄

- [x] real captures for `&L`, `&S`, `&C`, `&c`, `BUSY` (RP6, RH2, BMA2)
- [ ] real captures still missing: `&s` (several manual logs), `&#` (repeat), `&!` (abort), timeout error, Auto Send
- [x] `&m` on a current RH device (RH2 v2.210)
- [ ] add an example for `&m` on a current FS3
- [ ] HTerm macro file for the CLI commands (like `hmc-rcp.hts` of the RCP doc)
- [ ] WE Bluetooth LE Terminal examples for the CLI (like `RCP-WEBLE-Terminal-Examples.md`)
- [ ] export HTML / PDF versions (like the RCP doc)
- [ ] table of contents in `CLI-Protocol.md`
- [ ] list of devices with their tags and log columns (FS3, RP6, BMA2, FS-G, RP5, RH …)
- [ ] merge chapter 3 of [RCP-Protocol.md](./references/RCP-Protocol.md) ("CLI Protocol") with this doc, or replace it with a link

## Firmware / code findings 🔧

- [ ] `>` / `<` (change calibration curve) are disabled in hmc20 (`#if 0 && CmdKennlinien`). Remove them from the doc or turn them on again?
- [x] `&c` clears the manual logs (`ResetManLog()`), `&C` clears the automatic logs (`ResetAutLog()`). Confirmed and documented in CLI-Protocol 3.8.

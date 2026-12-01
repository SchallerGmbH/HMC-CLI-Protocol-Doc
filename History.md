# History 📜

## Documentation

| Version | Notes                                                                                 | Date       |
|---------|---------------------------------------------------------------------------------------|------------|
| 0.1     | first draft: merged the old data protocol texts, the RCP doc and firmware Release-26Q4; sources converted to Markdown in `references/` | 26.11.2026 |
| 0.2     | real captures from RP6 v2.210, BMA2 v2.213, BLO v2.110, LFTD-60 v2.200 and RH2 v2.210 (`&m` incl. Bluetooth LE, `&H`, `BUSY`, `&l`, `&l` without logs, `&L`, `&S`, `&c`, `&C`); automatic-log format (`<ETX>`) documented; customer special devices and versions removed (RP6 used as the example device); LFTD format documented | 01.12.2026 |
| 0.3     | UART architecture (FTDI, Bluetooth, serial-to-Ethernet, printer) and command UART (`&`, `&&`, `%`); ping `&%` = echo; RP6 ping / serial-number captures (USB + Bluetooth LE) | 01.12.2026 |

## Protocol / firmware

Reconstructed from the old protocol texts and the hmc20 firmware changelog. Dates are taken from the sources where available.

| When            | Firmware / source                         | Change                                                                 |
|-----------------|-------------------------------------------|------------------------------------------------------------------------|
| ≤ 2009          | humimeter ≤ v1.7 ([legacy ≤ v1.7](./references/legacy-log-transfer-up-to-v1.7.md)) | log transfer starts with `<EOT>`, **no checksum**, no handshake; remote `&l &L &s &S &c &m`; keyboard remote `? q w e r`; `°` sent as `ø` (CP437) |
| 2011 – 2012     | v1.74 ([log transfer](./references/log-transfer-checksum.md)) | log transfer with **checksum `&Txxxx` and handshake `&= / &#`** (timeout documented as 6 s); header starts with `<ENQ>`, blocks with `<SOH>` / `<STX>`; column titles sent in the device language |
| –               | [measure command](./references/measure-command-m.md)       | command `m`: `&S…<TAB>&F…&T…&C<CS>` (checksum tag **`&C`**); `>` = next calibration curve; `c` = user adjustment |
| –               | [measure command Bluetooth](./references/measure-command-m-bluetooth.md) | Bluetooth: command must be sent as **`&m`** (USB: `m`)              |
| –               | LFTD-60 v2.200 ([captures](./references/lftd60-captures.md))       | LFTD format: echo only `m`, `&H`, checksum tag **`&C`** that **includes** the echoed `m`, no `<TAB>` after the serial number, no `<CR><LF>` |
| 2016-04-28      | [FSGO v1.01](./references/fsgo-v1.01-measure-command.md)                                | `&B` bulk density; adjustment result `!` + CC name; prompt `<CR>` → `*` |
| 2016-10-03      | [FSGO v1.02](./references/fsgo-v1.02-measure-command.md)                                | `&W` weight                                                            |
| –               | [BMA](./references/measure-command-m-bma.md)                         | `&B` bulk density, `&A` atro weight; checksum tag **`&T`**             |
| ~2022-07-14     | hmc firmware                              | new handshake command **`&!`**: abort the log transfer and return to the main menu |
| 2023-11-22      | [BMA v2.202](./references/measure-command-m-bma-v2.202.md)           | **`BUSY<CR><LF>`** while measuring, on `&l &L &s &S &c &m`             |
| 2023            | [log transfer 2023](./references/log-transfer-checksum-2023.md)     | **Auto Send** ("Online Senden") documented, with `&=` handshake (the example's checksums are not real) |
| 2024-12-16      | hmc20 Release-25Q1                        | fix: `&m` answer was split into pieces (UART was wrongly treated as a printer) |
| 2025-09         | [BMA2 captures](./references/bma2-log-captures-2025.md)                  | log columns `temp moisture bulk atro`; heating-value variant (`MJ/m³`) |
| 2026-06         | [RCP v0.1](./references/RCP-Protocol.md)           | new binary **RCP** protocol; `SET_CMDMODE` switches CLI ↔ RCP; CLI **`&M`** (`&D &X &n &N`) specified |
| 2026-12-01      | captures: [RP6 v2.210](./references/rp6-v2.210-captures.md), [BMA2 v2.213](./references/bma2-v2.213-captures.md), [BLO v2.110](./references/blo-v2.110-captures.md), [LFTD-60 v2.200](./references/lftd60-captures.md), [RH2 v2.210](./references/rh2-v2.210-captures.md) | confirmed: `&mBUSY`, `&H` with `&T` checksum on BLO v2.110, automatic logs: `<ETX>` only on the 1st record block, records without date/time; RH2 IRT mode: empty `&F` |
| 2026-10-22      | hmc20 Release-26Q4                        | reference firmware for this doc: `& % m &m &d &l &L &s &S &c &C &= &# &!`, `&T` checksum, handshake timeout 200 × 50 ms = **10 s** (tested); no `&M` yet |
| 2027+ (planned) | hmc20 / hmc30 future releases             | CLI **`&M`** (measure long) available                                  |

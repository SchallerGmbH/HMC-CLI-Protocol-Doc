# References 📚

Source material used for the [CLI protocol documentation](../CLI-Protocol.md).
The original text files were converted to Markdown. Their content is unchanged, and they got descriptive file names.

## Protocol descriptions - measured values (`m` / `&m`)

| Reference | Original file | Content |
|-----------|---------------|---------|
| [measure-command-m.md](./measure-command-m.md) | `data protocol_Command_measure.txt` | `m`, value tags, checksum, `>` and `c` |
| [measure-command-m-bluetooth.md](./measure-command-m-bluetooth.md) | `data protocol_Command_measure_Bluetooth.txt` | USB `m` vs. Bluetooth `&m` |
| [measure-command-m-bma.md](./measure-command-m-bma.md) | `data protocol_Command_measure_BMA.txt` | BMA: `&B` bulk, `&A` atro |
| [measure-command-m-bma-v2.202.md](./measure-command-m-bma-v2.202.md) | `data protocol_Command_measure_BMA-v2.202.txt` | BMA v2.202: `BUSY` answer |

## Protocol descriptions - logs

| Reference | Original file | Content |
|-----------|---------------|---------|
| [log-transfer-checksum.md](./log-transfer-checksum.md) | `data protocol checksum_Log.txt` | log format, checksum, handshake `&= &#` |
| [log-transfer-checksum-2023.md](./log-transfer-checksum-2023.md) | `data protocol checksum_Log_2023.txt` | same, plus Auto Send |
| [log-header-example.md](./log-header-example.md) | `1st.txt` | short log header capture |

## Legacy and special versions

| Reference | Original file | Content |
|-----------|---------------|---------|
| [legacy-log-transfer-up-to-v1.7.md](./legacy-log-transfer-up-to-v1.7.md) | `ALT_data protocol humimeter_bis_v17.txt` | firmware ≤ v1.7, no checksum |
| [fsgo-v1.01-measure-command.md](./fsgo-v1.01-measure-command.md) | `Dataprotocol_Cmd_m_FSGO_101.txt` | FS-GO v1.01 (2016) |
| [fsgo-v1.02-measure-command.md](./fsgo-v1.02-measure-command.md) | `Dataprotocol_Cmd_m_FSGO_102.txt` | FS-GO v1.02 (2016), `&W` |

## Captures

Raw capture logs are in [logs/](./logs/).

| Reference | Original files | Content |
|-----------|----------------|---------|
| [rp6-v2.210-captures.md](./rp6-v2.210-captures.md) | `logs/rp6-v2.210-*.log` | RP6: ping `&%`, serial number `&%%` / `&&%` / `%` (USB + Bluetooth LE), `&m` (USB + Bluetooth LE), `&l`, `&l` without logs, `&L`, `&c`, `&C`, with screenshots |
| [bma2-v2.213-captures.md](./bma2-v2.213-captures.md) | `logs/bma2-v2.213-*.log` | BMA2: `&m` (idle, after a measurement), `BUSY`, with screenshots |
| [blo-v2.110-captures.md](./blo-v2.110-captures.md) | `logs/blo-v2.110-*.log` | BLO: `&m` with `&H`, standard format, over TCP |
| [lftd60-captures.md](./lftd60-captures.md) | `logs/lftd60-v2.200-*.log` | LFTD-60 v2.200: `&m` with `&H`, LFTD format (`&C`), over TCP |
| [rh2-v2.210-captures.md](./rh2-v2.210-captures.md) | `logs/rh2-v2.210-*.log` | RH2: `&m`, `&L`, `&S` (automatic logs, `<ETX>`), `&C`, with screenshots |
| [fsg-v2.210-getdate-command.md](./fsg-v2.210-getdate-command.md) | `fsg-v2.210-getdate-command.log` | `&d` on FS-G v2.210, with screenshot |
| [bma2-log-captures-2025.md](./bma2-log-captures-2025.md) | `BMA2-Heizwert/*` | `&l` on BMA2, standard + heating value, text + hex + screenshots ([pics](../pics/)) |

## Related protocol

| Reference | Content |
|-----------|---------|
| [RCP-Protocol.md](./RCP-Protocol.md) | RCP protocol v0.1 (binary successor of CLI), incl. `&M` and protocol detection |

## Firmware

The firmware analysis is based on the **hmc20 firmware Release-26Q4** (22.10.2026). It is company-internal and **not included** here. Modules used: `Command.c` (CLI command parser: `Command()`, `LogsFromPC()`, `MeasureOnDemand()`), `Menue.c` (log output: `OutLiefLog()`, `OutLongLog()`, `DoLog()`, `BUSY`), `Men2HexD.h` (build flags).

---
[⬅ main page](../README.md)

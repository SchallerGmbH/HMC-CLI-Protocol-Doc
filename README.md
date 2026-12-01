# HMC CLI-Protocol-Doc

Documentation of the **classic HMC CLI protocol** (Command Line Interface) of the **Humimeter** (`hmc`) devices by Schaller Messtechnik.

The CLI protocol is ASCII-based. It works over USB, UART/RS232 and Bluetooth, and is used to:

- 📶 **ping** a device and read its **serial number**
- 🌡️ read the **current measured values** (`&m`; `&M` from 2027)
- 📒 read the stored **logs** (`&l`, `&L`, `&s`, `&S`) with a checksum handshake
- 🗑️ **clear** the logs (`&c`, `&C`)

| Document                                   | Content                                                    |
|--------------------------------------------|------------------------------------------------------------|
| ➡️ [CLI-Protocol.md](./CLI-Protocol.md)     | **the protocol documentation** (commands, formats, checksum, examples) |
| 📜 [History.md](./History.md)               | history of the protocol and of this documentation          |
| 📝 [ToDo.md](./ToDo.md)                     | open points and questions                                  |
| 📚 [references/](./references/README.md)    | source material: old protocol texts, captures, RCP doc     |

## Quick start ⚡

Open a terminal (e.g. [HTerm](https://www.der-hammer.info/terminal)) on the device's COM port: **9600 8N1** (older devices) or **115200 8N1** (newer devices, e.g. with Proteus III). The setting can be different on each device. Make sure the device shows the **measure window**.

```
-> &m
<- &m
<- &Shumimeter   3194<TAB>&F79.8&T 28.0°&TF728<CR><LF>
      ───┬──────────────     ──┬──  ───┬───  ──┬───
         serial number      moisture  temp  checksum
```
*(how the checksum is computed: [chapter 2](./CLI-Protocol.md#2-cli-checksum-))*

## Command overview >_

| Command   | Description                                  |
|-----------|----------------------------------------------|
| `&%`      | ping - device echoes `&%` (hex `26 25`)      |
| `&%%` / `&&%` | serial number (activates the command UART first) |
| `%`       | serial number                                |
| `&m`      | measured values (short)                      |
| `&M`      | measured values (long) + date/time + calibration curve - 🔮 hmc20/hmc30 releases 2027+ |
| `&d`      | date + time                                  |
| `&l` `&L` | last manual / automatic log                  |
| `&s` `&S` | all manual / automatic logs                  |
| `&=` `&#` `&!` | log handshake: ok / repeat / abort       |
| `&c` `&C` | clear manual / automatic logs                |

Details: ➡️ [CLI-Protocol.md](./CLI-Protocol.md)

## CLI vs. RCP 🔀

| | **CLI** (classic, this doc) | **RCP** (new) |
|---|---|---|
| format     | ASCII text, `&` + letter                 | binary frames `01 CMD LEN LEN … CS`   |
| checksum   | 16-bit sum, inverted, `&Txxxx`           | 8-bit XOR                             |
| devices    | all HMC1 / HMC2 devices                  | HMC2 firmware with RCP (2026+)        |
| doc        | [CLI-Protocol.md](./CLI-Protocol.md)     | [RCP-Protocol.md](./references/RCP-Protocol.md) |

A device is in **one** mode at a time. RCP `SET_CMDMODE (22 hex)` switches between the two modes. To detect which mode a device is in, see [CLI 3.2](./CLI-Protocol.md#32-serial-number-) and [RCP 2.1](./references/RCP-Protocol.md).

## References 📂

All source material (old protocol descriptions, captures, RCP doc) is in [references/](./references/README.md); screenshots are in [pics/](./pics/).


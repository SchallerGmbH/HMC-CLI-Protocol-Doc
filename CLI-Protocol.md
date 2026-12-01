# HMC CLI Protocol (classic Command Line Interface) >_

**Version : 0.3** - ⚠️ 🚧 draft

**Date : 01.12.2026**

The **CLI protocol** is the classic, ASCII-based protocol of the Humimeter (`hmc`) devices (HMC1 / HMC2 / hmc20 firmware).
It is used to read the measured values, read and clear the stored logs, and identify a device (ping / serial number).

> The binary successor is the **RCP protocol** (Remote Control Protocol). See [HMC-RCProtocol-Doc](./references/RCP-Protocol.md).
> RCP and CLI can be used side by side: RCP command `SET_CMDMODE (22 hex)` switches between the two modes.

## History 📜

| Version | Notes                                                    | Date       |
|---------|----------------------------------------------------------|------------|
|  0.1    | first release, built from the old data protocols and firmware Release-26Q4 - ⚠️ 🚧 draft | 26.11.2026 |
|  0.2    | real captures from RP6, BMA2, BLO, LFTD-60 and RH2: `&m`, `&H`, `BUSY`, automatic logs (`<ETX>`), `&c`/`&C`, LFTD format | 01.12.2026 |
|  0.3    | UART architecture and command UART (1.3), ping `&%` = echo (3.1), serial number with `&%%` / `&&%` (3.2), RP6 ping / serial captures | 01.12.2026 |

For the history of the protocol itself (what changed in which firmware), see [History.md](./History.md).

## Supported Commands ✅>_

- ✅ ping / protocol detection (`&`)
- ✅ get the serial number (`%`)
- ✅ get the current measured values, short (`&m` / `m`)
- ✅ get the current measured values, long, with date/time and calibration curve (`&M`) - 🔮 hmc20/hmc30 releases 2027+
- ✅ get the device date + time (`&d`)
- ✅ send the last manual / automatic log (`&l` / `&L`)
- ✅ send all manual / automatic logs (`&s` / `&S`)
- ✅ clear the manual / automatic logs (`&c` / `&C`)
- ✅ handshake for log transfer: checksum ok / repeat / abort (`&=` / `&#` / `&!`)
- ✅ auto-send ("Online Senden") of every new log value
- ☑️ user adjustment (`c`) - only in builds with `CmdKalib`
- ☑️ next calibration curve (`>`) - legacy devices only
- ☑️ keyboard remote (`?`) - only in special builds with `KeyBoardRemote`

---

## 1 General

### 1.1 Abbreviations

| Abbreviation | Name                        | Description                                       |
|--------------|-----------------------------|---------------------------------------------------|
| HMC          | humimeter controller        | the device / firmware family                      |
| CLI          | command line interface      | the classic hmc protocol described in this doc    |
| RCP          | remote control protocol     | new binary hmc protocol ([see](./references/RCP-Protocol.md)) |
| CS           | checksum                    | 16-bit CLI checksum, sent as 4 hex characters     |
| CC           | calibration curve           | "Kennlinie"                                       |
| SN           | serial number               | 16 characters, e.g. `"humimeter   3194"`          |
| BT           | bluetooth                   |                                                   |
| EOL          | end of line                 | = HEX `0D 0A` or `"\r\n"`                         |
| `->`         | host → device               | used in examples                                  |
| `<-`         | device → host               | used in examples                                  |

### 1.2 Control characters

The CLI is plain text plus a few control characters. In this document they are written as `<NAME>`.

| Sign      | Name               | Hex    | Used for                                                      |
|-----------|--------------------|--------|---------------------------------------------------------------|
| `<SOH>`   | Start of Heading   | `0x01` | start of a log header line (log overview)                     |
| `<STX>`   | Start of Text      | `0x02` | start of each manual-log record line                          |
| `<ETX>`   | End of Text        | `0x03` | start of the **first** automatic-log record block only ([3.6.1](#361-structure)) |
| `<EOT>`   | End of Transmission| `0x04` | start of the log transfer (old firmware ≤ v1.7 only)          |
| `<ENQ>`   | Enquiry            | `0x05` | in front of the serial number in a log header                 |
| `<TAB>`   | Tabulator          | `0x09` | field separator, end of the serial number                     |
| `<LF>`    | Line Feed          | `0x0A` | end of line (always after `<CR>`)                             |
| `<CR>`    | Carriage Return    | `0x0D` | end of line                                                   |
| `<SPACE>` | Space              | `0x20` | padding inside values and serial number                       |

### 1.3 Interfaces

#### 1.3.0 UART architecture

Inside the device, every CLI interface is a **UART** of the microcontroller. What the host sees depends on what is connected to that UART:

| Connection on the UART            | What the host sees                         | Notes                                                    |
|-----------------------------------|--------------------------------------------|----------------------------------------------------------|
| FTDI USB-UART chip                | USB virtual COM port                       | the usual external interface                             |
| serial-to-Ethernet converter      | TCP socket (e.g. port 5000)                | external converter (e.g. Lantronix, WIZnet) on BLO and some LF-TD devices; the data passes through unchanged ([BLO](./references/blo-v2.110-captures.md), [LFTD-60](./references/lftd60-captures.md)) |
| Bluetooth module                  | Bluetooth SPP (WT11) or Bluetooth LE (WESPP, Würth Proteus III) |                                    |
| integrated printer                | –                                          | not a CLI interface                                      |

⚠️ **Not every device has a UART on the case.** The UART that is exposed is connected through an FTDI USB chip or a serial-to-Ethernet converter.

Typical layouts:

| Device type                     | UART 0                                   | UART 1                     |
|---------------------------------|------------------------------------------|----------------------------|
| hmc **mobile** devices          | external (FTDI USB-UART)                 | Bluetooth                  |
| **BMA2**                        | **shared** by Bluetooth and FTDI USB-UART | integrated printer only    |
| **BLO**, some **LF-TD**         | serial-to-Ethernet converter             | –                          |

```mermaid
flowchart LR
    subgraph mobile ["hmc mobile device"]
        M0["UART 0"] --- F0["FTDI USB-UART"]
        M1["UART 1"] --- B0["Bluetooth module"]
    end
    subgraph bma2 ["BMA2"]
        A0["UART 0"] --- F1["FTDI USB-UART"]
        A0 --- B1["Bluetooth module"]
        A1["UART 1"] --- P1["integrated printer"]
    end
    subgraph blo ["BLO / some LF-TD"]
        L0["UART"] --- E0["serial-to-Ethernet converter"]
    end
    F0 --> PC1["host: USB COM port"]
    B0 --> PC2["host: Bluetooth"]
    E0 --> PC3["host: TCP"]
```

#### 1.3.1 Command UART

Only **one** UART is the active **command UART** at a time. Answers to commands go to this UART.

- After power-up the default UART (normally the external FTDI USB-UART) is the command UART.
- **`&`** received on a UART makes that UART the command UART (and starts a remote command, see [1.6](#16-command-structure)).
- **`&&`** therefore activates the current UART as the command UART. The second `&` is the command character: it is echoed and ignored.
- **`%`** (serial number) is answered **only** if the receiving UART is the active command UART. ➜ On an unknown or new connection, send `&` first (`&&%` or `&%%`, see [3.2](#32-serial-number-)).
- Over Bluetooth LE, `&` and the command letter can be sent in one packet (`&m`) or in two packets (`&`, then `m`).

#### 1.3.2 UART settings

| Devices                                         | Baud rate  | Format                                  |
|-------------------------------------------------|------------|-----------------------------------------|
| older devices                                   | **9600**   | 8N1 (8 data bits, no parity, 1 stop bit)|
| newer devices (especially with Proteus III BT)  | **115200** | 8N1                                     |

⚠️ These are typical values. Each device can have its own setting, so check the device menu or its build configuration if there is no answer. No flow control.

Settings seen in the captures:

| Device     | Firmware | Setting      |
|------------|----------|--------------|
| BMA2       | v2.213   | 115200 8N1   |
| RP6        | v2.210   | 9600 8N1 (USB); Bluetooth LE via WE Smart Commander at 115200 8N1 |
| RH2        | v2.210   | 9600 8N1     |
| FS-G       | v2.210   | 9600 8N1     |

### 1.4 Character encoding

Text is sent in the device's 8-bit codepage (**Windows-1252 / ISO-8859-1** for western languages), for example:

| Char | Hex    |
|------|--------|
| `°`  | `0xB0` |
| `³`  | `0xB3` |
| `ä`  | `0xE4` |

The labels in log headers (e.g. `moisture` / `Feuchte`) are in the **device's current menu language**.

### 1.5 Device states

- Most commands are only processed while the device shows the **measure window** (main menu). In other menus the device ignores `&` and sends no echo.
- **Power-up:** the device first initialises, then sends the name of the active calibration curve. Do not send commands before then.
- **Busy (BMA / devices with a weighing or measuring cycle):** while a measurement is running, the device answers the commands `&m &d &l &L &s &S &c &C` with:
  ```
  BUSY<CR><LF>
  ```
  Capture @ BMA2 v2.213 ([bma2-v2.213-captures.md](./references/bma2-v2.213-captures.md)). The echo comes first:
  ```
  -> 26 6D                      "&m"
  <- 26 6D 42 55 53 59 0D 0A    "&mBUSY<CR><LF>"
  ```
- **Polling rate:** do not request measured values faster than every **250 ms**.

### 1.6 Command structure

```
 host -> device :  '&' <cmd>                 (two ASCII characters)
 device -> host :  '&' <cmd>                 (echo, NOT part of the checksum)
 device -> host :  <response> [&T<CS>] <CR><LF>
```

- `&` starts a remote command and makes the receiving UART the **command UART** ([1.3.1](#131-command-uart)). The device echoes `&` when it accepts it. The usual ping is `&%`, and the answer is its echo `&%` ([3.1](#31-ping-)).
- The second character is the command. The device echoes it **before** it runs the command.
- Unknown command letters are echoed and then ignored.
- Some commands also work **without** `&` (e.g. `m`, `%`), depending on the device and interface.

---

## 2 CLI Checksum 🧮

The checksum is a **16-bit word**:

1. **Sum** all bytes (unsigned) of the message that comes before the checksum tag.
2. **Invert** the sum (`XOR 0xFFFF`), keeping only the low 16 bits.
3. Send it as tag **`&T`** + **4 upper-case hex characters**, e.g. `&TF62F`.

```c
uint16_t cli_checksum(const uint8_t *data, size_t len) {
    uint16_t sum = 0;
    while (len--) sum += *data++;
    return (uint16_t)~sum;            /* == sum ^ 0xFFFF */
}
```

### 2.1 Which bytes count?

| Message                 | Checksum covers                                                                    |
|-------------------------|------------------------------------------------------------------------------------|
| `&m` / `&M` response    | from `&S` up to the last byte before `&T`. Not the echoed `&m`, not the final `<CR><LF>` |
| log header (1st block)  | from `<ENQ>` up to the `<CR><LF>` before `&T`. **Not** the echoed `&l`/`&L`/`&s`/`&S` |
| log record              | from the first byte after the host's `&=` (`<STX>`/`<ETX>`, or `No.:` for later automatic-log records) up to the `<CR><LF>` before `&T` |
| `&=` / `&#` / `&!`      | never part of a checksum                                                            |

All 35 checksums in the 2026 captures (RP6, BMA2, RH2, BLO) follow these rules ✅.

⚠️ **Exception: LFTD-60 firmware v2.200.** The device echoes only `m` (not `&`), and that `m` **is** counted in the checksum. The tag is `&C`, the serial number has no `<TAB>`, and there is no `<CR><LF>` ([lftd60-captures.md](./references/lftd60-captures.md)):
```
<- m&SLFTD-60     2076&H 73.96&T  1.19&CF8D5
   sum("m&SLFTD-60     2076&H 73.96&T  1.19") → F8D5 ✅    (without "m": F942 ❌)
```

### 2.2 Example - `&m` response

`"&SSN: humimeter   5917<TAB>&F74.5&T 24.5°"` (RP6 capture) → sum `0x09D0` → `0x09D0 ^ 0xFFFF` = **`F62F`** → `&TF62F`

### 2.3 Example - log record

```
<STX><TAB>11.11.06  20:00:12<TAB>No.: 2<TAB> 0.0%<TAB> 65.0°C<TAB><CR><LF>
```
| bytes                                   | decimal sum |
|-----------------------------------------|-------------|
| all 44 bytes, `<STX>` … `<LF>`          | 1995 = `0x07CB` |
| `0x07CB ^ 0xFFFF`                       | **`F834`** → `&TF834` |

### 2.4 Checksum tag variants

| Tag   | Used by                                          |
|-------|--------------------------------------------------|
| `&T`  | standard (all current devices, e.g. BLO v2.110 with `&H`) |
| `&C`  | LFTD (seen on LFTD-60 v2.200) and very old firmware (`UseChckmC`) |

⚠️ In the `&m` response the tag `&T` appears **twice**: first as *temperature* (`&T 24.5°`), then as *checksum* (`&TF62F`). The checksum is always the **last** tag before `<CR><LF>` and always 4 hex characters.

---

## 3 CLI Commands >_

**Command overview:**

| Command | Name                     | Description                                         | Chapter |
|---------|--------------------------|-----------------------------------------------------|---------|
| `&` / `&%` | PING                  | connection test / protocol detection (usual: `&%`)  | [3.1](#31-ping-)                       |
| `%`     | SERIALNUMBER             | get serial number                                   | [3.2](#32-serial-number-)              |
| `&m`    | MEASURE (short)          | get current measured values                         | [3.3](#33-measure-short-m)             |
| `&M`    | MEASURE (long)           | measured values + date/time + device + CC (2027+)   | [3.4](#34-measure-long-m)              |
| `&d`    | DATETIME                 | get device date + time                              | [3.5](#35-date--time-d)                |
| `&l`    | LOG LAST MANUAL          | send the last manual log                            | [3.6](#36-send-logs-l-l-s-s)           |
| `&L`    | LOG LAST AUTO            | send the last automatic log                         | [3.6](#36-send-logs-l-l-s-s)           |
| `&s`    | LOGS ALL MANUAL          | send all manual logs                                | [3.6](#36-send-logs-l-l-s-s)           |
| `&S`    | LOGS ALL AUTO            | send all automatic logs                             | [3.6](#36-send-logs-l-l-s-s)           |
| `&=`    | ACK                      | log handshake: checksum ok, send next block         | [3.7](#37-log-handshake---)           |
| `&#`    | NAK                      | log handshake: checksum wrong, repeat block         | [3.7](#37-log-handshake---)           |
| `&!`    | ABORT                    | log handshake: abort the transfer (since ~07/2022)  | [3.7](#37-log-handshake---)           |
| `&c`    | CLEAR MANUAL LOGS        | delete all manual logs                              | [3.8](#38-clear-logs-c-c)              |
| `&C`    | CLEAR AUTO LOGS          | delete all automatic logs                           | [3.8](#38-clear-logs-c-c)              |
| –       | AUTO SEND                | device sends each new log value by itself           | [3.9](#39-auto-send-online-senden)     |
| `c`     | USER ADJUSTMENT          | start user adjustment (optional)                    | [3.10](#310-user-adjustment-c-optional)|
| `>`     | NEXT CC                  | next calibration curve (legacy)                     | [3.11](#311-legacy-and-special-commands)|
| `?`     | KEYBOARD REMOTE          | remote keys (special builds)                        | [3.11](#311-legacy-and-special-commands)|
| `<CR>`  | PROMPT                   | prompt / alive check                                | [3.11](#311-legacy-and-special-commands)|

---

### 3.1 Ping `&`

Fast connection test. Sends no serial number. The usual ping is **`&%`**:

- `&` activates the receiving UART as the command UART and is echoed.
- `%` is then the command character. In this position it is an unknown command, so it is **only echoed**.
- ➜ The ping answer `&%` (hex `26 25`) is the **echo of the two characters sent**.

Capture @ RP6 v2.210, CLI mode, measure window ([rp6-v2.210-captures.md](./references/rp6-v2.210-captures.md)):
```
13:19:48.365 -> 26 25      "&%"
13:19:48.392 <- 26         "&"      (echo)
13:19:48.408 <- 25         "%"      (echo)
```

![HTerm: &% on RP6 v2.210](./pics/rp6-v2.210-CLI-%26%25.hterm.png)

| answer | meaning                                       |
|--------|-----------------------------------------------|
| `&%`   | CLI mode, measure window, ready               |
| none   | RCP mode, or the device is not in the measure window |

💡 Treat any answer that **starts with `&`** as a successful ping.

- hmc in **RCP mode** (or not in the measure window):
```
-> 26 25      "&%"
   no response from hmc !
```

> If only `&` is sent, the device echoes `&` and then waits for the command character. The next character you send is taken as that command.

### 3.2 Serial number `%`

Returns the serial number (16 characters, followed by `<TAB>`). There is no checksum.

⚠️ `%` is only answered if the receiving UART is the **active command UART** ([1.3.1](#131-command-uart)). On a new connection, send `&` first:

| Send     | Answer                                     | Explanation                                                    |
|----------|--------------------------------------------|----------------------------------------------------------------|
| `&%%`    | `&%` + serial number + `<TAB>`             | `&%` = ping (echo), then `%` = serial number                   |
| `&&%`    | `&&` + serial number + `<TAB>`             | `&&` = activate this UART as the command UART (echo), then `%` |
| `%`      | serial number + `<TAB>`                    | only if this UART is already the command UART                  |

Captures @ RP6 v2.210 (device with `"SN: "` prefix):
```
13:20:35.827 -> 26 25 25                                                      "&%%"
13:20:35.838 <- 26 25 53 4E 3A 20 68 75 6D 69 6D 65 74 65 72 20 20 20 35 39 31 37 09
                &  %  S  N  :     h  u  m  i  m  e  t  e  r           5  9  1  7  <TAB>

12:53:34.584 -> 26 26 25                                                      "&&%"
12:53:34.593 <- 26 26 53 4E 3A 20 68 75 6D 69 6D 65 74 65 72 20 20 20 35 39 31 37 09
                &  &  S  N  :     h  u  m  i  m  e  t  e  r           5  9  1  7  <TAB>

12:56:51.603 -> 25                                                            "%"  (UART is now the command UART)
12:56:51.610 <- 53 4E 3A 20 68 75 6D 69 6D 65 74 65 72 20 20 20 35 39 31 37 09
                S  N  :     h  u  m  i  m  e  t  e  r           5  9  1  7  <TAB>
```

The same `&%%` answer comes over **Bluetooth LE** (WE Smart Commander, transparent mode).

![HTerm: &%% on RP6 v2.210](./pics/rp6-v2.210-CLI-%26%25%25.hterm.png)

- Devices **without** the prefix send only the 16 characters, e.g. `humimeter   3194<TAB>`.

#### 3.2.1 Devices with the `"SN: "` prefix

Only these devices send `"SN: "` (hex `53 4E 3A 20`) in front of the serial number:

| Device     |
|------------|
| `HM9`      |
| `RP1`      |
| `RP4`      |
| `RP6`      |
| `GF2`      |

All other devices send the serial number **without** a prefix. The prefix appears wherever the serial number is sent: `%`, the `&S` tag of `&m`/`&M`, and the log header after `<ENQ>`.

💡 Parse the serial number in a robust way: remove a leading `"SN: "` if it is there, then take the 16 characters up to `<TAB>`.

> The legacy log captures in chapters [3.6.4](#364-example-s--rp5-three-logs-legacy-capture) and [3.9](#39-auto-send-online-senden) (firmware v1.x, 2011) also show `SN: `. That was the format of the old firmware.
- 💡 **Protocol detection** (CLI or RCP?): send `%` followed by an RCP `PING_REQ`. A CLI device answers with the serial number, an RCP device with `PING_CNF`/`PING_IND`. See [RCP 2.1.2](./references/RCP-Protocol.md).

---

### 3.3 Measure short `&m`

Returns all measured values that are currently shown on the display.

- The device must be in the measure window.
- USB / UART: `m` alone also works on most devices; over Bluetooth always use `&m`.

**Example @ RP6 v2.210** (device with `"SN: "` prefix, HTerm 9600 8N1):
```
11:58:24.149 -> 26 6D
                "&m"

11:58:24.195 <- 26 6D
                "&m"                                  [echo - not part of the checksum]
                26 53 53 4E 3A 20 68 75 6D 69 6D 65 74 65 72 20 20 20 35 39 31 37 09
                26 46 37 34 2E 35 26 54 20 32 34 2E 35 B0 26 54 46 36 32 46 0D 0A
                "&SSN: humimeter   5917<TAB>&F74.5&T 24.5°&TF62F<CR><LF>"
```

![HTerm: &m on RP6 v2.210](./pics/rp6-v2.210-CLI-%26m.hterm.png)

| string (marked by "")       | function                      | additional note                                 |
|-----------------------------|-------------------------------|-------------------------------------------------|
| `"&S"`                      | tag S : serial number         |                                                 |
| `"SN: "`                    | serial-number prefix          | only on some devices, [see 3.2.1](#321-devices-with-the-sn--prefix) |
| `"humimeter   5917"`        | serial number                 | 16 characters                                   |
| `"<TAB>"`                   | tabulator                     | ends the serial-number tag                      |
| `"&F74.5"`                  | tag F : moisture              | decimal string, same as on the display          |
| `"&T 24.5°"`                | tag T : temperature           | decimal string + unit, same as on the display   |
| `"&TF62F"`                  | tag T : checksum (hex)        | [see](#2-cli-checksum-)                          |
| `"<CR><LF>"`                | end of message                |                                                 |

#### 3.3.1 Value tags

Which tags are sent depends on the device type (firmware build). The order is always as listed:

| Tag  | Meaning                           | Devices / build flag             | Example        |
|------|-----------------------------------|----------------------------------|----------------|
| `&S` | serial number + `<TAB>`           | all current devices (`mRevision`)| `&Shumimeter   3194<TAB>` |
| `&F` | moisture level ("Feuchte")        | all devices except the `&H` ones | `&F43.6`       |
| `&H` | humidity (instead of `&F`)        | only `BLO`, `BRC`, `FLSO`, `HGT`, `LFTD` (`mH`) | `&H14.1`   |
| `&T` | temperature                       | all                              | `&T 25.0°`     |
| `&B` | bulk density                      | BMA, FS-G (`mBulk`)              | `&B 223`       |
| `&A` | atro weight (dry weight)          | BMA (`mAtro`)                    | `&A 184`       |
| `&W` | weight                            | FS-G / FS-GO (`mWeight`)         | `&W 250`       |
| `&T` | **checksum**, 4 hex chars (last)  | all (`LogChecksum`)              | `&TF55F`       |

💡 A device sends **either** `&F` **or** `&H`, never both. Only `BLO`, `BRC`, `FLSO`, `HGT` and `LFTD` send `&H`. A host should accept both tags as the main measured value.

Values are formatted **exactly as on the display**: right-aligned with spaces, with a decimal point, and some carry a unit (`°`).
Parse a value as *everything between its tag and the next `&`*, then trim spaces.

#### 3.3.2 Real captures (2026)

| Device      | Firmware | Response to `&m` (with echo)                                                    | CS |
|-------------|----------|----------------------------------------------------------------------------------|----|
| RP6         | v2.210   | `&m&SSN: humimeter   5917<TAB>&F74.5&T 24.5°&TF62F<CR><LF>` (USB)                 | ✅ |
| RP6         | v2.210   | `&m&SSN: humimeter   5917<TAB>&F75.0&T 24.5°&TF633<CR><LF>` (Bluetooth LE)        | ✅ |
| BMA2 (idle) | v2.213   | `&m&Shumimeter   2277<TAB>&F 0.0&T 24°&B   0&A   0&TF5C2<CR><LF>`                 | ✅ |
| BMA2        | v2.213   | `&m&Shumimeter   2277<TAB>&F70.0&T 26°&B 254&A  76&TF561<CR><LF>`                 | ✅ |
| BMA2 (busy) | v2.213   | `&mBUSY<CR><LF>`                                                                 | –  |
| RH2         | v2.210   | `&m&Shumimeter   4814<TAB>&F31.1&T 25.1°&TF73D<CR><LF>`                           | ✅ |
| RH2 (IRT)   | v2.210   | `&m&Shumimeter   4814<TAB>&F&T24.5&TF8CD<CR><LF>`                                 | ✅ |
| BLO         | v2.110   | `&m&Shumimeter   1002<TAB>&H14.1&T 23.5°&TF746<CR><LF>`                           | ✅ |
| LFTD-60     | v2.200   | `m&SLFTD-60     2076&H 73.96&T  1.19&CF8D5` (LFTD format, [see 2.1](#21-which-bytes-count)) | ✅* |

\* only when the echoed `m` is counted.

Details, hex and screenshots: [RP6](./references/rp6-v2.210-captures.md) · [BMA2](./references/bma2-v2.213-captures.md) · [RH2](./references/rh2-v2.210-captures.md) · [BLO](./references/blo-v2.110-captures.md) · [LFTD-60](./references/lftd60-captures.md)

![HTerm: &m on BMA2 v2.213](./pics/HTerm_CLI-bma2-v2.213-Measure-%26m-02.png)

Observations:
- RH2 is a humidity device but sends **`&F`**, not `&H`.
- **RH2 in IRT mode** (IRT = **infrared temperature**): the device measures **only a temperature**. The `&F` tag is still sent but stays **empty** (`&F&T…`), and the temperature has no leading space and no unit (`&T24.5`). ➜ A parser must accept empty values.
- The temperature can have no decimal (`&T 24°` on BMA2) or no unit (LFTD-60 v2.200: `&T  1.19`).
- `&B` / `&A` are right-aligned with spaces (`&B   0`, `&A  76`).

**Example @ BMA (bulk + atro), old protocol text:**
```
-> &m
<- &m
<- &Shumimeter   2000<TAB>&F17.6&T 25°&B 223&A 184&TF55F<CR><LF>
```

**Example @ FS-GO (weight, legacy `&C` checksum tag):**
```
-> m
<- &Shumimeter   1000<TAB>&F 0.0&T 65&B  -3&W 250&CF631<CR><LF>
```

---

### 3.4 Measure long `&M`

🔮 **Future: hmc20 / hmc30 releases from 2027 on.** Not in Release-26Q4 or earlier releases. Until then, use `&m` ([3.3](#33-measure-short-m)).

Extended version of `&m`. It also sends the timestamp, device name and active calibration curve. RCP `GET_MEASUREMENT (03 hex)` returns exactly the same string as its payload.

📝 **Constructed example** (not a capture, because `&M` doesn't exist yet). It is built from the real RP6 `&m` capture ([3.3](#33-measure-short-m)) plus the new tags. The calibration-curve name comes from an RP6 log, and the `&n` index is made up. The checksum is calculated correctly.

```
-> 26 4D
   "&M"

<- 26 4D
   "&M"                                  [echo - not part of the checksum]
   26 53 53 4E 3A 20 68 75 6D 69 6D 65 74 65 72 20 20 20 35 39 31 37 09
   26 46 37 34 2E 35 26 54 20 32 34 2E 35 B0 26 44 32 35 2E 30 33 2E 30
   34 20 31 37 3A 34 36 3A 30 30 26 58 52 50 36 26 6E 30 41 26 4E 33 30
   30 6B 67 2F 6D B3 20 41 6C 74 70 61 70 69 65 72 26 54 45 39 33 30 0D
   0A
   "&SSN: humimeter   5917<TAB>&F74.5&T 24.5°&D25.03.04 17:46:00&XRP6"
   "&n0A&N300kg/m³ Altpapier&TE930<CR><LF>"
```

| string (marked by "")           | function                      | additional note                                 |
|---------------------------------|-------------------------------|-------------------------------------------------|
| `"&S"` … `"<TAB>"`              | serial number                 | same as `&m`                                    |
| `"&F74.5"`                      | tag F : moisture              | same as `&m`                                    |
| `"&T 24.5°"`                    | tag T : temperature           | same as `&m`                                    |
| `"&D25.03.04 17:46:00"`         | tag D : timestamp             | format `yy.mm.dd HH:MM:SS`, does not depend on the language |
| `"&XRP6"`                       | tag X : device name           |                                                 |
| `"&n0A"`                        | tag n : CC index (hex)        | index of the active calibration curve           |
| `"&N300kg/m³ Altpapier"`        | tag N : CC name               | name of the active calibration curve (device language, Windows-1252: `³` = `B3`) |
| `"&TE930"`                      | tag T : checksum (hex)        | [see](#2-cli-checksum-)                          |
| `"<CR><LF>"`                    | end of message                |                                                 |

---

### 3.5 Date + time `&d`

**Example @ FS-G v2.210** (9600 8N1):
```
-> 26 64
   "&d"

<- 26 64 32 36 2E 31 31 2E 32 34 20 31 36 3A 31 36 3A 30 33 0D 0A
   "&d26.11.24 16:16:03<CR><LF>"
   [echo]
```

| string (marked by "")   | function            | additional note                                 |
|-------------------------|---------------------|-------------------------------------------------|
| `"&d"`                  | echo of the command |                                                 |
| `"26.11.24"`            | date                | `yy.mm.dd` → 2026-11-24                         |
| `" "`                   | space               |                                                 |
| `"16:16:03"`            | time                | `HH:MM:SS`, 24 h                                |
| `"<CR><LF>"`            | end of message      |                                                 |

- Format: **`yy.mm.dd HH:MM:SS`**: year first, separated by `.` (not `-`), and fixed length (17 characters).
- No checksum. Not affected by the device language.
- The date follows the echo `&d` directly, with no line break in between.

![HTerm: &d on FS-G v2.210](./pics/HTerm_CLI_GetDate.png)

Capture: [fsg-v2.210-getdate-command.md](./references/fsg-v2.210-getdate-command.md)

---

### 3.6 Send logs `&l` `&L` `&s` `&S`

| Command | Sends                                   |
|---------|-----------------------------------------|
| `&l`    | the **last manual** log                 |
| `&L`    | the **last automatic** log              |
| `&s`    | **all manual** logs                     |
| `&S`    | **all automatic** logs                  |

A *log* (measurement series, "Lieferant") is made of:

1. a **log header**: column titles + one summary line (user text, calibration curve, sensor, start, end, number of records, average values)
2. one **record line** for each stored measurement (date/time, record number, values)

Every block ends with a **checksum** `&Txxxx`. The host must **confirm** each block ([3.7](#37-log-handshake---)) before the device sends the next one.

#### 3.6.1 Structure

**Manual logs** (`&l`, `&s`): every record line starts with `<STX>` and carries date + time.
```
&l                                                                              ← echo
<ENQ><serial number><TAB>
<SOH><title 1><TAB><title 2><TAB> … <title n><TAB><CR><LF>                      ← log header titles
<SOH><value 1><TAB><value 2><TAB> … <value n><TAB><CR><LF>                      ← log header values
&T<CS>                                                                          ← checksum
                                                           host:  &=  (device echoes "&=")
<STX><title 1><TAB> … <title k><TAB><CR><LF>                                    ← record titles (1st record only)
<STX><TAB><yy.mm.dd><SPACE><SPACE><HH:MM:SS><TAB>No.: <n><TAB><v1><TAB> … <TAB><CR><LF>
&T<CS>
                                                           host:  &=
<STX><TAB><yy.mm.dd><SPACE><SPACE><HH:MM:SS><TAB>No.: <n+1><TAB> …  <TAB><CR><LF>
&T<CS>
                                                           host:  &=
 …                                                         (next log starts again at <SOH>)
<CR><LF>                                                                        ← end of transfer
```

**Automatic logs** (`&L`, `&S`): different record format, confirmed with RH2 v2.210 captures:
```
&L<ENQ><serial number><TAB><SOH><titles …><TAB><CR><LF>                         ← log header (same as manual)
<SOH><values …><TAB><CR><LF>
&T<CS>
                                                           host:  &=
<ETX><title 1><TAB> … <title k><TAB><CR><LF>                                    ← record titles, no "time" column
<ETX>No.: 1<TAB><v1><TAB> … <TAB><CR><LF>                                       ← 1st record: with <ETX>
&T<CS>
                                                           host:  &=
No.: 2<TAB><v1><TAB> … <TAB><CR><LF>                                            ← later records: NO start character
&T<CS>
 …
<CR><LF>                                                                        ← end of transfer
```

| | manual log | automatic log |
|---|---|---|
| record start character | `<STX>` on **every** record | `<ETX>` on the **first** record block only |
| date/time per record   | yes (`yy.mm.dd  HH:MM:SS`) | **no**, only `No.: n` |
| record title line      | `time<TAB>logs<TAB>…`      | `logs<TAB>…` |

- The firmware explains the difference: `OutLongLog()` (manual) writes `<STX>` before every record, while `OutShortLog()` (automatic) writes `<ETX>` only for the first record.
- With `&s` / `&S` the next log starts again with `<SOH>` (no `<ENQ>` + serial number).
- The **titles and columns depend on the device** and on its menu settings (hidden fields are not sent). The titles are in the **device language**. ➜ Match the columns by **position** against the title line of the same block.
- The value in the header line is the **average** of all records in the log.

#### 3.6.2 Header fields (typical)

| Title (en)        | Content                                                   | Format / length          |
|-------------------|-----------------------------------------------------------|--------------------------|
| `additional data` | user text ("Lieferant" / supplier / sort name)            | max. 16 chars, may be empty |
| `calibration`     | name of the calibration curve                             | max. 16 chars            |
| `sensor`          | sensor name                                               | 3 chars, e.g. `RP5`, `BMA` |
| `start`           | start date `<TAB>` start time                             | `yy.mm.dd` `<TAB>` `HH:MM:SS` |
| `end`             | end date `<TAB>` end time                                 | `yy.mm.dd` `<TAB>` `HH:MM:SS` |
| `logs`            | number of records                                         | `<n>logs`, e.g. `4logs`  |
| `moisture`        | average moisture                                          | e.g. `39.5%`             |
| `temp`            | average temperature                                       | e.g. ` 21.0°`            |
| `bulk`            | average bulk density (BMA)                                | e.g. `268kg/m³`          |
| `atro`            | average atro weight / heating value (BMA)                 | e.g. `162kg/m³` / `2915MJ/m³` |

#### 3.6.3 Example `&l` @ BMA2 (firmware 2025, one record)

```
-> 26 6C                                          "&l"
<- 26 6C                                          "&l"   [echo - not part of the checksum]
<- 05 68 75 6D 69 6D 65 74 65 72 20 20 20 32 32 33 32 09
   01 61 64 64 69 74 69 6F 6E 61 6C 20 64 61 74 61 09 63 61 6C 69 62 72 61 74 69 6F 6E 09
   73 65 6E 73 6F 72 09 73 74 61 72 74 09 65 6E 64 09 6C 6F 67 73 09 74 65 6D 70 09
   6D 6F 69 73 74 75 72 65 09 62 75 6C 6B 09 61 74 72 6F 09 0D 0A
   01 42 4D 20 32 09 48 61 63 6B 67 75 74 09 42 4D 41 09 32 35 2E 30 39 2E 31 32 09
   30 37 3A 30 31 3A 35 38 09 32 35 2E 30 39 2E 31 32 09 30 37 3A 30 31 3A 35 38 09
   31 6C 6F 67 73 09 20 32 31 2E 30 B0 09 33 39 2E 35 25 09 32 36 38 6B 67 2F 6D B3 09
   31 36 32 6B 67 2F 6D B3 41 09 0D 0A
   26 54 43 41 35 32                              "&TCA52"
-> 26 3D                                          "&="
<- 26 3D                                          "&="   [echo]
<- 02 74 69 6D 65 09 6C 6F 67 73 09 74 65 6D 70 09 6D 6F 69 73 74 75 72 65 09
   62 75 6C 6B 09 61 74 72 6F 09 0D 0A
   02 09 32 35 2E 30 39 2E 31 32 20 20 30 37 3A 30 31 3A 35 38 09 4E 6F 2E 3A 20 31 09
   20 32 31 2E 30 B0 09 33 39 2E 35 25 09 32 36 38 6B 67 2F 6D B3 09
   31 36 32 6B 67 2F 6D B3 20 41 09 0D 0A
   26 54 45 36 31 33                              "&TE613"
-> 26 3D                                          "&="
<- 26 3D                                          "&="   [echo]
<- 0D 0A                                          end of transfer
```

Same data as text (`<ENQ>` = 05, `<SOH>` = 01, `<STX>` = 02):
```
&l<ENQ>humimeter   2232<TAB><SOH>additional data<TAB>calibration<TAB>sensor<TAB>start<TAB>end<TAB>logs<TAB>temp<TAB>moisture<TAB>bulk<TAB>atro<TAB><CR><LF>
<SOH>BM 2<TAB>Hackgut<TAB>BMA<TAB>25.09.12<TAB>07:01:58<TAB>25.09.12<TAB>07:01:58<TAB>1logs<TAB> 21.0°<TAB>39.5%<TAB>268kg/m³<TAB>162kg/m³A<TAB><CR><LF>
&TCA52&=<STX>time<TAB>logs<TAB>temp<TAB>moisture<TAB>bulk<TAB>atro<TAB><CR><LF>
<STX><TAB>25.09.12  07:01:58<TAB>No.: 1<TAB> 21.0°<TAB>39.5%<TAB>268kg/m³<TAB>162kg/m³ A<TAB><CR><LF>
&TE613&=<CR><LF>
```

| block                  | checksum covers                                          | CS     |
|------------------------|----------------------------------------------------------|--------|
| header                 | `<ENQ>humimeter…` up to the 2nd `<CR><LF>`               | `CA52` |
| record titles + No. 1  | `<STX>time…` up to the `<CR><LF>` of record 1            | `E613` |

> BMA2 "heating value" variant: the `atro` column shows the heating value, e.g. `2915MJ/m³` (CS `CA96` / `E677`).

#### 3.6.4 Example `&s` @ RP5, three logs (legacy capture)

```
&s<ENQ>SN: humimeter   1001<TAB><SOH>additional Data<TAB>calibration<TAB>sensor<TAB>start<TAB>end<TAB>logs<TAB>moisture<TAB>temp<TAB><CR><LF>
<SOH>1ABC2<TAB>S1<TAB>RP5<TAB>11.11.06<TAB>20:00:10<TAB>11.11.06<TAB>20:00:14<TAB>4logs<TAB>0.00%<TAB> 65.0°<TAB><CR><LF>
&TD871&=<STX>time<TAB>logs<TAB>moisture<TAB>temp<TAB><CR><LF>
<STX><TAB>11.11.06  20:00:10<TAB>No.: 1<TAB> 0.0%<TAB> 65.0°C<TAB><CR><LF>
&TEF68&=<STX><TAB>11.11.06  20:00:12<TAB>No.: 2<TAB> 0.0%<TAB> 65.0°C<TAB><CR><LF>
&TF834&=<STX><TAB>11.11.06  20:00:13<TAB>No.: 3<TAB> 0.0%<TAB> 65.0°C<TAB><CR><LF>
&TF832&#<STX><TAB>11.11.06  20:00:13<TAB>No.: 3<TAB> 0.0%<TAB> 65.0°C<TAB><CR><LF>     ← repeated after &#
&TF832&=<STX><TAB>11.11.06  20:00:14<TAB>No.: 4<TAB> 0.0%<TAB> 65.0°C<TAB><CR><LF>
&TF830&=<SOH>additional Data<TAB> …                                                    ← 2nd log
 …
```

#### 3.6.5 Example `&L` @ RH2 v2.210 (automatic log, 4 records)

```
10:29:28.758 -> &L
10:29:28.771 <- &L<ENQ>humimeter   4814<TAB><SOH>additional data<TAB>calibration<TAB>sensor<TAB>start<TAB>end<TAB>logs<TAB>moisture<TAB>temp<TAB><CR><LF>
                <SOH>01<TAB>relative Luftfeuchte %<TAB>RH2<TAB>25.01.08<TAB>14:20:26<TAB>25.01.08<TAB>14:20:56<TAB>4logs<TAB>32.2%<TAB> 24.7°C<TAB><CR><LF>
                &TCE62
10:29:31.413 -> &=
10:29:31.416 <- &=<ETX>logs<TAB>moisture<TAB>temp<TAB><CR><LF>
                <ETX>No.: 1<TAB>31.6%<TAB> 24.7°C<TAB><CR><LF>
                &TF471
10:29:33.138 -> &=
10:29:33.140 <- &=No.: 2<TAB>35.9%<TAB> 24.7°C<TAB><CR><LF>
                &TFB84
10:29:34.391 -> &=
10:29:34.394 <- &=No.: 3<TAB>31.1%<TAB> 24.7°C<TAB><CR><LF>
                &TFB8F
10:29:35.583 -> &=
10:29:35.586 <- &=No.: 4<TAB>30.5%<TAB> 24.7°C<TAB><CR><LF>
                &TFB8B
10:29:36.806 -> &=
10:29:36.809 <- &=<CR><LF>
```

All 5 checksums ✅. `&S` (all automatic logs, 2 logs × 4 records) and hex dumps: [rh2-v2.210-captures.md](./references/rh2-v2.210-captures.md).

![HTerm: &L on RH2 v2.210](./pics/HTerm_CLI-rh2-v2.210-measure-%26L-hterm.png)

#### 3.6.6 Example `&l` @ RP6 v2.210 (manual log, 4 records)

```
12:02:01.259 -> &l
12:02:01.285 <- &l<ENQ>SN: humimeter   5917<TAB><SOH>additional data<TAB>calibration<TAB>sensor<TAB>start<TAB>end<TAB>logs<TAB>moisture<TAB>temp<TAB><CR><LF>
                <SOH>00<TAB>300kg/m³ Altpapier<TAB>RP6<TAB>25.03.04<TAB>17:32:35<TAB>25.03.04<TAB>17:32:43<TAB>4logs<TAB>17.2%<TAB> 24.5°C<TAB><CR><LF>
                &TCF1C
12:02:03.516 -> &=
12:02:03.525 <- &=<STX>time<TAB>logs<TAB>moisture<TAB>temp<TAB><CR><LF>
                <STX><TAB>25.03.04  17:32:35<TAB>No.: 1<TAB>16.0%<TAB> 24.5°C<TAB><CR><LF>
                &TEF3B
12:02:04.401 -> &=
12:02:04.405 <- &=<STX><TAB>25.03.04  17:32:38<TAB>No.: 2<TAB>20.0%<TAB> 24.5°C<TAB><CR><LF>
                &TF80B
12:02:05.099 -> &=
12:02:05.110 <- &=<STX><TAB>25.03.04  17:32:40<TAB>No.: 3<TAB>17.5%<TAB> 24.5°C<TAB><CR><LF>
                &TF806
12:02:05.766 -> &=
12:02:05.782 <- &=<STX><TAB>25.03.04  17:32:43<TAB>No.: 4<TAB>15.5%<TAB> 24.5°C<TAB><CR><LF>
                &TF804
12:02:07.064 -> &=
12:02:07.078 <- &=<CR><LF>
```

All 5 checksums ✅. Every manual record starts with `<STX>` and carries date + time (compare the automatic log in [3.6.5](#365-example-l--rh2-v2210-automatic-log-4-records)). The RP6 `&L` capture (5 records) shows the same automatic-log format as the RH2. See [rp6-v2.210-captures.md](./references/rp6-v2.210-captures.md).

![HTerm: &l on RP6 v2.210](./pics/rp6-v2.210-CLI-%26l-01.hterm.png)

#### 3.6.7 `&l` / `&L` with no log stored

If no log is stored, the device sends **only** the echo, `<ENQ>` and the serial number + `<TAB>`. There is no header, no checksum and no closing `<CR><LF>`, so the host must **not** wait for a `&T` checksum:

```
12:05:26.010 -> 26 6C                                                         "&l"
12:05:26.022 <- 26 6C 05 53 4E 3A 20 68 75 6D 69 6D 65 74 65 72 20 20 20 35 39 31 37 09
                "&l<ENQ>SN: humimeter   5917<TAB>"                              (RP6 v2.210)
```

💡 A host should use a short timeout after the serial number. If no `<SOH>` follows, the log is empty.

![HTerm: &l on RP6 v2.210 without logs](./pics/rp6-v2.210-CLI-%26l-nologs.hterm.png)

---

### 3.7 Log handshake `&=` `&#` `&!`

After each `&T<CS>` the device **waits** for the host's answer:

| Host sends | Meaning                         | Device does                                       |
|------------|---------------------------------|---------------------------------------------------|
| `&=`       | checksum OK                     | sends the next block                              |
| `&#`       | checksum wrong                  | **repeats** the same block                        |
| `&!`       | abort                           | stops the transfer, returns to the main menu. ⚠️ Added around **14.07.2022**; older firmware doesn't know it |
| nothing    | timeout                         | after **10 s** the display shows an **error** and the transfer stops |

> ⏱️ **Timeout = 10 s**, tested on a device. The firmware sets it as `LogChecksumWaitLimit` = 200 × 50 ms task cycles.
> The old protocol texts ([log-transfer-checksum.md](./references/log-transfer-checksum.md), [2023 version](./references/log-transfer-checksum-2023.md)) say "send within **6 seconds**". That value is out of date. Don't rely on it, and answer as fast as possible.

The device echoes the handshake characters (`&=` → `&=`).

```mermaid
sequenceDiagram
    participant H as Host (PC / App)
    participant D as HMC device
    H->>D: &s
    D-->>H: &s (echo)
    D-->>H: <ENQ>SN …<SOH>header …&T<CS>
    alt checksum ok
        H->>D: &=
    else checksum wrong
        H->>D: &#
        D-->>H: same block again …&T<CS>
        H->>D: &=
    end
    loop every record / every log
        D-->>H: <STX>record …&T<CS>
        H->>D: &=
    end
    D-->>H: <CR><LF> (end)
    Note over H,D: no answer within 10 s → "error" on device display
```

---

### 3.8 Clear logs `&c` `&C`

| Command | Deletes                     |
|---------|-----------------------------|
| `&c`    | all **manual** logs         |
| `&C`    | all **automatic** logs      |

```
-> &c
<- &c          (echo, then the logs are deleted - no further response)
```

Captures (RP6 v2.210, RH2 v2.210): `&c` → `26 63`, `&C` → `26 43`. The device sends only the echo.

⚠️ This cannot be undone. On older firmware `&c` deleted **all** logs (manual and automatic).

---

### 3.9 Auto send ("Online Senden")

If **Auto Send** is turned on in the device menu, the device sends every new logged value **by itself** to the active interface (USB or Bluetooth). It uses the same format as [3.6](#36-send-logs-l-l-s-s): header + the new record, each block with a checksum.

⚠️ **Each block must be confirmed with `&=`**, exactly like a log transfer ([3.7](#37-log-handshake---)). This was tested on a device. Without `&=`, the device shows an error after the 10 s timeout.

Structure (illustrative, see the note below):
```
<ENQ>SN: humimeter   1001<TAB><SOH>additional Data<TAB>calibration<TAB>sensor<TAB>start<TAB>end<TAB>logs<TAB>moisture<TAB>temp<TAB><CR><LF>
<SOH>1ABC2<TAB>S1<TAB>RP5<TAB>11.11.06<TAB>20:00:10<TAB>11.11.06<TAB>20:00:14<TAB>2logs<TAB>0.00%<TAB> 65.0°<TAB><CR><LF>
&TD871&=<STX><TAB>11.11.06  20:00:12<TAB>No.: 2<TAB> 0.0%<TAB> 65.0°C<TAB><CR><LF>
&TEF68&=<CR><LF>
```

> 📝 This example comes from the 2023 text [log-transfer-checksum-2023.md](./references/log-transfer-checksum-2023.md). It is **not a real capture**: its checksums were copied from the log-transfer example and don't match the data. Compute the checksums as described in [chapter 2](#2-cli-checksum-).

> In RCP, auto send is replaced by the *send after action* indication.

---

### 3.10 User adjustment `c` (optional)

Only on devices built with `CmdKalib` (e.g. FS-G / FS-GO).

```
-> c
   … device runs the adjustment (timeout: 320 × 50 ms ≈ 16 s, older devices 10 s)
<- =<CR><LF>                         adjustment OK
<- !<CR><LF>                         adjustment failed / timeout
```

- While the adjustment runs, any other character is answered with `!`.
- Sending `c` again **aborts** the adjustment.
- Legacy devices (FSGO v1.0x) answer with the name of the calibration curve (+ `<CR><LF>`) on success, and with `!` + the name on failure.

---

### 3.11 Legacy and special commands

| Command      | Description                                                         | Status |
|--------------|---------------------------------------------------------------------|--------|
| `>`          | next calibration curve                                              | legacy devices only, disabled in hmc20 firmware |
| `<CR>`       | prompt: device answers `<CR><LF>.` (legacy: `*<CR><LF>`)            | all    |
| `?`          | start / stop the **keyboard remote**                                | only builds with `KeyBoardRemote` |
| `s` `a` `d` `f` | keyboard remote: `s` = ON/OFF, `a` = ESC, `d` = UP, `f` = DOWN (upper case = long press, 3 s) | only builds with `KeyBoardRemote`; ≤ v1.7: `q w e r` |
| `<ESC><ESC><ESC><ESC>` | start the bootloader                                       | only builds with `UseCmdESC4Bootloader` |

The device cannot be switched **on** with the keyboard remote.

---

## 4 Quick reference 🗒️

```
&%           ping                       -> "&%"  (echo of both characters)
&%% / &&%    serial number              -> "&%" / "&&" + "[SN: ]humimeter   5917<TAB>"
%            serial number              -> "humimeter   3194<TAB>"  (only on the active command UART)
&m           measured values            -> "&m" "&S<SN><TAB>&F<v>&T<v>[&B<v>][&A<v>][&W<v>]&T<CS><CR><LF>"
&M           measured values long 2027+ -> "&M" "… &D<yy.mm.dd HH:MM:SS>&X<dev>&n<idx>&N<cc>&T<CS><CR><LF>"
&d           date + time                -> "&dyy.mm.dd HH:MM:SS<CR><LF>"   e.g. "&d26.11.24 16:16:03"
&l / &L      last manual / auto log     -> blocks, each "…&T<CS>", answer each with &= / &# / &!
&s / &S      all manual / auto logs     -> same as &l
&c / &C      clear manual / auto logs   -> "&c" / "&C"
"&mBUSY<CR><LF>"                        -> device is measuring (BMA), try again later
auto logs:   only the 1st record block starts with <ETX>, later records with "No.: n" (no date/time)
```

## 5 References 📂

| Reference                                                                  | Content                                       |
|----------------------------------------------------------------------------|-----------------------------------------------|
| [measure-command-m*.md](./references/measure-command-m.md)                 | `m` / `&m` command, checksum                  |
| [log-transfer-checksum.md](./references/log-transfer-checksum.md), [… 2023](./references/log-transfer-checksum-2023.md) | log transfer, handshake, auto send |
| [legacy ≤ v1.7](./references/legacy-log-transfer-up-to-v1.7.md), [FS-GO](./references/fsgo-v1.02-measure-command.md) | legacy and special versions |
| [bma2-log-captures-2025.md](./references/bma2-log-captures-2025.md)        | BMA2 log captures (2025)                      |
| [RP6](./references/rp6-v2.210-captures.md), [BMA2](./references/bma2-v2.213-captures.md), [BLO](./references/blo-v2.110-captures.md), [LFTD-60](./references/lftd60-captures.md), [RH2](./references/rh2-v2.210-captures.md) | captures 2026-12-01: `&m`, `BUSY`, `&l`, `&L`, `&S`, `&%`, `%`, `&c`, `&C` |
| [RCP-Protocol.md](./references/RCP-Protocol.md)                            | RCP protocol, `&M`, ping / detection          |
| hmc20 firmware Release-26Q4 (internal, not included)                       | CLI command parser and log output             |

All references: [references/README.md](./references/README.md)

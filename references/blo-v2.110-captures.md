# BLO v2.110 - capture (2026-12-01)

BLO device (serial `humimeter   1002`), reached over **TCP port 5000** (IP address `192.168.200.205`) with a TCP terminal tool, through an external **serial-to-Ethernet converter** (Lantronix or WIZnet) on its UART.
BLO devices send **`&H`** instead of `&F` ([CLI 3.3.1](../CLI-Protocol.md#331-value-tags)).

> `->` = host → device, `<-` = device → host. Checksums were recomputed from the captured bytes.

## `&m` - standard format with `&H`

Raw log: [`blo-v2.110-CLI-Measure-&m.log`](./logs/blo-v2.110-CLI-Measure-%26m.log)

```text
09:29:37.696 -> &m
                26 6D
09:29:37.707 <- &m&Shumimeter   1002<TAB>&H14.1&T 23.5°&TF746<CR><LF>
                26 6D 26 53 68 75 6D 69 6D 65 74 65 72 20 20 20 31 30 30 32 09 26 48 31
                34 2E 31 26 54 20 32 33 2E 35 B0 26 54 46 37 34 36 0D 0A
```

| string                  | function                | note                                   |
|-------------------------|-------------------------|----------------------------------------|
| `&m`                    | echo                    | not part of the checksum               |
| `&Shumimeter   1002`    | serial number           | 16 chars                               |
| `<TAB>`                 | end of serial number    |                                        |
| `&H14.1`                | humidity                |                                        |
| `&T 23.5°`              | temperature             | with unit `°`                          |
| `&TF746`                | checksum, tag **`&T`**  |                                        |
| `<CR><LF>`              | end of message          |                                        |

| bytes summed                              | result | matches `F746` |
|-------------------------------------------|--------|----------------|
| `&Shumimeter   1002<TAB>&H14.1&T 23.5°`   | `F746` | ✅             |

Standard format, unlike [LFTD-60 v2.200](./lftd60-captures.md).

---
[⬅ references](./README.md) · [CLI protocol](../CLI-Protocol.md)

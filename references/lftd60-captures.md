# LFTD-60 v2.200 - capture (2026-12-01)

LFTD-60 device, reached over **TCP port 5000** (IP address `192.168.200.209`) with a TCP terminal tool.
The device is connected through an external **serial-to-Ethernet converter** (Lantronix or WIZnet) on its UART.
LFTD devices send **`&H`** instead of `&F` ([CLI 3.3.1](../CLI-Protocol.md#331-value-tags)).

> `->` = host → device, `<-` = device → host. Checksums were recomputed from the captured bytes.

## `&m` - LFTD format

Raw log: [`lftd60-v2.200-CLI-Measure-&m.log`](./logs/lftd60-v2.200-CLI-Measure-%26m.log)

```text
09:25:19.025 -> &m
                26 6D
09:25:19.036 <- m&SLFTD-60     2076&H 73.96&T  1.19&CF8D5
                6D 26 53 4C 46 54 44 2D 36 30 20 20 20 20 20 32 30 37 36 26 48 20 37 33
                2E 39 36 26 54 20 20 31 2E 31 39 26 43 46 38 44 35
```

| string                  | function                | note                                                  |
|-------------------------|-------------------------|-------------------------------------------------------|
| `m`                     | echo                    | only `m` is echoed, **not** `&`                       |
| `&SLFTD-60     2076`    | serial number           | 16 chars, **no `<TAB>`** at the end                   |
| `&H 73.96`              | humidity                | 2 decimals                                            |
| `&T  1.19`              | temperature             | **no unit**                                           |
| `&CF8D5`                | checksum, tag **`&C`**  | ⚠️ the echoed `m` **is counted**, see below           |
| –                       | end                     | **no `<CR><LF>`** in this capture                     |

**Checksum:**

| bytes summed                                          | result | matches `F8D5` |
|-------------------------------------------------------|--------|----------------|
| `&SLFTD-60     2076&H 73.96&T  1.19` (standard rule)  | `F942` | ❌             |
| `m&SLFTD-60     2076&H 73.96&T  1.19` (incl. echo `m`)| `F8D5` | ✅             |

For a standard-format `&H` device, see [BLO v2.110](./blo-v2.110-captures.md).

---
[⬅ references](./README.md) · [CLI protocol](../CLI-Protocol.md)

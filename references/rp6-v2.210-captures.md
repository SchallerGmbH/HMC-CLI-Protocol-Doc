# RP6 firmware v2.210 - captures (2026-12-01)

RP6 (serial `SN: humimeter   5917`): a device **with** the `"SN: "` serial-number prefix. HTerm at **9600 8N1** (USB), and WE Smart Commander (Würth Elektronik) in *transparent* mode at **115200 8N1** for Bluetooth LE (Proteus III).

> Control characters are written as `<SOH>` (0x01), `<STX>` (0x02), `<ETX>` (0x03), `<ENQ>` (0x05), `<TAB>`, `<CR>`, `<LF>`. `->` = host → device, `<-` = device → host. Checksums were recomputed from the captured bytes.

## Ping and serial number

### `&%` - ping (HTerm, ASCII view)

Raw log: [`rp6-v2.210-CLI-&%.hterm.log`](./logs/rp6-v2.210-CLI-%26%25.hterm.log)

The device echoes `&` (this activates the receiving UART as the command UART) and then `%`. In this position `%` is an unknown sub-command, so it is only echoed. **The ping answer `&%` is therefore the echo of the two characters that were sent.**

```text
12:58:44.858 -> &%
12:58:44.868 <- &%
```

<details><summary>hex</summary>

```text
12:58:44.858 ->
26 25
12:58:44.868 <-
26 25
```
</details>

### `&%` - ping (HTerm, hex view)

Raw log: [`rp6-v2.210-CLI-&%.hex.hterm.log`](./logs/rp6-v2.210-CLI-%26%25.hex.hterm.log)

```text
13:19:48.365 -> &%
13:19:48.392 <- &%
```

<details><summary>hex</summary>

```text
13:19:48.365 ->
26 25
13:19:48.392 <-
26 25
```
</details>

![HTerm: &% on RP6](../pics/rp6-v2.210-CLI-%26%25.hterm.png)

### `&%%` - ping + serial number (HTerm, ASCII view)

Raw log: [`rp6-v2.210-CLI-&%%.hterm.log`](./logs/rp6-v2.210-CLI-%26%25%25.hterm.log)

`&%` as above, then the second `%` returns the serial number + `<TAB>` on the now-active command UART.

```text
13:00:06.827 -> &%%
13:00:06.835 <- &%SN: humimeter   5917<TAB>
```

<details><summary>hex</summary>

```text
13:00:06.827 ->
26 25 25
13:00:06.835 <-
26 25 53 4E 3A 20 68 75 6D 69 6D 65 74 65 72 20 20 20 35 39 31 37 09
```
</details>

### `&%%` - ping + serial number (HTerm, hex view)

Raw log: [`rp6-v2.210-CLI-&%%.hex.hterm.log`](./logs/rp6-v2.210-CLI-%26%25%25.hex.hterm.log)

```text
13:20:35.827 -> &%%
13:20:35.838 <- &%SN: humimeter   5917<TAB>
```

<details><summary>hex</summary>

```text
13:20:35.827 ->
26 25 25
13:20:35.838 <-
26 25 53 4E 3A 20 68 75 6D 69 6D 65 74 65 72 20 20 20 35 39 31 37 09
```
</details>

![HTerm: &%% on RP6](../pics/rp6-v2.210-CLI-%26%25%25.hterm.png)

### `&%%` - ping + serial number over Bluetooth LE (WE Smart Commander)

Raw log: [`rp6-v2.210-CLI-&%%.wesm.log`](./logs/rp6-v2.210-CLI-%26%25%25.wesm.log)

Same answer over Bluetooth LE.

```text
13:01:26.509 -> &%%
13:01:26.532 <- &%SN: humimeter   5917<TAB>
```

<details><summary>hex</summary>

```text
13:01:26.509 ->
26 25 25
13:01:26.532 <-
26 25 53 4E 3A 20 68 75 6D 69 6D 65 74 65 72 20 20 20 35 39 31 37 09
```
</details>

![WE Smart Commander: &%% on RP6 over Bluetooth LE](../pics/rp6-v2.210-CLI-%26%25%25.wesm.png)

### `&&%`, then `%` - activate the command UART, then serial number

Raw log: [`rp6-v2.210-CLI-&&%.hterm.log`](./logs/rp6-v2.210-CLI-%26%26%25.hterm.log)

`&&` activates the receiving UART as the command UART (echo `&&`), then `%` returns the serial number. A later `%` alone also works, because this UART is still the active command UART.

```text
12:53:34.584 -> &&%
12:53:34.593 <- &&SN: humimeter   5917<TAB>
12:56:51.603 -> %
12:56:51.610 <- SN: humimeter   5917<TAB>
```

<details><summary>hex</summary>

```text
12:53:34.584 ->
26 26 25
12:53:34.593 <-
26 26 53 4E 3A 20 68 75 6D 69 6D 65 74 65 72 20 20 20 35 39 31 37 09
12:56:51.603 ->
25
12:56:51.610 <-
53 4E 3A 20 68 75 6D 69 6D 65 74 65 72 20 20 20 35 39 31 37 09
```
</details>

## Measured values and logs

### `&m` - measured values (HTerm)

Raw log: [`rp6-v2.210-CLI-&m-01.log`](./logs/rp6-v2.210-CLI-%26m-01.log)

```text
11:58:24.149 -> &m
11:58:24.195 <- &m&SSN: humimeter   5917<TAB>&F74.5&T 24.5°&TF62F<CR><LF>
```

<details><summary>hex</summary>

```text
11:58:24.149 ->
26 6D
11:58:24.195 <-
26 6D 26 53 53 4E 3A 20 68 75 6D 69 6D 65 74 65 72 20 20 20 35 39 31 37
09 26 46 37 34 2E 35 26 54 20 32 34 2E 35 B0 26 54 46 36 32 46 0D 0A
```
</details>

| checksum tag | computed | ok | block starts with |
|---|---|---|---|
| `&TF62F` | `F62F` | ✅ | `&SSN: humimeter   5917<TAB>&F74.…` |

![HTerm: &m on RP6](../pics/rp6-v2.210-CLI-%26m.hterm.png)

### `&m` - measured values over Bluetooth LE (WE Smart Commander)

Raw log: [`rp6-v2.210-CLI-&m.wesm.log`](./logs/rp6-v2.210-CLI-%26m.wesm.log)

Same answer as over USB. The response arrives in several BLE packets.

```text
12:16:36.566 -> &m
12:16:36.603 <- &m&SSN: humimeter   5917<TAB>&F75.0&T 24.5°&TF633<CR><LF>
```

<details><summary>hex</summary>

```text
12:16:36.566 ->
26 6D
12:16:36.603 <-
26 6D 26 53 53 4E 3A 20 68 75 6D 69 6D 65 74 65 72 20 20 20 35 39 31 37
09 26 46 37 35 2E 30 26 54 20 32 34 2E 35 B0 26 54 46 36 33 33 0D 0A
```
</details>

| checksum tag | computed | ok | block starts with |
|---|---|---|---|
| `&TF633` | `F633` | ✅ | `&SSN: humimeter   5917<TAB>&F75.…` |

![WE Smart Commander: &m on RP6 over Bluetooth LE](../pics/rp6-v2.210-CLI-%26m.wesm.png)

### `&l` - last manual log (4 records)

Raw log: [`rp6-v2.210-CLI-&l.hterm.log`](./logs/rp6-v2.210-CLI-%26l.hterm.log)

Every manual-log record starts with `<STX>` and carries date + time.

```text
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

<details><summary>hex</summary>

```text
12:02:01.259 ->
26 6C
12:02:01.285 <-
26 6C 05 53 4E 3A 20 68 75 6D 69 6D 65 74 65 72 20 20 20 35 39 31 37 09
01 61 64 64 69 74 69 6F 6E 61 6C 20 64 61 74 61 09 63 61 6C 69 62 72 61
74 69 6F 6E 09 73 65 6E 73 6F 72 09 73 74 61 72 74 09 65 6E 64 09 6C 6F
67 73 09 6D 6F 69 73 74 75 72 65 09 74 65 6D 70 09 0D 0A 01 30 30 09 33
30 30 6B 67 2F 6D B3 20 41 6C 74 70 61 70 69 65 72 09 52 50 36 09 32 35
2E 30 33 2E 30 34 09 31 37 3A 33 32 3A 33 35 09 32 35 2E 30 33 2E 30 34
09 31 37 3A 33 32 3A 34 33 09 34 6C 6F 67 73 09 31 37 2E 32 25 09 20 32
34 2E 35 B0 43 09 0D 0A 26 54 43 46 31 43
12:02:03.516 ->
26 3D
12:02:03.525 <-
26 3D 02 74 69 6D 65 09 6C 6F 67 73 09 6D 6F 69 73 74 75 72 65 09 74 65
6D 70 09 0D 0A 02 09 32 35 2E 30 33 2E 30 34 20 20 31 37 3A 33 32 3A 33
35 09 4E 6F 2E 3A 20 31 09 31 36 2E 30 25 09 20 32 34 2E 35 B0 43 09 0D
0A 26 54 45 46 33 42
12:02:04.401 ->
26 3D
12:02:04.405 <-
26 3D 02 09 32 35 2E 30 33 2E 30 34 20 20 31 37 3A 33 32 3A 33 38 09 4E
6F 2E 3A 20 32 09 32 30 2E 30 25 09 20 32 34 2E 35 B0 43 09 0D 0A 26 54
46 38 30 42
12:02:05.099 ->
26 3D
12:02:05.110 <-
26 3D 02 09 32 35 2E 30 33 2E 30 34 20 20 31 37 3A 33 32 3A 34 30 09 4E
6F 2E 3A 20 33 09 31 37 2E 35 25 09 20 32 34 2E 35 B0 43 09 0D 0A 26 54
46 38 30 36
12:02:05.766 ->
26 3D
12:02:05.782 <-
26 3D 02 09 32 35 2E 30 33 2E 30 34 20 20 31 37 3A 33 32 3A 34 33 09 4E
6F 2E 3A 20 34 09 31 35 2E 35 25 09 20 32 34 2E 35 B0 43 09 0D 0A 26 54
46 38 30 34
12:02:07.064 ->
26 3D
12:02:07.078 <-
26 3D 0D 0A
```
</details>

| checksum tag | computed | ok | block starts with |
|---|---|---|---|
| `&TCF1C` | `CF1C` | ✅ | `<ENQ>SN: humimeter   5917<TAB><SOH>addit…` |
| `&TEF3B` | `EF3B` | ✅ | `<STX>time<TAB>logs<TAB>moisture<TAB>temp<TAB><CR><LF><STX>…` |
| `&TF80B` | `F80B` | ✅ | `<STX><TAB>25.03.04  17:32:38<TAB>No.: 2<TAB>…` |
| `&TF806` | `F806` | ✅ | `<STX><TAB>25.03.04  17:32:40<TAB>No.: 3<TAB>…` |
| `&TF804` | `F804` | ✅ | `<STX><TAB>25.03.04  17:32:43<TAB>No.: 4<TAB>…` |

![HTerm: &l on RP6](../pics/rp6-v2.210-CLI-%26l-01.hterm.png)

### `&l` - no manual log stored

Raw log: [`rp6-v2.210-CLI-&l-nologs.hterm.log`](./logs/rp6-v2.210-CLI-%26l-nologs.hterm.log)

With **no log stored**, the device sends only the echo, `<ENQ>` and the serial number + `<TAB>`. No header, no checksum, no end `<CR><LF>`.

```text
12:05:26.010 -> &l
12:05:26.022 <- &l<ENQ>SN: humimeter   5917<TAB>
```

<details><summary>hex</summary>

```text
12:05:26.010 ->
26 6C
12:05:26.022 <-
26 6C 05 53 4E 3A 20 68 75 6D 69 6D 65 74 65 72 20 20 20 35 39 31 37 09
```
</details>

![HTerm: &l on RP6 without logs](../pics/rp6-v2.210-CLI-%26l-nologs.hterm.png)

### `&L` - last automatic log (5 records)

Raw log: [`rp6-v2.210-CLI-&L-02.hterm.log`](./logs/rp6-v2.210-CLI-%26L-02.hterm.log)

Only the first record block starts with `<ETX>`. Records have no date/time.

```text
12:10:53.363 -> &L
12:10:53.379 <- &L<ENQ>SN: humimeter   5917<TAB><SOH>additional data<TAB>calibration<TAB>sensor<TAB>start<TAB>end<TAB>logs<TAB>moisture<TAB>temp<TAB><CR><LF>
                <SOH>A0<TAB>300kg/m³ Altpapier<TAB>RP6<TAB>25.03.04<TAB>17:46:00<TAB>25.03.04<TAB>17:46:40<TAB>5logs<TAB>16.5%<TAB> 24.5°C<TAB><CR><LF>
                &TCF09
12:10:56.467 -> &=
12:10:56.484 <- &=<ETX>logs<TAB>moisture<TAB>temp<TAB><CR><LF>
                <ETX>No.: 1<TAB>16.0%<TAB> 24.5°C<TAB><CR><LF>
                &TF476
12:10:57.719 -> &=
12:10:57.732 <- &=No.: 2<TAB>15.0%<TAB> 24.5°C<TAB><CR><LF>
                &TFB91
12:10:58.560 -> &=
12:10:58.564 <- &=No.: 3<TAB>15.5%<TAB> 24.5°C<TAB><CR><LF>
                &TFB8B
12:10:59.288 -> &=
12:10:59.300 <- &=No.: 4<TAB>18.0%<TAB> 24.5°C<TAB><CR><LF>
                &TFB8C
12:10:59.910 -> &=
12:10:59.924 <- &=No.: 5<TAB>18.0%<TAB> 24.5°C<TAB><CR><LF>
                &TFB8B
12:11:00.810 -> &=
12:11:00.820 <- &=<CR><LF>
```

<details><summary>hex</summary>

```text
12:10:53.363 ->
26 4C
12:10:53.379 <-
26 4C 05 53 4E 3A 20 68 75 6D 69 6D 65 74 65 72 20 20 20 35 39 31 37 09
01 61 64 64 69 74 69 6F 6E 61 6C 20 64 61 74 61 09 63 61 6C 69 62 72 61
74 69 6F 6E 09 73 65 6E 73 6F 72 09 73 74 61 72 74 09 65 6E 64 09 6C 6F
67 73 09 6D 6F 69 73 74 75 72 65 09 74 65 6D 70 09 0D 0A 01 41 30 09 33
30 30 6B 67 2F 6D B3 20 41 6C 74 70 61 70 69 65 72 09 52 50 36 09 32 35
2E 30 33 2E 30 34 09 31 37 3A 34 36 3A 30 30 09 32 35 2E 30 33 2E 30 34
09 31 37 3A 34 36 3A 34 30 09 35 6C 6F 67 73 09 31 36 2E 35 25 09 20 32
34 2E 35 B0 43 09 0D 0A 26 54 43 46 30 39
12:10:56.467 ->
26 3D
12:10:56.484 <-
26 3D 03 6C 6F 67 73 09 6D 6F 69 73 74 75 72 65 09 74 65 6D 70 09 0D 0A
03 4E 6F 2E 3A 20 31 09 31 36 2E 30 25 09 20 32 34 2E 35 B0 43 09 0D 0A
26 54 46 34 37 36
12:10:57.719 ->
26 3D
12:10:57.732 <-
26 3D 4E 6F 2E 3A 20 32 09 31 35 2E 30 25 09 20 32 34 2E 35 B0 43 09 0D
0A 26 54 46 42 39 31
12:10:58.560 ->
26 3D
12:10:58.564 <-
26 3D 4E 6F 2E 3A 20 33 09 31 35 2E 35 25 09 20 32 34 2E 35 B0 43 09 0D
0A 26 54 46 42 38 42
12:10:59.288 ->
26 3D
12:10:59.300 <-
26 3D 4E 6F 2E 3A 20 34 09 31 38 2E 30 25 09 20 32 34 2E 35 B0 43 09 0D
0A 26 54 46 42 38 43
12:10:59.910 ->
26 3D
12:10:59.924 <-
26 3D 4E 6F 2E 3A 20 35 09 31 38 2E 30 25 09 20 32 34 2E 35 B0 43 09 0D
0A 26 54 46 42 38 42
12:11:00.810 ->
26 3D
12:11:00.820 <-
26 3D 0D 0A
```
</details>

| checksum tag | computed | ok | block starts with |
|---|---|---|---|
| `&TCF09` | `CF09` | ✅ | `<ENQ>SN: humimeter   5917<TAB><SOH>addit…` |
| `&TF476` | `F476` | ✅ | `<ETX>logs<TAB>moisture<TAB>temp<TAB><CR><LF><ETX>No.: …` |
| `&TFB91` | `FB91` | ✅ | `No.: 2<TAB>15.0%<TAB> 24.5°C<TAB><CR><LF>…` |
| `&TFB8B` | `FB8B` | ✅ | `No.: 3<TAB>15.5%<TAB> 24.5°C<TAB><CR><LF>…` |
| `&TFB8C` | `FB8C` | ✅ | `No.: 4<TAB>18.0%<TAB> 24.5°C<TAB><CR><LF>…` |
| `&TFB8B` | `FB8B` | ✅ | `No.: 5<TAB>18.0%<TAB> 24.5°C<TAB><CR><LF>…` |

![HTerm: &L on RP6](../pics/rp6-v2.210-CLI-%26L-02.hterm.png)

### `&c` - clear manual logs

Raw log: [`rp6-v2.210-CLI-&c-01.hterm.log`](./logs/rp6-v2.210-CLI-%26c-01.hterm.log)

```text
12:04:50.871 -> &c
12:04:50.916 <- &c
```

<details><summary>hex</summary>

```text
12:04:50.871 ->
26 63
12:04:50.916 <-
26 63
```
</details>

### `&C` - clear automatic logs

Raw log: [`rp6-v2.210-CLI-&C-02.hterm.log`](./logs/rp6-v2.210-CLI-%26C-02.hterm.log)

```text
12:07:02.194 -> &C
12:07:02.223 <- &C
```

<details><summary>hex</summary>

```text
12:07:02.194 ->
26 43
12:07:02.223 <-
26 43
```
</details>

![HTerm: &C on RP6](../pics/rp6-v2.210-CLI-%26C-02.hterm.png)


---
[⬅ references](./README.md) · [CLI protocol](../CLI-Protocol.md)

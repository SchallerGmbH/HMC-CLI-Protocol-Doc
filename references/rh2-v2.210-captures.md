# RH2 firmware v2.210 - captures (2026-12-01)

RH2 relative-humidity device (serial `humimeter   4814`), HTerm at **9600 8N1**. The device sends `&F` (not `&H`).

> Control characters are written as `<SOH>` (0x01), `<STX>` (0x02), `<ETX>` (0x03), `<ENQ>` (0x05), `<TAB>`, `<CR>`, `<LF>`. `->` = host → device, `<-` = device → host. Checksums were recomputed from the captured bytes.

### `&m` - measured values (3 requests)

Raw log: [`rh2-v2.210-CLI-Measure-&m-01.log`](./logs/rh2-v2.210-CLI-Measure-%26m-01.log)

```text
10:20:57.136 -> &m
10:20:57.165 <- &m&Shumimeter   4814<TAB>&F31.1&T 25.1°&TF73D<CR><LF>
10:20:58.583 -> &m
10:20:58.604 <- &m&Shumimeter   4814<TAB>&F30.8&T 25.0°&TF738<CR><LF>
10:21:21.616 -> &m
10:21:21.623 <- &m&Shumimeter   4814<TAB>&F29.6&T 25.0°&TF732<CR><LF>
```

<details><summary>hex</summary>

```text
10:20:57.136 ->
26 6D
10:20:57.165 <-
26 6D 26 53 68 75 6D 69 6D 65 74 65 72 20 20 20 34 38 31 34 09 26 46 33
31 2E 31 26 54 20 32 35 2E 31 B0 26 54 46 37 33 44 0D 0A
10:20:58.583 ->
26 6D
10:20:58.604 <-
26 6D 26 53 68 75 6D 69 6D 65 74 65 72 20 20 20 34 38 31 34 09 26 46 33
30 2E 38 26 54 20 32 35 2E 30 B0 26 54 46 37 33 38 0D 0A
10:21:21.616 ->
26 6D
10:21:21.623 <-
26 6D 26 53 68 75 6D 69 6D 65 74 65 72 20 20 20 34 38 31 34 09 26 46 32
39 2E 36 26 54 20 32 35 2E 30 B0 26 54 46 37 33 32 0D 0A
```
</details>

| checksum tag | computed | ok | block starts with |
|---|---|---|---|
| `&TF73D` | `F73D` | ✅ | `&Shumimeter   4814<TAB>&F31.1&T …` |
| `&TF738` | `F738` | ✅ | `&Shumimeter   4814<TAB>&F30.8&T …` |
| `&TF732` | `F732` | ✅ | `&Shumimeter   4814<TAB>&F29.6&T …` |

![HTerm: &m on RH2](../pics/HTerm_CLI-rh2-v2.210-measure-%26m-hterm.png)

### `&m` - IRT mode

Raw log: [`rh2-v2.210-CLI-Measure-&m-03-IRT.log`](./logs/rh2-v2.210-CLI-Measure-%26m-03-IRT.log)

IRT = **infrared temperature**: in this mode the device measures only a temperature, so the moisture value is **empty** (`&F` directly followed by `&T`), and the temperature has no leading space and no unit.

```text
11:24:11.457 -> &m
11:24:11.463 <- &m&Shumimeter   4814<TAB>&F&T24.5&TF8CD<CR><LF>
```

<details><summary>hex</summary>

```text
11:24:11.457 ->
26 6D
11:24:11.463 <-
26 6D 26 53 68 75 6D 69 6D 65 74 65 72 20 20 20 34 38 31 34 09 26 46 26
54 32 34 2E 35 26 54 46 38 43 44 0D 0A
```
</details>

| checksum tag | computed | ok | block starts with |
|---|---|---|---|
| `&TF8CD` | `F8CD` | ✅ | `&Shumimeter   4814<TAB>&F&T24.5…` |

![HTerm: &m on RH2 in IRT mode](../pics/HTerm_CLI-rh2-v2.210-measure-%26m-IRT.png)

### `&L` - last automatic log (4 records)

Raw log: [`rh2-v2.210-CLI-Logs-&L-01.log`](./logs/rh2-v2.210-CLI-Logs-%26L-01.log)

Automatic logs: only the first record block starts with `<ETX>`, and the records have no date/time.

```text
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

<details><summary>hex</summary>

```text
10:29:28.758 ->
26 4C
10:29:28.771 <-
26 4C 05 68 75 6D 69 6D 65 74 65 72 20 20 20 34 38 31 34 09 01 61 64 64
69 74 69 6F 6E 61 6C 20 64 61 74 61 09 63 61 6C 69 62 72 61 74 69 6F 6E
09 73 65 6E 73 6F 72 09 73 74 61 72 74 09 65 6E 64 09 6C 6F 67 73 09 6D
6F 69 73 74 75 72 65 09 74 65 6D 70 09 0D 0A 01 30 31 09 72 65 6C 61 74
69 76 65 20 4C 75 66 74 66 65 75 63 68 74 65 20 25 09 52 48 32 09 32 35
2E 30 31 2E 30 38 09 31 34 3A 32 30 3A 32 36 09 32 35 2E 30 31 2E 30 38
09 31 34 3A 32 30 3A 35 36 09 34 6C 6F 67 73 09 33 32 2E 32 25 09 20 32
34 2E 37 B0 43 09 0D 0A 26 54 43 45 36 32
10:29:31.413 ->
26 3D
10:29:31.416 <-
26 3D 03 6C 6F 67 73 09 6D 6F 69 73 74 75 72 65 09 74 65 6D 70 09 0D 0A
03 4E 6F 2E 3A 20 31 09 33 31 2E 36 25 09 20 32 34 2E 37 B0 43 09 0D 0A
26 54 46 34 37 31
10:29:33.138 ->
26 3D
10:29:33.140 <-
26 3D 4E 6F 2E 3A 20 32 09 33 35 2E 39 25 09 20 32 34 2E 37 B0 43 09 0D
0A 26 54 46 42 38 34
10:29:34.391 ->
26 3D
10:29:34.394 <-
26 3D 4E 6F 2E 3A 20 33 09 33 31 2E 31 25 09 20 32 34 2E 37 B0 43 09 0D
0A 26 54 46 42 38 46
10:29:35.583 ->
26 3D
10:29:35.586 <-
26 3D 4E 6F 2E 3A 20 34 09 33 30 2E 35 25 09 20 32 34 2E 37 B0 43 09 0D
0A 26 54 46 42 38 42
10:29:36.806 ->
26 3D
10:29:36.809 <-
26 3D 0D 0A
```
</details>

| checksum tag | computed | ok | block starts with |
|---|---|---|---|
| `&TCE62` | `CE62` | ✅ | `<ENQ>humimeter   4814<TAB><SOH>additiona…` |
| `&TF471` | `F471` | ✅ | `<ETX>logs<TAB>moisture<TAB>temp<TAB><CR><LF><ETX>No.: …` |
| `&TFB84` | `FB84` | ✅ | `No.: 2<TAB>35.9%<TAB> 24.7°C<TAB><CR><LF>…` |
| `&TFB8F` | `FB8F` | ✅ | `No.: 3<TAB>31.1%<TAB> 24.7°C<TAB><CR><LF>…` |
| `&TFB8B` | `FB8B` | ✅ | `No.: 4<TAB>30.5%<TAB> 24.7°C<TAB><CR><LF>…` |

![HTerm: &L on RH2](../pics/HTerm_CLI-rh2-v2.210-measure-%26L-hterm.png)

### `&S` - all automatic logs (2 logs × 4 records)

Raw log: [`rh2-v2.210-CLI-Logs-&S-01.log`](./logs/rh2-v2.210-CLI-Logs-%26S-01.log)

```text
10:33:35.818 -> &S
10:33:35.831 <- &S<ENQ>humimeter   4814<TAB><SOH>additional data<TAB>calibration<TAB>sensor<TAB>start<TAB>end<TAB>logs<TAB>moisture<TAB>temp<TAB><CR><LF>
                <SOH>00<TAB>relative Luftfeuchte %<TAB>RH2<TAB>25.01.08<TAB>14:19:45<TAB>25.01.08<TAB>14:20:15<TAB>4logs<TAB>31.9%<TAB> 24.7°C<TAB><CR><LF>
                &TCE59
10:33:37.858 -> &=
10:33:37.861 <- &=<ETX>logs<TAB>moisture<TAB>temp<TAB><CR><LF>
                <ETX>No.: 1<TAB>29.9%<TAB> 24.7°C<TAB><CR><LF>
                &TF467
10:33:38.922 -> &=
10:33:38.925 <- &=No.: 2<TAB>29.8%<TAB> 24.7°C<TAB><CR><LF>
                &TFB82
10:33:40.250 -> &=
10:33:40.253 <- &=No.: 3<TAB>36.5%<TAB> 24.7°C<TAB><CR><LF>
                &TFB86
10:33:41.443 -> &=
10:33:41.446 <- &=No.: 4<TAB>31.6%<TAB> 24.7°C<TAB><CR><LF>
                &TFB89
10:33:42.553 -> &=
10:33:42.556 <- &=<SOH>additional data<TAB>calibration<TAB>sensor<TAB>start<TAB>end<TAB>logs<TAB>moisture<TAB>temp<TAB><CR><LF>
                <SOH>01<TAB>relative Luftfeuchte %<TAB>RH2<TAB>25.01.08<TAB>14:20:26<TAB>25.01.08<TAB>14:20:56<TAB>4logs<TAB>32.2%<TAB> 24.7°C<TAB><CR><LF>
                &TD371
10:33:43.716 -> &=
10:33:43.718 <- &=<ETX>logs<TAB>moisture<TAB>temp<TAB><CR><LF>
                <ETX>No.: 1<TAB>31.6%<TAB> 24.7°C<TAB><CR><LF>
                &TF471
10:33:44.631 -> &=
10:33:44.634 <- &=No.: 2<TAB>35.9%<TAB> 24.7°C<TAB><CR><LF>
                &TFB84
10:33:45.583 -> &=
10:33:45.586 <- &=No.: 3<TAB>31.1%<TAB> 24.7°C<TAB><CR><LF>
                &TFB8F
10:33:46.536 -> &=
10:33:46.539 <- &=No.: 4<TAB>30.5%<TAB> 24.7°C<TAB><CR><LF>
                &TFB8B
10:33:47.616 -> &=
10:33:47.618 <- &=<CR><LF>
```

<details><summary>hex</summary>

```text
10:33:35.818 ->
26 53
10:33:35.831 <-
26 53 05 68 75 6D 69 6D 65 74 65 72 20 20 20 34 38 31 34 09 01 61 64 64
69 74 69 6F 6E 61 6C 20 64 61 74 61 09 63 61 6C 69 62 72 61 74 69 6F 6E
09 73 65 6E 73 6F 72 09 73 74 61 72 74 09 65 6E 64 09 6C 6F 67 73 09 6D
6F 69 73 74 75 72 65 09 74 65 6D 70 09 0D 0A 01 30 30 09 72 65 6C 61 74
69 76 65 20 4C 75 66 74 66 65 75 63 68 74 65 20 25 09 52 48 32 09 32 35
2E 30 31 2E 30 38 09 31 34 3A 31 39 3A 34 35 09 32 35 2E 30 31 2E 30 38
09 31 34 3A 32 30 3A 31 35 09 34 6C 6F 67 73 09 33 31 2E 39 25 09 20 32
34 2E 37 B0 43 09 0D 0A 26 54 43 45 35 39
10:33:37.858 ->
26 3D
10:33:37.861 <-
26 3D 03 6C 6F 67 73 09 6D 6F 69 73 74 75 72 65 09 74 65 6D 70 09 0D 0A
03 4E 6F 2E 3A 20 31 09 32 39 2E 39 25 09 20 32 34 2E 37 B0 43 09 0D 0A
26 54 46 34 36 37
10:33:38.922 ->
26 3D
10:33:38.925 <-
26 3D 4E 6F 2E 3A 20 32 09 32 39 2E 38 25 09 20 32 34 2E 37 B0 43 09 0D
0A 26 54 46 42 38 32
10:33:40.250 ->
26 3D
10:33:40.253 <-
26 3D 4E 6F 2E 3A 20 33 09 33 36 2E 35 25 09 20 32 34 2E 37 B0 43 09 0D
0A 26 54 46 42 38 36
10:33:41.443 ->
26 3D
10:33:41.446 <-
26 3D 4E 6F 2E 3A 20 34 09 33 31 2E 36 25 09 20 32 34 2E 37 B0 43 09 0D
0A 26 54 46 42 38 39
10:33:42.553 ->
26 3D
10:33:42.556 <-
26 3D 01 61 64 64 69 74 69 6F 6E 61 6C 20 64 61 74 61 09 63 61 6C 69 62
72 61 74 69 6F 6E 09 73 65 6E 73 6F 72 09 73 74 61 72 74 09 65 6E 64 09
6C 6F 67 73 09 6D 6F 69 73 74 75 72 65 09 74 65 6D 70 09 0D 0A 01 30 31
09 72 65 6C 61 74 69 76 65 20 4C 75 66 74 66 65 75 63 68 74 65 20 25 09
52 48 32 09 32 35 2E 30 31 2E 30 38 09 31 34 3A 32 30 3A 32 36 09 32 35
2E 30 31 2E 30 38 09 31 34 3A 32 30 3A 35 36 09 34 6C 6F 67 73 09 33 32
2E 32 25 09 20 32 34 2E 37 B0 43 09 0D 0A 26 54 44 33 37 31
10:33:43.716 ->
26 3D
10:33:43.718 <-
26 3D 03 6C 6F 67 73 09 6D 6F 69 73 74 75 72 65 09 74 65 6D 70 09 0D 0A
03 4E 6F 2E 3A 20 31 09 33 31 2E 36 25 09 20 32 34 2E 37 B0 43 09 0D 0A
26 54 46 34 37 31
10:33:44.631 ->
26 3D
10:33:44.634 <-
26 3D 4E 6F 2E 3A 20 32 09 33 35 2E 39 25 09 20 32 34 2E 37 B0 43 09 0D
0A 26 54 46 42 38 34
10:33:45.583 ->
26 3D
10:33:45.586 <-
26 3D 4E 6F 2E 3A 20 33 09 33 31 2E 31 25 09 20 32 34 2E 37 B0 43 09 0D
0A 26 54 46 42 38 46
10:33:46.536 ->
26 3D
10:33:46.539 <-
26 3D 4E 6F 2E 3A 20 34 09 33 30 2E 35 25 09 20 32 34 2E 37 B0 43 09 0D
0A 26 54 46 42 38 42
10:33:47.616 ->
26 3D
10:33:47.618 <-
26 3D 0D 0A
```
</details>

| checksum tag | computed | ok | block starts with |
|---|---|---|---|
| `&TCE59` | `CE59` | ✅ | `<ENQ>humimeter   4814<TAB><SOH>additiona…` |
| `&TF467` | `F467` | ✅ | `<ETX>logs<TAB>moisture<TAB>temp<TAB><CR><LF><ETX>No.: …` |
| `&TFB82` | `FB82` | ✅ | `No.: 2<TAB>29.8%<TAB> 24.7°C<TAB><CR><LF>…` |
| `&TFB86` | `FB86` | ✅ | `No.: 3<TAB>36.5%<TAB> 24.7°C<TAB><CR><LF>…` |
| `&TFB89` | `FB89` | ✅ | `No.: 4<TAB>31.6%<TAB> 24.7°C<TAB><CR><LF>…` |
| `&TD371` | `D371` | ✅ | `<SOH>additional data<TAB>calibration…` |
| `&TF471` | `F471` | ✅ | `<ETX>logs<TAB>moisture<TAB>temp<TAB><CR><LF><ETX>No.: …` |
| `&TFB84` | `FB84` | ✅ | `No.: 2<TAB>35.9%<TAB> 24.7°C<TAB><CR><LF>…` |
| `&TFB8F` | `FB8F` | ✅ | `No.: 3<TAB>31.1%<TAB> 24.7°C<TAB><CR><LF>…` |
| `&TFB8B` | `FB8B` | ✅ | `No.: 4<TAB>30.5%<TAB> 24.7°C<TAB><CR><LF>…` |

![HTerm: &S on RH2](../pics/HTerm_CLI-rh2-v2.210-measure-%26S-hterm.png)

### `&C` - clear automatic logs

Raw log: [`rh2-v2.210-CLI-ClearLogs-&C.log`](./logs/rh2-v2.210-CLI-ClearLogs-%26C.log)

```text
10:35:15.969 -> &C
10:35:15.975 <- &C
```

<details><summary>hex</summary>

```text
10:35:15.969 ->
26 43
10:35:15.975 <-
26 43
```
</details>

`rh2-v2.210-CLI-Measure-&m-02.log` is identical to `-01`.


---
[⬅ references](./README.md) · [CLI protocol](../CLI-Protocol.md)

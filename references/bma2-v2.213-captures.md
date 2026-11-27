# BMA2 firmware v2.213 - captures (2026-12-01)

BMA2 (serial `humimeter   2277`), HTerm at **115200 8N1**.

> Control characters are written as `<SOH>` (0x01), `<STX>` (0x02), `<ETX>` (0x03), `<ENQ>` (0x05), `<TAB>`, `<CR>`, `<LF>`. `->` = host → device, `<-` = device → host. Checksums were recomputed from the captured bytes.

### `&m` - idle (no sample)

Raw log: [`bma2-v2.213-CLI-Measure-&m.log`](./logs/bma2-v2.213-CLI-Measure-%26m.log)

```text
10:51:06.562 -> &m
10:51:06.563 <- &m&Shumimeter   2277<TAB>&F 0.0&T 24°&B   0&A   0&TF5C2<CR><LF>
```

<details><summary>hex</summary>

```text
10:51:06.562 ->
26 6D
10:51:06.563 <-
26 6D 26 53 68 75 6D 69 6D 65 74 65 72 20 20 20 32 32 37 37 09 26 46 20
30 2E 30 26 54 20 32 34 B0 26 42 20 20 20 30 26 41 20 20 20 30 26 54 46
35 43 32 0D 0A
```
</details>

| checksum tag | computed | ok | block starts with |
|---|---|---|---|
| `&TF5C2` | `F5C2` | ✅ | `&Shumimeter   2277<TAB>&F 0.0&T …` |

### `&m` - after a measurement

Raw log: [`bma2-v2.213-CLI-Measure-&m-02.log`](./logs/bma2-v2.213-CLI-Measure-%26m-02.log)

```text
10:57:10.039 -> &m
10:57:10.044 <- &m&Shumimeter   2277<TAB>&F70.0&T 26°&B 254&A  76&TF561<CR><LF>
```

<details><summary>hex</summary>

```text
10:57:10.039 ->
26 6D
10:57:10.044 <-
26 6D 26 53 68 75 6D 69 6D 65 74 65 72 20 20 20 32 32 37 37 09 26 46 37
30 2E 30 26 54 20 32 36 B0 26 42 20 32 35 34 26 41 20 20 37 36 26 54 46
35 36 31 0D 0A
```
</details>

| checksum tag | computed | ok | block starts with |
|---|---|---|---|
| `&TF561` | `F561` | ✅ | `&Shumimeter   2277<TAB>&F70.0&T …` |

![HTerm: &m on BMA2 v2.213 (1)](../pics/HTerm_CLI-bma2-v2.213-Measure-%26m-01.png)

![HTerm: &m on BMA2 v2.213 (2)](../pics/HTerm_CLI-bma2-v2.213-Measure-%26m-02.png)

### `&m` while measuring → `BUSY`

Raw log: [`bma2-v2.213-CLI-Measure-&m-BUSY.log`](./logs/bma2-v2.213-CLI-Measure-%26m-BUSY.log)

```text
10:55:23.221 -> &m
10:55:23.244 <- &mBUSY<CR><LF>
```

<details><summary>hex</summary>

```text
10:55:23.221 ->
26 6D
10:55:23.244 <-
26 6D 42 55 53 59 0D 0A
```
</details>

Raw ASCII view of the second `&m`: [`bma2-v2.213-CLI-Measure-&m-02-RAW.log`](./logs/bma2-v2.213-CLI-Measure-%26m-02-RAW.log)


---
[⬅ references](./README.md) · [CLI protocol](../CLI-Protocol.md)

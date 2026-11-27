# FS-G v2.210 - get date + time `&d`

Capture of the CLI command `&d` on an FS-G with firmware v2.210, made with HTerm 0.8.9 over USB at **9600 8N1**.

| | |
|---|---|
| original file | [`fsg-v2.210-getdate-command.log`](./fsg-v2.210-getdate-command.log) |
| type | terminal capture |

## Capture

```text
->	&d
	26 64
<-	&d26.11.24 16:16:03<\r><\n>
	26 64 32 36 2E 31 31 2E 32 34 20 31 36 3A 31 36 3A 30 33 0D 0A
```

## Decoded

| bytes (hex)                    | text         | meaning                      |
|--------------------------------|--------------|------------------------------|
| `26 64`                        | `&d`         | echo of the command          |
| `32 36 2E 31 31 2E 32 34`      | `26.11.24`   | date `yy.mm.dd` = 2026-11-24 |
| `20`                           | ` `          | space                        |
| `31 36 3A 31 36 3A 30 33`      | `16:16:03`   | time `HH:MM:SS`              |
| `0D 0A`                        | `<CR><LF>`   | end of message               |

## Screenshot

![HTerm: &d on FS-G v2.210](../pics/HTerm_CLI_GetDate.png)

---
[⬅ references](./README.md) · [CLI protocol](../CLI-Protocol.md#35-date--time-d)

# Log header example

Short capture of a log header with checksum.

| | |
|---|---|
| original file | `1st.txt` |
| type | original protocol description (Schaller Messtechnik), unchanged text |

> Control characters in the original file are written here as `<SOH>` (0x01), `<STX>` (0x02), `<EOT>` (0x04), `<ENQ>` (0x05). Tabs are kept as real tab characters. Original encoding: Windows-1252, converted to UTF-8.

```text
&s<ENQ>SN: humimeter   1001	<SOH>additional Data	calibration	start	end	logs	moisture	temp
<SOH>1ABC2	S1	11.11.06	20:00:10	11.11.06	20:00:14	4logs	0.00%	 65.0Â°
&TD871
```

---
[⬅ references](./README.md) · [CLI protocol](../CLI-Protocol.md)

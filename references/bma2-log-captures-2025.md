# BMA2 log captures (2025)

Captures of `&l` (send last manual log) on a BMA2 (serial `humimeter   2232`), 2025-09-12.
Two firmware variants: **standard** (column `atro` = atro weight in kg/m³) and **heating value** ("Heizwert", column `atro` = heating value in MJ/m³).

> Control characters in the original file are written here as `<SOH>` (0x01), `<STX>` (0x02), `<EOT>` (0x04), `<ENQ>` (0x05). Tabs are kept as real tab characters. Original encoding: Windows-1252, converted to UTF-8.

## Standard

original files: `output_2025-standard-hex.log`, `output_2025-standard*.log`

### Text

```text
&l<ENQ>humimeter   2232	<SOH>additional data	calibration	sensor	start	end	logs	temp	moisture	bulk	atro	
<SOH>BM 2	Hackgut	BMA	25.09.12	07:01:58	25.09.12	07:01:58	1logs	 21.0°	39.5%	268kg/m³	162kg/m³A	
&TCA52&=<STX>time	logs	temp	moisture	bulk	atro	
<STX>	25.09.12  07:01:58	No.: 1	 21.0°	39.5%	268kg/m³	162kg/m³ A	
&TE613&=
```

### Hex

```text
26 6C 05 68 75 6D 69 6D 65 74 65 72 20 20 20 32 32 33 32 09 01 61 64 64
69 74 69 6F 6E 61 6C 20 64 61 74 61 09 63 61 6C 69 62 72 61 74 69 6F 6E
09 73 65 6E 73 6F 72 09 73 74 61 72 74 09 65 6E 64 09 6C 6F 67 73 09 74
65 6D 70 09 6D 6F 69 73 74 75 72 65 09 62 75 6C 6B 09 61 74 72 6F 09 0D
0A 01 42 4D 20 32 09 48 61 63 6B 67 75 74 09 42 4D 41 09 32 35 2E 30 39
2E 31 32 09 30 37 3A 30 31 3A 35 38 09 32 35 2E 30 39 2E 31 32 09 30 37
3A 30 31 3A 35 38 09 31 6C 6F 67 73 09 20 32 31 2E 30 B0 09 33 39 2E 35
25 09 32 36 38 6B 67 2F 6D B3 09 31 36 32 6B 67 2F 6D B3 41 09 0D 0A 26
54 43 41 35 32 26 3D 02 74 69 6D 65 09 6C 6F 67 73 09 74 65 6D 70 09 6D
6F 69 73 74 75 72 65 09 62 75 6C 6B 09 61 74 72 6F 09 0D 0A 02 09 32 35
2E 30 39 2E 31 32 20 20 30 37 3A 30 31 3A 35 38 09 4E 6F 2E 3A 20 31 09
20 32 31 2E 30 B0 09 33 39 2E 35 25 09 32 36 38 6B 67 2F 6D B3 09 31 36
32 6B 67 2F 6D B3 20 41 09 0D 0A 26 54 45 36 31 33 26 3D 0D 0A
```

### Screenshots

![BMA2 standard - HTerm](../pics/bma2-log-standard-hterm.png)

![BMA2 standard - LogMemorizer 3](../pics/bma2-log-standard-logmemorizer3.png)

## Heating value (Heizwert)

original files: `output_2025-heizwert-hex.log`, `output_2025-heizwert*.log`

### Text

```text
&l<ENQ>humimeter   2232	<SOH>additional data	calibration	sensor	start	end	logs	temp	moisture	bulk	atro	
<SOH>BM 2	Hackgut	BMA	25.09.12	07:01:58	25.09.12	07:01:58	1logs	 21.0°	39.5%	268kg/m³	2915MJ/m³	
&TCA96&=<STX>time	logs	temp	moisture	bulk	atro	
<STX>	25.09.12  07:01:58	No.: 1	 21.0°	39.5%	268kg/m³	2915MJ/m³	
&TE677&=
```

### Hex

```text
26 6C 05 68 75 6D 69 6D 65 74 65 72 20 20 20 32 32 33 32 09 01 61 64 64
69 74 69 6F 6E 61 6C 20 64 61 74 61 09 63 61 6C 69 62 72 61 74 69 6F 6E
09 73 65 6E 73 6F 72 09 73 74 61 72 74 09 65 6E 64 09 6C 6F 67 73 09 74
65 6D 70 09 6D 6F 69 73 74 75 72 65 09 62 75 6C 6B 09 61 74 72 6F 09 0D
0A 01 42 4D 20 32 09 48 61 63 6B 67 75 74 09 42 4D 41 09 32 35 2E 30 39
2E 31 32 09 30 37 3A 30 31 3A 35 38 09 32 35 2E 30 39 2E 31 32 09 30 37
3A 30 31 3A 35 38 09 31 6C 6F 67 73 09 20 32 31 2E 30 B0 09 33 39 2E 35
25 09 32 36 38 6B 67 2F 6D B3 09 32 39 31 35 4D 4A 2F 6D B3 09 0D 0A 26
54 43 41 39 36 26 3D 02 74 69 6D 65 09 6C 6F 67 73 09 74 65 6D 70 09 6D
6F 69 73 74 75 72 65 09 62 75 6C 6B 09 61 74 72 6F 09 0D 0A 02 09 32 35
2E 30 39 2E 31 32 20 20 30 37 3A 30 31 3A 35 38 09 4E 6F 2E 3A 20 31 09
20 32 31 2E 30 B0 09 33 39 2E 35 25 09 32 36 38 6B 67 2F 6D B3 09 32 39
31 35 4D 4A 2F 6D B3 09 0D 0A 26 54 45 36 37 37 26 3D 0D 0A
```

### Screenshots

![BMA2 heating value - HTerm](../pics/bma2-log-heating-value-hterm.png)

![BMA2 heating value - LogMemorizer 3](../pics/bma2-log-heating-value-logmemorizer3.png)

---
[⬅ references](./README.md) · [CLI protocol](../CLI-Protocol.md)

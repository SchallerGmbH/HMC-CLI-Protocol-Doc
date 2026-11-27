# Measure command `&m` - BMA firmware v2.202

Adds the `BUSY<CR><LF>` answer while the device is measuring.

| | |
|---|---|
| original file | `data protocol_Command_measure_BMA-v2.202.txt` |
| type | original protocol description (Schaller Messtechnik), unchanged text |

```text
 Data protocol for humimeter.com-devices to recive data on PC by request

 After Power up the device sends the name of the actual calibration curve.

 **************************
 send the measure values
 **************************
 Send Command "&m" [char 109] to the device

 For this feature the device has to be in the measure mode (standard after power up)
 The device send back all measuring values which are available

send "&m"
&Shumimeter   2000<9>&F17.6&T 25°&B 223&A 184&TF55F<\r><\n>

[&s][SPACE]<Serialnumber(16char)>[TAB][&F][43.6][&T] 85.0°[&B] 223[A] 184[&C]F734[CR][LF]
[&F]= Moisture level
[&T]= Temperature
[&B]= Bulk Density
[&A]= Atro Weight
[&C]= Checksum

*** checksum calculation ***
Acummulate all signs an special charaters in the line exept the checksum itself  and  XOR the sum with FFFF

for example (in Dez).
&   =  038
S   =  083
h   =  104
u   =  117
m   =  109
i   =  105
m   =  109
e   =  101
t   =  116
e   =  101
r   =  114
[ ] =  032
[ ] =  032
[ ] =  032
2   =  050
0   =  048
0   =  048
0   =  048
tab =  009
&   =  038
F   =  070
1   =  049
7   =  055
.   =  046
6   =  054
&   =  038
T   =  084
[ ] =  032
2   =  050
5   =  053
°   =  176
&   =  038
B   =  066
[ ] =  032
2   =  050
2   =  050
3   =  051
&   =  038
A   =  065
[ ] =  032
1   =  049
8   =  056
4   =  052
================================================
sum= 2720 -> 2Hex =  AA0  -> Xor FFFF =  F55F
================================================


For newer Versions, the Device will answer with "BUSY[CR][LF]" if the Device is in Measuring mode on the following commands:
&l  sent last manual log
&L  sent last automatic log
&s  send all manual logs
&S  send all automatic logs
&c  delete all logs
&m  get measured values
```

---
[⬅ references](./README.md) · [CLI protocol](../CLI-Protocol.md)

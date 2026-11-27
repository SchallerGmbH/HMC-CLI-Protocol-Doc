# Measure command `m` / `&m` - USB and Bluetooth

Same as the standard version, plus: USB uses `m`, Bluetooth needs `&m`.

| | |
|---|---|
| original file | `data protocol_Command_measure_Bluetooth.txt` |
| type | original protocol description (Schaller Messtechnik), unchanged text |

```text
 Data protocol for humimeter.com-devices to recive data on PC by request

 After Power up the device sends the name of the actual calibration curve.

 **************************
 send the measure values
 **************************
 USB Connection: Send Command "m" [char 109] to the device
 Bluetooth Connection: Send Command "&m" [char 38 + 109] to the device

 For this feature the device has to be in the measure mode (standard after power up)
 The device send back all measuring values which are available

send "m" or send "&m"
&Shumimeter   0643<9>&F43.6&T 85.0°&CF734 CRLF

[&s][SPACE]<Serialnumber(16char)>[TAB][&F][43.6][&T] 85.0°[&C]F734[CR][LF]
[&F]= Moisture level
[&T]= Temperature
[&B]= Bulk Density
[&A]= atro weight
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
0   =  048 
6   =  054
4   =  052 
3   =  051 
tab =  009
&   =  038 
F   =  070 
4   =  052 
3   =  051 
.   =  046 
6   =  054
&   =  038 
T   =  084 
[ ] =  032
8   =  056
5   =  053
.   =  046
0   =  048
°   =  176
================================================
sum= 2251 -> 2Hex =  8CB  -> Xor FFFF =  F734
================================================

*********************************
 changing the calibration curve
 *********************************
 increase the calibration curve by sending a ">" [char 62]

***************************
 make an user Adjustment
***************************

 send "c"  [char 099]

 when adjustment is successfully  the actual calibration curve is the response

 when adjustment failed the device stands in the adjust function. (you have to define a time out)
 by sending a "m" you get the response "!" [char 33]
 by sending a "c" again you can abort the adjustment function
```

---
[⬅ references](./README.md) · [CLI protocol](../CLI-Protocol.md)

# FS-GO v1.02 (2016-10-03) - measure command and adjustment

Like v1.01, plus weight `&W`.

| | |
|---|---|
| original file | `Dataprotocol_Cmd_m_FSGO_102.txt` |
| type | original protocol description (Schaller Messtechnik), unchanged text |

```text
 Data protocol for humimeter.com-devices to recive data on PC by request
 

 Version 1.02           Date: 2016.10.03                Author: Ing. Doppler Martin

 Content.
 * Power Up
 * send the measure values
 * checksum calculation
 * make an user Adjustment
 * recieve the Calibration Name
 * prompt

 **************************
 Power Up
 **************************
 After Power up the device initializing mode until it sends the name of the actual calibration curve.
 It´s not allowed to send controlls before the device is ready!

 **************************
 send the measure values
 **************************
 Send Command "m" [char 109] to the device

 For this feature the device has to be in the measure mode (standard after power up)
 It´s not recommendet to take measuring values faster than 250ms.
 The device send back all measuring values which are available

send "m"
&Shumimeter   1000<9>&F 0.0&T 65&B  -3&W 250&CF631<\r><\n>


[&s][SPACE]<Serialnumber(16char)>[TAB][&F][ 0.0][&T] 65.0[&B]  -3[&W] 250[&C]F631[CR][LF]
[&F]= Moisture level
[&T]= Temperature
[&B]= Bulk Density
[&W]= Weigth
[&C]= Checksum
<9> = Tab
<\r>= CR
<\n>= LF

****************************
 checksum calculation
****************************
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
1   =  049
0   =  048
0   =  048
0   =  048
tab =  009
&   =  038
F   =  070
[ ] =  032
0   =  048
.   =  046
0   =  048
&   =  038
T   =  084
[ ] =  032
6   =  054
5   =  053
&   =  038
B   =  066
[ ] =  032
[ ] =  032
-   =  045
3   =  051
&   =  038
W   =  087
[ ] =  032
2   =  050
5   =  053
0   =  048


================================================
sum= 2510 -> 2Hex =  9CE  -> Xor FFFF =  F631
================================================



***************************
 make an user Adjustment
***************************

 send 'c'  [char 099]

 when adjustment is successfully  the actual "calibration curve" + [CR][LF] is the response

 when adjustment failed the adjustment will be abortet after 10 sek and you get the response
 '!' [char 33] +  "calibration curve" + [CR][LF]

********************************
 Recieve the Calibration Name
********************************
  Every Time the device is getting to the Measuring Window the aktually calibration curve will be send. (max. 16 Chars + [CR][LF])

********************************
 prompt
********************************
 send  [CR] and you will get a '*' + [CR][LF];
```

---
[⬅ references](./README.md) · [CLI protocol](../CLI-Protocol.md)

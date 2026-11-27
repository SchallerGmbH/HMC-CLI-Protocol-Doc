# Log transfer with checksum and handshake - 2023 revision

Same as the log-transfer document, plus the *Auto Send* ("Online Senden") chapter.

| | |
|---|---|
| original file | `data protocol checksum_Log_2023.txt` |
| type | original protocol description (Schaller Messtechnik), unchanged text |

> Control characters in the original file are written here as `<SOH>` (0x01), `<STX>` (0x02), `<EOT>` (0x04), `<ENQ>` (0x05). Tabs are kept as real tab characters. Original encoding: Windows-1252, converted to UTF-8.

```text
Data protocol for humimeter.com-devices to recive data on PC (best viewed with tab-width 8)

&s<ENQ>SN: humimeter   1001	<SOH>additional Data	calibration	sensor	start	end	logs	moisture	temp
<SOH>1ABC2	S1	RP5	11.11.06	20:00:10	11.11.06	20:00:14	4logs	0.00%	 65.0°
&TD871&=<STX>time	logs	moisture	temp
<STX>	11.11.06  20:00:10	No.: 1	 0.0%	 65.0°C	
&TEF68&=<STX>	11.11.06  20:00:12	No.: 2	 0.0%	 65.0°C
&TF834&=<STX>	11.11.06  20:00:13	No.: 3	 0.0%	 65.0°C
&TF832&#<STX>	11.11.06  20:00:13	No.: 3	 0.0%	 65.0°C
&TF832&=<STX>	11.11.06  20:00:14	No.: 4	 0.0%	 65.0°C	
&TF830&=<SOH>additional Data	calibration	sensor	start	end	logs	moisture	temp	
<SOH>	S1	RP5	11.11.06	20:08:04	11.11.06	20:08:06	2logs	0.00%	 65.0°
&TDF83&=<STX>time	logs	moisture	temp	
<STX>	11.11.06  20:08:05	No.: 1	 0.0%	 65.0°C	
&TEF5C&=<STX>	11.11.06  20:08:06	No.: 2	 0.0%	 65.0°C	
&TF829&=<SOH>additional Data	calibration	sensor	start	end	logs	moisture	temp	
<SOH>ABD	S1	RP5	11.11.06	20:10:16	11.11.06	20:10:22	3logs	0.00%	 21.6°	
&TDECA&=<STX>time	logs	moisture	temp	
<STX>	11.11.06  20:10:16	No.: 1	 0.0%	 65.0°C	
&TEF61&=<STX>	11.11.06  20:10:20	No.: 2	 0.0%	  0.0°C	
&TF84F&=<STX>	11.11.06  20:10:22	No.: 3	 0.0%	  0.0°C
&TF84C&=


-------------------------------------------------------------------------------------------------------
Description


***Transmisstion starts for first log***
 
 [&s] [ENQ]SN:[SPACE]<Serialnumber>[TAB][SOH]<additional Data>[TAB]<calibration>[TAB]<sensor>[TAB]<start>[TAB]<end>[TAB]<logs>[TAB]<(average)moisture>[TAB]<(average)temp>[CR][LF]
[SOH]<User Text>[TAB]<S1>[TAB]<RP5>[TAB]<JJ.MM.DD>[TAB]<hh:mm:ss>[TAB]<JJ.MM.DD>[TAB]<hh:mm:ss>[TAB]<XLogs>[TAB]<(average Value) Name>[TAB]<(average Value)Temperatur>[TAB][CR][LF]
[&TCHKSM]*&=*[STX]<time>[TAB]<logs>[TAB]<moisture>[TAB]<temp>[TAB][CR][LF]
[STX][TAB]<JJ.MM.DD>[SPACE][SPACE]<hh:mm:ss>[TAB]<No.: X>[TAB]<Value>%[TAB]<Value>°C[TAB][CR][LF]
[&TCHKSM]*&=*[STX][TAB]<JJ.MM.DD>[SPACE][SPACE]<hh:mm:ss>[TAB]<No.: X>[TAB]<Value>%[TAB]<Value>°C[TAB][CR][LF]
[&TCHKSM]*&=*[STX][TAB]<JJ.MM.DD>[SPACE][SPACE]<hh:mm:ss>[TAB]<No.: X>[TAB]<Value>%[TAB]<Value>°C[TAB][CR][LF]

***Last line above is repeated for all records in this log, if more than 1 log is transmitted, the next log starts after the last record***
***This scheme (starting at [SOH]) is repeated until all logs are transmitted***

All special characters are marked in square brackets [].
Any non-special characters are transmitted as documented.

***Special characters***
Used sign	Name			Hexadecimal notation

[SPACE]		Space character		(0x20)
[TAB]		Tabulator character	(0x09)
[ENQ]		Enquiry         	(0x05)
[SOH]		Start of Heading	(0x01)
[CR]		Carriage Return		(0x0D)
[LF]		Line Feed		(0x0A)
[STX]		Start of Text		(0x02)


*** checksum confirmation ***
send within 6 seconds   &=  if CHKSM is OK, for repeat the line send  &# . after 6 seconds a <error> message will appear on the humimeter display.

*** checksum calculation ***
Important, If taken Logs by remote controll, ignore the [&L or &S]
Acummulate all signs an special charaters between two checksum (for the header start with the EOT) not including the confirmation (&=) or repeating (&#) command   XOR the sum with FFFF
For example Log No 2:
<STX>	11.11.06  20:00:12	No.: 2	 0.0%	 65.0°C
&TF834
(calculated in decimal)
sign	decimal
<2>	002
<9>	009
1	049
1	049
.	046
1	049
1	049
.	046
0	048
6	054
 	032
 	032
2	050
0	048
:	058
0	048
0	048
:	058
1	049
2	050
<9>	009
N	078
o	111
.	046
:	058
 	032
2	050
<9>	009
 	032
0	048
.	046
0	048
%	037
<9>	009
 	032
6	054
5	053
.	046
0	048
°	176
C	067
<9>	009
<\r>	013
<\n>	010
=============
Summe (Dec): 1995 = 0x07CB

07CB XOR FFFF = F834



***Values***
<Serialnumber>:		The serial number of the device, mostly preceded by "humimeter" and some spaces.
<Line1/2/3>:		Max. 16 characters (variable) entered in the humimeter-device. May also be empty.
<Sortname>:			Sort name of the recorded log, max. 16 characters.
<Sensorname>:		Name of the Sensor, 3 characters (fixed)
<Date>:				Date when the value was recorded in format	yy.mm.dd
<Time>:				Time when the value was recorded in format	hh:mm:ss
<Startdate>:		Date when the log was started in format		yy.mm.dd
<Enddate>:			Date when the last log was recorded in format	yy.mm.dd
<Starttime>:		Time when the log was started in format		hh:mm:ss
<Endtime>:			Time when the last log was recorded in format	hh:mm:ss
<Logcount>:			Number of total records in the current log
<CurrentRecNr>:		The number of the current record in the log
<Value>:			A fixed value (Temperature or Moisture), always followed by a unit, in format xx.x

The value transmitted in the first line of each log is the average moisture value of all records in the log.

The sequential arrangement of the values depents on the type of device, and it will be send with each log:
for example: additional Data	calibration		sensor		start                   end                 	logs 	moisture	temp
             1ABC2      		S1         		RP5			11.11.06	20:00:10	11.11.06	20:00:14	4logs	0.00%   	 65.0°

-------------------------------------------------------------------------------------------------------
Remote access   (if enablet in Software Version)

It is also possible to remotely control the humimeter device over the serial interface. This is accomplished by sending a "&"-character, followed by one of the following letters to the humimeter. The device will then perform the action listed next to the letter:

l	sent last manual log
L	sent last automatic log
s	send all manual logs
S	send all automatic logs
c	delete all logs
-------------------------------------------------------------------------------------------------------
Auto Send  (if enablet in Software Version)
If Auto Send is activatet every time a measurement Value is logged the device will send automatically the value to the active sci port (Bluetooth or USB)
 
&s<ENQ>SN: humimeter   1001	<SOH>additional Data	calibration	sensor	start	end	logs	moisture	temp
<SOH>1ABC2	S1	RP5	11.11.06	20:00:10	11.11.06	20:00:14	1logs	0.00%	 65.0°
&TD871&=<STX>time	logs	moisture	temp
<STX>	11.11.06  20:00:10	No.: 1	 0.0%	 65.0°C	
&TF84C&=

&s<ENQ>SN: humimeter   1001	<SOH>additional Data	calibration	sensor	start	end	logs	moisture	temp
<SOH>1ABC2	S1	RP5	11.11.06	20:00:10	11.11.06	20:00:14	2logs	0.00%	 65.0°
&TEF68&=<STX>	11.11.06  20:00:12	No.: 2	 0.0%	 65.0°C
&TF84C&=

&s<ENQ>SN: humimeter   1001	<SOH>additional Data	calibration	sensor	start	end	logs	moisture	temp
<SOH>1ABC2	S1	RP5	11.11.06	20:00:10	11.11.06	20:00:14	3logs	0.00%	 65.0°
&TF834&=<STX>	11.11.06  20:00:13	No.: 3	 0.0%	 65.0°C
&TF84C&=
-------------------------------------------------------------------------------------------------------

Remote Measurement  (if enablet in Software Version)

by sending a "m" the actually measurement on 

-------------------------------------------------------------------------------------------------------


(contact details removed)
Ing. Martin Doppler
```

---
[⬅ references](./README.md) · [CLI protocol](../CLI-Protocol.md)

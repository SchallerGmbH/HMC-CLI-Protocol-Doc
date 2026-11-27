# Legacy log transfer - firmware up to v1.7

Old format: starts with `<EOT>`, no checksum, no handshake. Keyboard remote `q w e r`. The `ø` in `øC` is the CP437 degree sign (0xF8).

| | |
|---|---|
| original file | `ALT_data protocol humimeter_bis_v17.txt` |
| type | original protocol description (Schaller Messtechnik), unchanged text |

> Control characters in the original file are written here as `<SOH>` (0x01), `<STX>` (0x02), `<EOT>` (0x04), `<ENQ>` (0x05). Tabs are kept as real tab characters. Original encoding: Windows-1252, converted to UTF-8.

```text
Data protocol for humimeter.com-devices to recive data on PC (best viewed with tab-width 8)

Example of sending all logs to a terminal application:

<EOT>SN: humimeter   0249 	<SOH> 	M 	 	 	relFeuchte % 	RH1 	09.06.24 	08:47:44 	4logs  65.1% 	09.06.24 	08:48:04
<STX> 	09.06.24  08:47:44 	No.: 1 	65.2%  25.5øC
<STX> 	09.06.24  08:47:51 	No.: 2 	65.5%  25.6øC
<STX> 	09.06.24  08:47:59 	No.: 3 	64.9%  25.5øC
<STX> 	09.06.24  08:48:04 	No.: 4 	64.9%  25.3øC
<SOH> 	A2 	 	 	relFeuchte % 	RH1 	09.06.24 	08:50:08 	2logs  63.1% 	09.06.24 	08:50:11
<STX> 	09.06.24  08:50:09 	No.: 1 	63.1%  26.2øC
<STX> 	09.06.24  08:50:11 	No.: 2 	63.1%  26.2øC

-------------------------------------------------------------------------------------------------------
Description

***Transmisstion starts for first log***
                 +
[EOT]SN:[SPACE]<Serialnumber>[SPACE][TAB][SOH][SPACE][TAB]<Line1>[SPACE][TAB]<Line2>[SPACE][TAB]<Line3>[SPACE][TAB]<Sortname>[SPACE][TAB]<Sensorname>[SPACE][TAB]<Startdate>[SPACE][TAB]<Starttime>[SPACE][TAB]<Logcount>logs[SPACE][SPACE]<Value>%[SPACE][TAB]<Enddate>[SPACE][TAB]<Endtime>[CR][LF]
[STX][SPACE][TAB]<Date>[SPACE][SPACE]<Time>[SPACE][TAB]No.:[SPACE]<CurrentRecNr>[SPACE][SPACE]<Value>%[SPACE][SPACE]<Value>øC[CR][LF]

***Last line above is repeated for all records in this log, if more than 1 log is transmitted, the next log starts after the last record***

[SOH][SPACE][TAB]<Line1>[SPACE][TAB]<Line2>[SPACE][TAB]<Line3>[SPACE][TAB]<Sortname>[SPACE][TAB]<Sensorname>[SPACE][TAB]<Startdate>[SPACE][TAB]<Starttime>[SPACE][TAB]<Logcount>logs[SPACE][SPACE]<Value>%[SPACE][TAB]<Enddate>[SPACE][TAB]<Endtime>[CR][LF]
[STX][SPACE][TAB]<Date>[SPACE][SPACE]<Time>[SPACE][TAB]No.:[SPACE]<CurrentRecNr>[SPACE][SPACE]<Value>%[SPACE][SPACE]<Value>øC[CR][LF]

***This scheme (starting at [SOH]) is repeated until all logs are transmitted***

All special characters are marked in square brackets [].
Any non-special characters are transmitted as documented.

***Special characters***
Used sign	Name			Hexadecimal notation

[SPACE]		Space character		(0x20)
[TAB]		Tabulator character	(0x09)
[EOT]		End of Transmission	(0x04)
[SOH]		Start of Heading	(0x01)
[CR]		Carriage Return		(0x0D)
[LF]		Line Feed		(0x0A)
[STX]		Start of Text		(0x02)


***Values***
<Serialnumber>:		The serial number of the device, mostly preceded by "humimeter" and some spaces.
<Line1/2/3>:		Max. 16 characters (variable) entered in the humimeter-device. May also be empty.
<Sortname>:		Sort name of the recorded log, max. 16 characters.
<Sensorname>:		Name of the Sensor, 3 characters (fixed)
<Date>:			Date when the value was recorded in format	yy.mm.dd
<Time>:			Time when the value was recorded in format	hh:mm:ss
<Startdate>:		Date when the log was started in format		yy.mm.dd
<Enddate>:		Date when the last log was recorded in format	yy.mm.dd
<Starttime>:		Time when the log was started in format		hh:mm:ss
<Endtime>:		Time when the last log was recorded in format	hh:mm:ss
<Logcount>:		Number of total records in the current log
<CurrentRecNr>:		The number of the current record in the log
<Value>:		A fixed value (Temperature or Moisture), always followed by a unit, in format xx.x

The value transmitted in the first line of each log is the average moisture value of all records in the log.

IMPORTANT!!
Sometimes some nonsense characters may be sent in front of the first Log. They are transmitted when the first line of the first log is empty.

-------------------------------------------------------------------------------------------------------
Remote access

It is also possible to remotely control the humimeter device over the serial interface. This is accomplished by sending a "&"-character, followed by one of the following letters to the humimeter. The device will then perform the action listed next to the letter:

l	sent last manual log
L	sent last automatic log
s	send all manual logs
S	send all automatic logs
c	delete all logs
m       download actual values from the device

Keyboard remote: (you cannot switch on the device by keyboard remote)
aktivate by "?"
use 
q : esc
w : ON/OFF
e : up
r : down

QWER : simulates a pressing of 3 seconds.

deaktivate by "?"

-------------------------------------------------------------------------------------------------------



(contact details removed)
Ing. Martin Doppler
```

---
[⬅ references](./README.md) · [CLI protocol](../CLI-Protocol.md)

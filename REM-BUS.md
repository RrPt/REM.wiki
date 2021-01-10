# REM-Bus
Der REM-Bus verbindet das Controller-Modul [[REM-C]] mit den einzelnen 
Messmodulen [[REM-M]]. Innerhalb des Messmodules verbindet der REM-Bus 
die Platinen [[REM-MH]] mit den Messplatinen [[REM-MM]]
## Pinbelegung
| PIN | Funktion | Beschreibung |
| -------- | -------- | ------ |
| 1 | GND | Digital Masse, geschaltet von [[REM-C]] |
| 2 | Vcc | 3.3V Versorgungsspannung |
| 3 | GND | Digital Masse, geschaltet von [[REM-C]] |
| 4 | Vcc | 3.3V Versorgungsspannung |
| 5 | SCL | I2C Bus Clock |
| 6 | SDA | I2C Bus Data |
| 7 | VP1 | Spannungsreferenz L1, galvanisch getrennt, 666.6:1 heruntergeteilt, d.h. 0.345V AC (0.488V Spitzenspannung) |
| 8 | VP2 | Spannungsreferenz L2, galvanisch getrennt, 666.6:1 heruntergeteilt, d.h. 0.345V AC (0.488V Spitzenspannung) |
| 9 | VP3 | Spannungsreferenz L3, galvanisch getrennt, 666.6:1 heruntergeteilt, d.h. 0.345V AC (0.488V Spitzenspannung) |
| 10 | GNDA | Analog Masse, Bezug für VP1..VP3 |

## Schaltplan
![REM-Bus-Schaltplan](pictures/REM-BUS-Plan.jpg)

## Kabellängen
| Kabel | Länge | Stecker |
| -------- | -------- | ------ |
| REMC-REMMH | 80mm |  |
| REMMH-REMMH | 24mm | gleichseitig |
| REMC-REMMM | 28mm | gegenseitig |
| Sensor-REMMM | beliebig | GND-Anschluss um 11mm kürzer |
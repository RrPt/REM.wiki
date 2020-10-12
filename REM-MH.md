# REM-MH
Die REM-MH Platine ist im REM-M Modul für die Verteilung des [[REM-Bus]]ses an die einzelnen [[REM-MM]] Platinen zuständig.

Der Bus wird über ein I2C Multiplexer IC jeweils genau an eine REM-MM Platine weitergeleitet.
Dabei wird die Adresse des Multiplexer-ICs mit Jumper J5 eingestellt  (0x70 bis 0x77).
Die beiden REM-M Module hängen dann an den Sub-Bussen 0 und 1.

Es darf im gesamten System immer nur ein REM-Subbus aktiv geschaltet sein!
Dies ist erforderlich, da die MessModule [[REM-MM]] eine feste, nicht einstellbare I2C Adresse haben.

## Adressierung
Die Adressierung des Messmuduls erfolgt über 2 Bytes, das erste liefert die Adresse des REM-M (über obigen Jumper J5 eingestellt)
Das 2. Byte enthält die nummer des I2C Subbusses  (hier nur 0 oder 1).
Die Module werden in der Software also z.B. über 0x7000  oder 0x7201  angesprochen

## Schaltplan
![REM-MH_Schaltplan](pictures/REM-MH-Schaltplan.jpg)

Die beiden oberen REM-Bis Connectoren J1 und J2 sind parallel geschaltet. Damit gibt es 2 Möglichkeiten die Module mit dem [[REM-C]] zu berbinden:
 * Seriell: [[REM-C]] wird über ein [[REM-BUS]]-Kabel mit dem ersten REM-M verbunden.
  Von diesem werden über den zweiten Stecker die weiteren Module seriell angeschlossen
 * Parallel: Vom [[REM-C]] geht ein langes [[REM-Bus]]-Kabel ab, auf welches für jedes [[REM-M]] Modul ein Stecker aufgecrimp ist.

### Stückliste

| Bezeichnung | Wert | Bauform | Datenblatt | Link |
| -------- | -------- | ------ |  ---- | --- |
|  C1, C7  |	10u   |	SMD:C_1206_3216Metric |	https://cdn-reichelt.de/documents/datenblatt/B300/KEM_C0XXX_X7R_DB-EN.pdf	 |	https://www.reichelt.de/vielschicht-kerko-10-f-16v-125-c-kem-x7r1206-10u-p207163.html |
|  C2, C8  |	220n  |	Capacitor_SMD:C_0603_1608Metric |	https://cdn-reichelt.de/documents/datenblatt/A900/RND_1398195_CAP_0603_X7R_ENG_TDS.pdf		 |		https://www.reichelt.de/smd-kerko-0603-220-nf-16-v-10-mlcc-rnd-150sh18b224-p225500.html	 |	
|  J1-J4   | Conn_02x05_Odd_Even |	PinHeader_2x05_P2.54mm_Vertical | https://cdn-reichelt.de/documents/datenblatt/C140/RND_205-00636_DB_EN.pdf | https://www.reichelt.de/rnd-stiftleiste-10-pol-rm-2-54-mm-rnd-205-00636-p208862.html |
|   J5	   | Conn_02x03_Odd_Even |	PinHeader_2x03_P2.54mm_Vertical	| https://cdn-reichelt.de/documents/datenblatt/C140/RND_205-00634_DB_EN.pdf		 |		https://www.reichelt.de/rnd-stiftleiste-6-pol-rm-2-54-mm-rnd-205-00634-p208860.html?&trstct=pol_0		 |	
|  R1-R20  |	10k	             | Resistor_SMD:R_0603_1608Metric	| https://cdn-reichelt.de/documents/datenblatt/B300/RND_SMD_0603_RESISTOR_2017.pdf		 |		https://www.reichelt.de/smd-widerstand-0603-10-kohm-100-mw-1-vis-crcw060310k-p238029.html		 |	
|    U1	   | TCA9548APWR  |	TSSOP-24_4.4x7.8mm_P0.65mm	| http://www.ti.com/lit/ds/symlink/tca9548a.pdf	https://www.digikey.de/product-detail/de/texas-instruments/TCA9548APWR/296-34905-1-ND/3615448	 |	

Die KiCad und Gerberdateien liegen im Projekt.

## Platine
![REM-MH_Board](pictures/REM-MH-Board.jpg)

Die Platine ist doppelseitig ausgeführt.

![REM-MH_Board_3d_1](pictures/REM-MH-Board_3d_1.jpg)  

![REM-MH_Board_3d_2](pictures/REM-MH-Board_3d_2.jpg)

### Bilder
Leere Platine vor der Bestückung:  
![REM-C_Bild1](pictures/REM-MH-leer-top.jpg)
![REM-C_Bild1](pictures/REM-MH-leer-bot.jpg)

Bestückte Platine:  
![REM-MH_Bild1](pictures/REM-MH-top.jpg)
![REM-MH_Bild1](pictures/REM-MH-bot.jpg)



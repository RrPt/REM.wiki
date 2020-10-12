# REM-MM
## Schaltplan
![REM-MM_Schaltplan](pictures/REM-MM-Schaltplan.jpg)

Die Stromwandler werden an J3 angeschlossen (links oben). Diese werden über Tifpassfilter an den ADE7816 weitergeleitert
(darunter)
Rechts oben der das IO-IC (MCP23008), darüber kann ein Reset des ADE7816 ausgelöst werden (Port7) sowie die LED angesteuert und der Taster abgefragt werden.
Die restlichen Anschlüsse sind für zukünftige Erweiterungen.

Die Spannungssignale werden über den [[REM-Bus]] von [[REM-C]] geliefert und kommen bei J1 an. Da der ADE7816 nur eine Phase messen kann, 
müssen die angeschlossenen Stromkreise alle auf der selben Phase liegen. Welche der 3 Phasen dies ist kann über den Jumper J2 eingestellt werden.


### Stückliste

| Bezeichnung | Wert | Bauform | Datenblatt | Link |
| -------- | -------- | ------ |  ---- | --- |
| C7                |  10u    |  SMD:C_1206_3216Metric  |  	https://cdn-reichelt.de/documents/datenblatt/B300/KEM_C0XXX_X7R_DB-EN.pdf			        |  	https://www.reichelt.de/vielschicht-kerko-10-f-16v-125-c-kem-x7r1206-10u-p207163.html?	    |
| C8, C9, C11, C17  |  	220n  |  SMD:C_0603_1608Metric  |  	https://cdn-reichelt.de/documents/datenblatt/A900/RND_1398195_CAP_0603_X7R_ENG_TDS.pdf	    |  	https://www.reichelt.de/smd-kerko-0603-220-nf-25-v-10-mlcc-rnd-1500603x224-p226196.html	    |
| C10, C12, C18     |  	4.7u  |  SMD:C_1206_3216Metric  |  	https://cdn-reichelt.de/documents/datenblatt/B300/RND_1206_ENG_TDS.pdf			            |  	https://www.reichelt.de/smd-kerko-1206-4-7-f-50-v-10-mlcc-rnd-1501206b475k-p254230.html	    |
| C1-C6, C13	    |  22n	  |  SMD:C_0603_1608Metric  |  	                                                                                            |   https://www.reichelt.de/smd-vielschicht-keramikkondensator-22n-10-x7r-g0603-22n-p31871.html |
| C14	            |  1u	  |  SMD:C_0603_1608Metric  |   https://cdn-reichelt.de/documents/datenblatt/A900/RND_1407500_CAP_0603_NP0_ENG_TDS.pdf	    |  	https://www.reichelt.de/smd-vielschichtkondensator-g0603-1-0-f-25v-x5r-g0603-1-0-25-p89722.html |
| C15, C16	        |  20p    |  SMD:C_0603_1608Metric  |  	https://cdn-reichelt.de/documents/datenblatt/B300/KEM_C0XXX_C0G_DB-EN.pdf			        |  	https://www.reichelt.de/vielschicht-kerko-20pf-50v-125-c-kem-c0g0603-20p-p206942.html	    |
| D1	            |  LED    |  	LED_D3.0mm          |                                                                                               |                                                                                               |
|     IC1	  |  ADE7816ACPZ  |  QFN50P600X600X80-41N	|  https://www.analog.com/media/en/technical-documentation/data-sheets/ADE7816.pdf                |	https://www.digikey.de/product-detail/de/analog-devices-inc/ADE7816ACPZ/ADE7816ACPZ-ND/3131705		        |
|     IC2	  |  MCP23008-xSO |  SOIC-18W_7.5x11.6mm_P1.27mm | http://ww1.microchip.com/downloads/en/DeviceDoc/MCP23008-MCP23S08-Data-Sheet-20001919F.pdf |	https://www.digikey.de/product-detail/de/microchip-technology/MCP23008T-E-SO/MCP23008T-E-SOCT-ND/5358243 |
|     J1	  |  Conn_02x05_Odd_Even  |  	PinHeader_2x05_P2.54mm_Vertical_mit_Stecker	| 	https://cdn-reichelt.de/documents/datenblatt/C140/DS_MPE_087.pdf  |	https://www.reichelt.de/stiftleisten-2-54-mm-2x05-gerade-mpe-087-2-010-p119895.html		 |
|     J2	  |  Conn_02x03_Odd_Even  |  	PinHeader_2x03_P2.54mm_Vertical		| https://cdn-reichelt.de/documents/datenblatt/C140/RND_205-00634_DB_EN.pdf	  |	https://www.reichelt.de/rnd-stiftleiste-6-pol-rm-2-54-mm-rnd-205-00634-p208860.html?&trstct=pol_0	 |
|     J3	  |  DG127A 5,08-6  |  	MKKDSN-1-5-6-5-08		| https://www.reichelt.de/index.html?ACTION=7&LA=3&OPEN=0&INDEX=0&FILENAME=C151%2FDG127A.pdf		  |	https://www.reichelt.de/leiterplattenklemme-6-polig-rm-5-08-mm-dg127a-5-08-6-p276159.html?		 |
| R1-R7, R10  |  	1k |  SMD:R_0603_1608Metric		| https://cdn-reichelt.de/documents/datenblatt/B300/RND_SMD_0603_RESISTOR_2017.pdf			 |	https://www.reichelt.de/smd-widerstand-0603-1-0-kohm-100-mw-1-rnd-0603-1-1-0k-p183054.html		 |
| R8	      |  4.7M  |  SMD:R_0603_1608Metric		| https://cdn-reichelt.de/documents/datenblatt/B300/RND_SMD_0603_RESISTOR_2017.pdf			 |	https://www.reichelt.de/smd-widerstand-0603-4-7-mohm-100-mw-1-rnd-0603-1-4-7m-p183143.html	 |
| R9	      |  10k   |  SMD:R_0603_1608Metric		| https://cdn-reichelt.de/documents/datenblatt/B300/RND_SMD_0603_RESISTOR_2017.pdf			 |	https://www.reichelt.de/smd-widerstand-0603-10-kohm-100-mw-1-vis-crcw060310k-p238029.html	 |
| R11-R16	  |  47  0.1%  |  SMD:R_0603_1608Metric		| https://cdn-reichelt.de/documents/datenblatt/B400/DS_PAN_SERIE_ERA.pdf			|	https://www.reichelt.de/smd-widerstand-0603-47-0-ohm-100-mw-0-1-spr-0603-47-0-p123052.html		 |
| SW1	  |  Micro-Button3	  |  Micro-Button3	  |                                                                              |                                                                                               |
| Y1	  |  16.384MHz  |  	Crystal:Crystal_SMD_2520-4Pin_2.5x2.0mm  |  	https://support.epson.biz/td/api/doc_check.php?dl=brief_FA-238&lang=en | https://www.digikey.de/product-detail/de/epson/FA-238A-16-3840MA50A-K3/114-FA-238A16-3840MA50A-K3TR-ND/13156156	|

Die KiCad und Gerberdateien liegen im Projekt.

## Platine
![REM-MM_Board](pictures/REM-MM-Board.jpg)  
Die Platine ist doppelseitig ausgeführt.

![REM-MM_Board_top](pictures/REM-MM-Board_top.jpg)  
Oberseite

![REM-MM_Board_bot](pictures/REM-MM-Board_bot.jpg)  
Unterseite

![REM-MM_Board_3d_1](pictures/REM-MM-Board_3d_1.jpg)  

![REM-MM_Board_3d_2](pictures/REM-MM-Board_3d_2.jpg)


### Bilder
Leere Platine vor der Bestückung:  
![REM-MM_Bild1](pictures/REM-MM-leer-top.jpg)
![REM-MM_Bild1](pictures/REM-MM-leer-bot.jpg)

Bestückte Platine:  
![REM-MM_Bild1](pictures/REM-MM-top.jpg)
![REM-MM_Bild1](pictures/REM-MM-bot.jpg)


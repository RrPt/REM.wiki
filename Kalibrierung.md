# Kalibrierung
## Prinzip
Die Kalibrierung beruht darauf, dass die Messwerte mit einer Referenzmessung verglichen wird.
Anschließend werden die Parameter (Offset und Gain) so angepasst, dass der Referenzwert möglichst genau erreicht wird.

Die Kalibrierung sollte in unten angegebener Reihenfolge durchgeführt werden, insbesondere muss die Stromkalibrierung am Anfang durchgeführt werden und die Phasenkalibrierung vor den Leistungskalibrierungen.

In meinen Beispielen wurde als Referenz ein Siemens Sentron PAC3200 verwendet.
Das verwendete Referenzgerät entscheidet über die Genauigkeit der Kalibrierung.

Vom Hersteller des ADE7816 wird das Kalibrierverfahren hier beschrieben:
https://www.analog.com/media/en/technical-documentation/application-notes/AN-1152.pdf

Die Kalibrierung des REM wird über seinen Webserver durchgeführt. Dazu muss seine IP bekannt sein, die normalerweise per DHCP vergeben wird.
In meinem Beispiel ist das 192.168.22.136

## Parameterspeicherung
Die Parameter zur Konfiguration sind an 4 verschiedenen Stellen gespeichert:
1. ADE7816-Register  
  diese sind flüchtig, d.h. die gespeicherten Werte sind nach einem Neustart verloren.
   Aus diesem Grund speichert der Controller die Parameter im RAM des ESP32 in der Klasse ADE7816ParaClass
2. ADE7816ParaClass  
   sobald die Werte hier geändert werden, werden alle Änderungen auch an die ADE7816 Register übertragen.
   Änderungen an den Werte erfolgen durch eine Kalibrierung oder werden beim Programmstart aus dem 
   SPIFF FIlesystem des ESP32 geladen.  
   Diese Werte liegen im RAM, d.h. sind flüchtig gespeichert und nach einem Neustart verloren.
   Deshalb werden Sie im SPIFFS gesichert.
3. SPIFF FIlesystem des ESP32  
   Hier sind die Parameter dauerhaft gespeichert, d.h. auch nach einem Neustart verfügbar.
   Die Parameter sind für jede [[REM-MM]] Platine in einem eigenen File im JSON-Format angelegt.
   Der Dateiname lautet REMMM<ADR>.json,  also z.B.  REMMM7201.json
   * Beim Programmstart werden die Daten automatisch vom SPIFFS in die ADE7816ParaClass übertragen.
   * wurden die Werte durch eine Kalibrierung in ADE7816ParaClass geändert, so müssen sie dauerhaft im SPIFF gespeichert werden, dies geschieht durch drücken des Buttons "All Para to Flash"
   * Die Parameter können aus dem SPIFFS gesichert werden, indem sie über den Browser über http://<ip>/Files ausgewählt und dann heruntergeladen werden.
     Oder direkt über http://<ip>/fs?fn=/<Filename>
   * Gesicherte Daten können von der Entwicklungsumgebung aus dem Verzeichnis DATA über den Befehl "Publish Server Data Files (spiffs)" ins SPIFFS geladen werden.
 4. DATA Verzeichnis der Entwicklungsumgebung  
    Dieses Verzeichnis dient der Sicherung der SPIFFS Dateien 

![Parameterspeicherung](pictures/Parameterspeicherung.jpg)


Todo

## Stromkalibrierung
Die Stromkalibrierung (Gain Calibration) ist immer erforderlich, da Sie die Abweichungen der einzelnen Kanäle untereinander ausgleicht.
Im REM Projekt wird diese Kalibrierung auch gleich verwendet um die Umrechnung in physikalische Einheiten vorzunehmen.

Sie wird unter http://\<IP>/KalibCurrent durchgeführt.  
![Kalib-Strom](pictures/Kalib-Strom.jpg)

In der Spalte "Modul" werden alle erkannten Module aufgelistet.   
Für jedes Modul werden in der Spalte Kanal die zugehörigen 6 Stromkanäle angezeigt.  
Für jeden Kanal werden in den folgenden Spalte die Werte angezeigt:
  * Gain:  der eingestellte Gain Wert
  * Offset: der eingestellte Offsetwert
  * Strom raw:  der Rohwert des gemessenen Stroms, dabei wurden schon Gain und Offset berücksichtigt
  * Strom [A]: Strom in Ampere

#### Ablauf der Kalibrierung:  
##### Gainkalibrierung:
1. Alle 6 Sensoren eines Moduls werden an den Referenzstromkreis angeschlossen.
1. An den Stromkreis wird eine konstante (ideal ohmsche) Last angeschlossen. Die Leistung ist im Idealfall im oberen Bereich.
    In meinem Fall ein Heizlüfter mit ca. 2200W Leistung.
1. Der Strom wird mit dem Referenzmessgerät gemessen,
    in meinem Fall 9.69 A
1. Dieser Wert wird in Feld 3 (Spalte Strom [A] oben) eingetragen und dann beim zu kalibrierenden Modul der Button "Kalib Gain" gedrückt 
1. Daraufhin wird für dieses Modul der Gainwert berechnet, der erforderlich ist um diesen Wert zu messen.
   Der errechnete Gain Wert wird in der Spalte Gain angezeigt.
   Innerhalb einiger Sekunden muss dann auch der richtige Wert in der Spalte "Strom [A]" angezeigt werden. 

##### Offsetkalibrierung:
1. Alle 6 Sensoren eines Moduls werden an den Referenzstromkreis angeschlossen.
1. An den Stromkreis wird keine Last angeschlossen, d.h. der Strom ist 0A.
1. Wenn in der Spalte "Strom raw" nun schon 0 steht, so kann die Kalibrierung nicht richtig funktionieren,
   dann muss der Offset manuell so gesetzt werden (z.B. auf 1000000), dass hier überall Werte ungleich 0 stehen.
   Siehe unten manuelle Offseteinstellung
1. Beim zu kalibrierenden Modul wird der Button "KalibOffset" gedrückt 
1. Daraufhin wird für dieses Modul der Offsetwert berechnet, der erforderlich ist um den Strom 0A zu messen.
   Der errechnete Offset Wert wird in der Spalte Offset angezeigt.
   Innerhalb einiger Sekunden muss dann auch der richtige Wert in der Spalte "Strom [A]" angezeigt werden. 
1. evtl. sind die letzten beiden Schritte zu wiederholen

##### Abspeichern:
Die berechneten Kalibrierparameter sind im RAM und im jeweiligen ADE7816 eingetragen, allerdings nicht dauerhaft gespeichert,
d.h. nach einem Neustart sind die Parameter zurückgesetzt. Um dies zu verhindern sollten die Werte durch drücken des Buttons
 "All Para to Flash" gesichert werden.  
Siehe Absatz Parameterspeicherung oben.

##### manuelle Gaineinstellung
In einigen Sonderfällen will man die Gain Werte manuell setzen.  
Dazu wird der gewünschte Wert in Feld 1 (Spalte Gain ganz oben) eingetragen und dann bei dem entsprechenden Modul der Button
"Set Gain" gedrückt. Alle 6 Gainwerte diese Modules werden dann gesetzt.

##### manuelle Offseteinstellung
In einigen Sonderfällen will man die Offset Werte manuell setzen.  
Dazu wird der gewünschte Wert in Feld 2 (Spalte Offset ganz oben) eingetragen und dann bei dem entsprechenden Modul der Button
"Set Offset" gedrückt. Alle 6 Offsetwerte diese Modules werden dann gesetzt.

## Spannungskalibrierung
Die Spannungskalibrierung ist immer erforderlich, da im REM Projekt diese Kalibrierung auch gleich verwendet um die Umrechnung in physikalische Einheiten vorzunehmen.

Sie wird unter http://\<IP>/KalibVoltage durchgeführt.  
![Kalib-Spannung](pictures/Kalib-Spannung.jpg)

In der Spalte "Modul" werden alle erkannten Module aufgelistet.   
Für jeden Kanal werden in den folgenden Spalte die Werte angezeigt:
  * Gain:  der eingestellte Gain Wert
  * Offset: der eingestellte Offsetwert
  * Spannung raw:  der Rohwert der gemessenen Spannung, dabei wurden schon Gain und Offset berücksichtigt
  * Spannung [V]: Spannung in Volt

#### Ablauf der Kalibrierung:  
##### Gainkalibrierung:
1. Die jeweilige Phase muss am [[REM-C]] Modul angeschlossen und am [[REM-MM]] Modul per Jumper ausgewählt sein
1. Die Spannung wird mit dem Referenzmessgerät gemessen,
    in meinem Fall 238 V
1. Dieser Wert wird in der Obersten Zeile in der Spalte Spannung [V] eingetragen und dann beim zu kalibrierenden Modul der Button "Kalib Gain" gedrückt 
1. Daraufhin wird für diese Modul der Gainwert berechnet, der erforderlich ist um diesen Wert zu messen.
   Der errechnete Gain Wert wird in der Spalte Gain angezeigt.
   Innerhalb einiger Sekunden muss dann auch der richtige Wert in der Spalte "Spannung [V]" angezeigt werden. 

##### Offsetkalibrierung:
1. Die Messpannung wird vom [[REM-C]] Modul getrennt oder der Jumper auf [[REM-MM]] entfernt.
1. Wenn in der Spalte "Spannung raw" nun schon 0 steht, so kann die Kalibrierung nicht richtig funktionieren,
   dann muss der Offset manuell so gesetzt werden (z.B. auf 1000000), dass hier überall Werte ungleich 0 stehen.
   Siehe unten manuelle Offseteinstellung
1. Beim zu kalibrierenden Modul wird der Button "KalibOffset" gedrückt 
1. Daraufhin wird für diese Modul der Offsetwert berechnet, der erforderlich ist um die Spannung 0V zu messen.
   Der errechnete Offset Wert wird in der Spalte Offset angezeigt.
   Innerhalb einiger Sekunden muss dann auch der richtige Wert in der Spalte "Spannung [V]" angezeigt werden. 
1. evtl. sind die letzten beiden Schritte zu wiederholen

##### Abspeichern:
Die berechneten Kalibrierparameter sind im RAM und im jeweiligen ADE7816 eingetragen, allerdings nicht dauerhaft gespeichert,
d.h. nach einem Neustart sind die Parameter zurückgesetzt. Um dies zu verhindern sollten die Werte durch drücken des Buttons
 "All Para to Flash" gesichert werden.  
Siehe Absatz Parameterspeicherung oben.


##### manuelle Gaineinstellung
In einigen Sonderfällen will man die Gain Werte manuell setzen.  
Dazu wird der gewünschte Wert in Zeile1 Spalte "Gain" eingetragen und dann bei dem entsprechenden Modul der Button
"Set Gain" gedrückt. Der Gainwert dieses Moduls wird dann gesetzt.

##### manuelle Offseteinstellung
In einigen Sonderfällen will man die Offset Werte manuell setzen.  
Dazu wird der gewünschte Wert in Zeile1 Spalte Offset eingetragen und dann bei dem entsprechenden Modul der Button
"Set Offset" gedrückt. Der Offsetwert dieses Moduls wird dann gesetzt.

## Phasenkalibrierung
Die Phasenkalibrierung ist erforderlich um Phasenverschiebungen durch die Spannungs- und Stromwandter zu korrigieren.
Diese liegen bei den verwendeten Komponenten bei ca. 1°. 
Der dadurch verursachte Fehler spielt nur bei der berechneten Blindleistung eine wesentliche Rolle.

Sie wird unter http://\<IP>/KalibPhase durchgeführt.  
![Kalib-Spannung](pictures/Kalib-Phase.jpg)

In der obersten Zeile befinden sich folgende Eingabefelder:
 * PCF_Coeff:  Hier kann direkt ein Wert für PCF_Coeff angegeben werden, welcher dann über den die Buttons "Set PCF_Coeff" direkt in die jeweiligen Mpdule geschrieben werden (immer für alle 6 Kanäle)
 * phi_Ist:  Hier kann der Istwert des Phasenwinkels angegeben werden. Auf diesem Wert basieren die Werte der letzten beiden Spalten.

Für jedes Modul und jeden Kanal werden folgende Daten angezeigt:
 * PCF_COEF:  der interne PCF_Coefizient. Das ist ein Parameter der die Phasenkorrektur zwischen Spannungs- und Stromsignal beeinflusst.
   Direkt unter dem Wert wird dieser in Grad umgerechent angezeigt 
 * Leistung [W]: Wirkleistung
 * Blindlestung [VA]: Blindleistung
 * Fehler [°]: Hier wird der Pasenfehler angezeigt.  
   Dabei wir die gemessene Phasenverschiebung (berechnet aus Wirkleistung und Blindleistung) mit der oben angegebenen Ist Phasenverschiebung (phi_Ist) verglichen.
   Dieser wert sollte 0 sein.
 * PCF neu: In dieser Spalte wird der Wert für PCF_Coeff angezeigt, der notwendig ist, damit die gemessene Phase gleich phi_Ist ist.
   Über den Button "Kalib Gain" kann der wert für alle Kanäle des jeweilgen Modules übernommen werden.

Anmerkung: Im einfachsten Fall wird diese Kalibrierung mit einer ohmschen Last durchgeführt, dann ist phi_Ist=0.
#### Ablauf der Kalibrierung:  
##### automatische Phasenkalibrierung
1. Alle 6 Sensoren eines Moduls werden an den Referenzstromkreis angeschlossen.
1. An den Stromkreis wird eine konstante Last angeschlossen, für die die Phasenverschiebung bekannt ist.
   Diese kann aich 0° sein, d.h. eine rein ohmsche Last. 
   In meinem Fall habe ich den bekannten Heizlüfter verwemdet. Dieser hat eine Phasenverschiebung von 0°.
1. Dieser Wert wird in der oversten Zeile bei Spalte "phi_Ist=" eingetragen.
   In der gleiche Spalte darunter werden die PCF_Coeff Wert berechnet, der erforderlich ist um die angegebene Phasenverschiebung zu messen. 
1. Beim zu kalibrierenden Modul der Button "Kalib Phase" drücken. 
1. Daraufhin werdeb für dieses Modul die berechntetn PCF_Coeff Werte übernommen. 
   Diese werden dann in der ersten Spalte PCF_Coef angezeigt.  
   Innerhalb einiger Sekunden muss dann auch die Phasenabweichung in der Spalte "Fehler" mit 0 angezeigt werden.
 
##### manuelle Phasenkalibrierung
##### Abspeichern:
Die berechneten Kalibrierparameter sind im RAM und im jeweiligen ADE7816 eingetragen, allerdings nicht dauerhaft gespeichert,
d.h. nach einem Neustart sind die Parameter zurückgesetzt. Um dies zu verhindern sollten die Werte durch drücken des Buttons
 "All Para to Flash" gesichert werden.  
Siehe Absatz Parameterspeicherung oben.


## Wirkleistungskalibrierung
Sie wird unter http://\<IP>/KalibPower durchgeführt.
![Kalib-Power](pictures/Kalib-Power.jpg)

In der Spalte "Modul" werden alle erkannten Module aufgelistet.   
Für jedes Modul werden in der Spalte Kanal die zugehörigen 6 Stromkanäle angezeigt.  
Für jeden Kanal werden in den folgenden Spalte die Werte angezeigt:
  * Gain:  der eingestellte Gain Wert
  * Offset: der eingestellte Offsetwert
  * Leistung raw:  der Rohwert der gemessenen Leistung, dabei wurden schon Gain und Offset berücksichtigt
  * Leistung [W]: Wirkleistung in Watt

#### Ablauf der Kalibrierung:  
##### Gainkalibrierung:
1. Alle 6 Sensoren eines Moduls werden an den Referenzstromkreis angeschlossen.
1. An den Stromkreis wird eine konstante (ideal ohmsche) Last anggeschlossen. Die Leistung ist im idealfall im oberen Bereich.
    In meinem Fall ein Heizlüfter mit ca. 2200W Leistung.
1. Die Leistung wird mit dem Referenzmessgerät gemessen,
    in meinem Fall 2140 W
1. Dieser Wert wird in der Zeile1 bei Spalte Leistung [W] eingetragen und dann beim zu kalibrierenden Modul der Button "Kalib Gain" gedrückt 
1. Daraufhin wird für diese Modul der Gainwert berechnet, der erforderlich ist um diesen Wert zu messen.
   Der errechnete Gain Wert wird in der Spalte Gain angezeigt.
   Innerhalb einiger Sekunden muss dann auch der richtige Wert in der Spalte "Leistung [W]" angezeigt werden. 

##### Offsetkalibrierung:
1. Alle 6 Sensoren eines Moduls werden an den Referenzstromkreis angeschlossen.
1. An den Stromkreis wird keine Last anggeschlossen, d.h. die Last ist 0W.
1. Wenn in der Spalte "Leistung raw" nun schon 0 steht, so ist keine Kalibrierung erforderlich.
   Das ist meistens der Fall.
1. Beim zu kalibrierenden Modul wird der Button "KalibOffset" gedrückt 
1. Daraufhin wird für diese Modul der Offsetwert berechnet, der erforderlich ist um die Leistung 0 W zu messen.
   Der errechnete Offset Wert wird in der Spalte Offset angezeigt.
   Innerhalb einiger Sekunden muss dann auch der richtige Wert in der Spalte "Leistung [W]" angezeigt werden. 

##### Abspeichern:
Die berechneten Kalibrierparameter sind im RAM und im jeweiligen ADE7816 eingetragen, allerdings nicht dauerhaft gespeichert,
d.h. nach einem Neustart sind die Parameter zurückgesetzt. Um dies zu verhindern sollten die Werte durch drücken des Buttons
 "All Para to Flash" gesichert werden.  
Siehe Absatz Parameterspeicherung oben.


##### manuelle Gaineinstellung
In einigen Sonderfällen will man die Gain Werte manuell setzen.  
Dazu wird der gewünschte Wert in Feld 1 (Spalte Gain ganz oben) eingetragen und dann bei dem entsprechenden Modul der Button
"Set Gain" gedrückt. Alle 6 Gainwerte diese Modules werden dann gesetzt.
Eine Erhöhung des Gainwertes um 1000000 vergrößert den Messwert um ca. 14%

##### manuelle Offseteinstellung
In einigen Sonderfällen will man die Offset Werte manuell setzen.  
Dazu wird der gewünschte Wert in Feld 2 (Spalte Offset ganz oben) eingetragen und dann bei dem entsprechenden Modul der Button
"Set Offset" gedrückt. Alle 6 Offsetwerte diese Modules werden dann gesetzt.

Ein Offsetwert von 10000 entspricht ca. 1.2 Watt


## Blindleistungskalibrierung
Sie wird unter http://\<IP>/KalibPowerReactive durchgeführt.
![Kalib-Power](pictures/Kalib-Blindleistung.jpg)

In der Spalte "Modul" werden alle erkannten Module aufgelistet.   
Für jedes Modul werden in der Spalte Kanal die zugehörigen 6 Stromkanäle angezeigt.  
Für jeden Kanal werden in den folgenden Spalte die Werte angezeigt:
  * Gain:  der eingestellte Gain Wert
  * Offset: der eingestellte Offsetwert
  * Blindleistung raw:  der Rohwert der gemessenen Blindleistung, dabei wurden schon Gain und Offset berücksichtigt
  * Blindleistung [W]: Blindleistung in Watt

#### Ablauf der Kalibrierung:  
##### Gainkalibrierung:
1. Alle 6 Sensoren eines Moduls werden an den Referenzstromkreis angeschlossen.
1. An den Stromkreis wird eine konstante induktive oder kapazitive Last angeschlossen, d.h. es muss eine Phasenverschiebung zwischen Strom und Spannung vorhanden sein. Die Leistung ist im idealfall im oberen Bereich.
3. Falls eine solche Last nicht verfügbar ist, kann auch mit einem Trick weiter verfahren werden:
   Der Jumper zur Auswahl der Phase wird bewusst auf eine andere Phase gesteckt. Damit kann man eine Phasenverschiebung von 60° mit einer ohmschen Last erreichen.
   In meinem Fall habe ich das mit dem bekannten Heizlüfter gemacht.
1. Die Blindleistung wird mit dem Referenzmessgerät gemessen (das natürlich genauso angeschlossen werden muss),
    in meinem Fall -985 W (diesmal nur auf Stufe 1)
1. Dieser Wert wird in der Zeile1 bei Spalte Leistung [W] eingetragen und dann beim zu kalibrierenden Modul der Button "Kalib Gain" gedrückt 
1. Daraufhin wird für diese Modul der Gainwert berechnet, der erforderlich ist um diesen Wert zu messen.
   Der errechnete Gain Wert wird in der Spalte Gain angezeigt.
   Innerhalb einiger Sekunden muss dann auch der richtige Wert in der Spalte "Blindleistung [W]" angezeigt werden. 

##### Offsetkalibrierung:
1. Alle 6 Sensoren eines Moduls werden an den Referenzstromkreis angeschlossen.
1. An den Stromkreis wird keine Last angeschlossen, d.h. die Last ist 0 W.
1. Wenn in der Spalte "Blindleistung raw" nun schon 0 steht, so ist keine Kalibrierung erforderlich.
   Das ist meistens der Fall.
1. Beim zu kalibrierenden Modul wird der Button "KalibOffset" gedrückt 
1. Daraufhin wird für diese Modul der Offsetwert berechnet, der erforderlich ist um die Leistung 0 W zu messen.
   Der errechnete Offset Wert wird in der Spalte Offset angezeigt.
   Innerhalb einiger Sekunden muss dann auch der richtige Wert in der Spalte "Blindleistung [W]" angezeigt werden. 

##### Abspeichern:
Die berechneten Kalibrierparameter sind im RAM und im jeweiligen ADE7816 eingetragen, allerdings nicht dauerhaft gespeichert,
d.h. nach einem Neustart sind die Parameter zurückgesetzt. Um dies zu verhindern sollten die Werte durch drücken des Buttons
 "All Para to Flash" gesichert werden.  
Siehe Absatz Parameterspeicherung oben.


##### manuelle Gaineinstellung
In einigen Sonderfällen will man die Gain Werte manuell setzen.  
Dazu wird der gewünschte Wert in Feld 1 (Spalte Gain ganz oben) eingetragen und dann bei dem entsprechenden Modul der Button
"Set Gain" gedrückt. Alle 6 Gainwerte diese Modules werden dann gesetzt.
Eine Erhöhung des Gainwertes um 1000000 vergrößert den Messwert um ca. 14%

##### manuelle Offseteinstellung
In einigen Sonderfällen will man die Offset Werte manuell setzen.  
Dazu wird der gewünschte Wert in Feld 2 (Spalte Offset ganz oben) eingetragen und dann bei dem entsprechenden Modul der Button
"Set Offset" gedrückt. Alle 6 Offsetwerte diese Modules werden dann gesetzt.

Ein Offsetwert von 10000 entspricht ca. 1.2 Watt

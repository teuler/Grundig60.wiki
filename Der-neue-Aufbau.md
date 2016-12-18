###Übersicht

Dieses Diagramm zeigt die wesentlichen Komponenten und Verbindungen:

![](https://github.com/teuler/Grundig60/blob/master/pictures/Schema.png)

###Hauptkomponenten

* *[DAB/DAB+ FM Digital Radio Development Board](http://www.monkeyboard.org/products/85-developmentboard/80-dab-fm-digital-radio-development-board)*  
Das Board enthält ein kombiniertes DAB/UKW-Radio (Keystone T1_L4A_8290C) und einen PIC Mikrokontroller (PIC18F14K50). Der Mikrokontroller enthält eine Firmware mit einem einfachen serielles Protokoll, dass es ermöglicht, das Radio als HID-Gerät von einem PC aus anzusprechen. Die Leute von Monkeyboard liefern dazu eine Windows-DLL und ein entsprechendes (Visual Basic) Programm zum Testen. Will man das Radio direkt von einem Arduino aus ansprechen, muss die Firmware auf dem PIC durch eine Version ersetzen, die sich nicht mehr in die serielle Kommunikation "einmischt" (siehe Anweisungen auf der Webseite von Monkeyboard). 

  Aus rechtlichen Gründen, bekommt man erst beim Nachweis des Kaufs eines DAB-Monkeyboards Informationen über die serielle API des Radios; damit ist es aber dann recht einfach, entsprechende Software für den Arduino zu schreiben. Leider ist es mir aus diesen rechtlichen Gründen auch nicht möglich, meine Arduino-Bibliothek hier zu teilen. Vielleicht wird diese aber in der Zukunft - nach Nachweis des Board-Kaufs - von Monkeyboard zur Verfügung gestellt.

* *[Seeeduino Mega](http://wiki.seeed.cc/Seeeduino_Mega/)*  
Hat mehr als eine serielle Schnittstelle in Hardware ausgeführt (eine wird für das Monkeyboard benötigt), mehr RAM und EEPROM als ein normaler Arduino, ist aber kompakter als der Arduino-Mega.

* *[WS2812 Breakout mit RGB LED](https://github.com/watterott/WS2812-Breakout)*  
Übernimmt die Beleuchtung der Senderanzeige des Radios und zeigt durch Farbwechsel verschiedene Zustände wie Sendersuche, Fehler etc. an. Diese RGB-LEDs lassen sich zu einer Kette verbinden, d.h. es können bei Bedarf mehr als eine LED verwendet werden, ohne den Aufbau groß zu modifizieren.

* *USB-Hub mit Netzteil* zur Stromversorgung  
Es werden nur 3 Anschlüsse benötigt, aber solche mit mehr USB-Anschlüssen haben i.d.R. den Vorteil, dass sie ein stärkeres Netzteil mitbringen (z.B. 3,5 A bei 7-fach).

###Optionale Komponten

* *[TFT-Display mit SPI-Anschluss](https://learn.adafruit.com/1-8-tft-display/overview)*  
Die Ansteuerung des Displays hat leider den DAB-Empfang gestört. Die Störungen traten nur auf, wenn der Bildschirminhalt geändert wurde, d.h. für seltene Statusmeldungen würde das wahrscheinlich akzeptabel sein. Allerdings war sowieso nicht klar, wo das angebracht werden sollte, ohne das Aussehen des Radios zu stark zu verändern. In der aktuellen Version wurde es daher weggelassen; das Shield enthält aber eine freie I2C-Schnittstelle, über die man an entsprechendes Display (z.B. ein [monochromes OLED-Display](https://www.adafruit.com/product/931)) anschließen könnte.

###Testaufbau

Hier ein Bild des ersten Testaufbaus:

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic009.jpg)

Oben links der Seeeduino Mega (rot), am linken Rand das TFT-Display, rechts daneben das Monkeyboard. An der Linken Bildseite sieht man auch die RGC-LED. An der rechten Bildseite ist das USB-Hub mit Netzteil zur Stromversorgung und ein Breadboard mit der [Audio-Verstärkerschaltung](https://github.com/NikolaiRadke/NOKO/wiki/4_3_Verst%C3%A4rker).

Testaufbau mit angeschlossenem Originallautsprecher:

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic008.jpg)

Weiter zu den [Bedienungselemente](https://github.com/teuler/Grundig60/wiki/Bedienungselemente)  

###Platine

Hier die Verschaltung in der Steckplatinen-Ansicht, mit Fritzing erstellt:

![](https://github.com/teuler/Grundig60/blob/master/pictures/DAB_Radio_v2_Steckplatine_small.jpg)  

Die Leiterplatine ist ein größeres "shield" für den Seeeduino Mega. Sie enhält im wesentlichen den Audio-Verstärker und eine Menge Anschlüsse:

![](https://github.com/teuler/Grundig60/blob/master/pictures/DAB_Radio_v2_Leiterplatte.png)  

####Folgende Anschlüsse werden in der aktuellen Version verwendet:

- **J1_DAB** - die serielle Verbindung zur DAB-Radio-Platine (*tx1*, *rx1*), dazu *shdn* (...) und *shnt* (...).
- **J2_LED** - Strom- und Datenleitung für die RGB-LED(s)
- **J3_power** - Spannungsversorgung des Audioverstärkers (mind. 5V, besser 6.5 V, siehe [hier](https://github.com/NikolaiRadke/NOKO/wiki/4_1_Stromversorgung))
- **J7** - Anschluss von zwei Potis für Lautstärke (*vol*) und Tonregler (*ton*); hier werden die ursprünglichen Regler angeschlossen.
- **J10** - Anschluß für den Senderregler.
- **J11** - Anschluß für die UKW-Taste.
- **J12** - Anschluß für die TA-, MW- und Sprache-Tasten.

####Folgende Jumper müssen gesetzt werden:

- **J4** - Jumper, legt den linken und rechten Kanal zusammen (mono) oder hält die Kanäle getrennt (stereo)
- **J9** - Jumper, hier kann kann man wählen, ob die Spannung, die zur Messung der Potis (*ton1*, *ton2*) angelegt wird, nur während der Messung anliegen soll (sie wird dann vom Pin *d7* geliefert), oder ob dauerhaft Spannung anliegen soll (*vcc*). Die Messung der Kapazität am Senderregler ist genauer und schwankt weniger, wenn keine Spannung an den anderen analog-in-Pins anliegt.

####Diese Anschlüsse sind optional für Erweiterungen vorhanden:

- **J6** - optionaler I2C-Anschluss mit 5V-Versorgungsspannung (*vcc*, *gnd*, *scl*, *sda*). Hier ließe sich beispielsweise ein entsprechendes Display anschließen (derzeit ungenutzt).
- **J8** - optionaler Anschluss für ein weiteres Poti (derzeit ungenutzt).


Hier die fast vollständig bestückte Platine. Bisher konnte noch kein Fehler festgestellt werden. Der Audio-Verstärker läuft schon mal. Um die richtigen Widerstände für den Lautstärkeregler ausprobieren (und ggf. ändern) zu können, wurden R5 bis R6 als Steckleisten ausgelegt. Links die beiden Audioeingänge (*radio*, *AUX*), rechts die Lautsprecheranschlüsse (als Klemmanschlüsse). 

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic038.jpg)

Lautstärkeregler und Originallautsprecher im Gehäuse sind angeschlossen und überraschenderweise funktioniert es ... Getestet wurde auch, ob der Seeeduino - welcher unter der weißen Platine sitzt - den Verstärker an- und ausschalten und den Audiokanal (*radio*, *AUX*) wechseln kann.

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic039.jpg)


Als nächstes wurde die Platine fertig bestückt und alles zusammen getestet. Und es lief! Zunächst war noch ein Grundrauschen zu hören, aber eine zusätzliche Leitung (das dunkelgrüne Kabel in der Mitte des Bildes unten) zwischen Audiobuchse-Erde am Verstärker und der Erde der DAB-Radioplatine löste das Problem zufriedenstellend. 

Ein Schwachpunkt ist immer noch der DAB-Empfang - man muss mit der Antenne und dem Kabel viel "suchen", bevor der Empfang richtig gut ist. Da ist vielleicht noch eine aktive Antenne notwendig.

Hier der vollständige Testaufbau. Links im Bild sieht man die RGB-LED, die zukünftig die Frontscheibe des Radios beleuchten soll und Statusinformationen über Emfang, Sendersuche etc. vermittelt. Falls die LED nicht hell genug sein sollte, kann eine zweite ge"daisy-chained" werden.

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic040.jpg)

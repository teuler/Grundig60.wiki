### Platine

Hier die Verschaltung in der Steckplatinen-Ansicht, mit Fritzing erstellt:

![](https://github.com/teuler/Grundig60/blob/master/pictures/DAB_Radio_v2_Steckplatine_small.jpg)  

Die Leiterplatine ist ein größeres "shield" für den Seeeduino Mega. Sie enhält im wesentlichen den Audio-Verstärker und eine Menge Anschlüsse:

![](https://github.com/teuler/Grundig60/blob/master/pictures/DAB_Radio_v2_Leiterplatte.png)  

### Anschlüsse

#### Folgende Anschlüsse werden in der aktuellen Version verwendet:

Anschluss | Bechreibung
--- | --- 
**J1_DAB** | die serielle Verbindung zur DAB-Radio-Platine (*tx1*, *rx1*), dazu *shdn* (...) und *shnt* (...). 
**J2_LED** | Strom- und Datenleitung für die RGB-LED(s) 
**J3_power** | Spannungsversorgung des Audioverstärkers (mind. 5V, besser 6.5 V, siehe [hier](https://github.com/NikolaiRadke/NOKO/wiki/4_1_Stromversorgung))
**J7** | Anschluss von zwei Potis für Lautstärke (*vol*) und Tonregler (*ton*); hier werden die ursprünglichen Regler angeschlossen.
**J10** | Anschluß für den Senderregler.
**J11** | Anschluß für die UKW-Taste.
**J12** | Anschluß für die TA-, MW- und Sprache-Tasten.

#### Folgende Jumper müssen gesetzt werden:

Anschluss | Bechreibung
--- | --- 
**J4** | Jumper, legt den linken und rechten Kanal zusammen (mono) oder hält die Kanäle getrennt (stereo)
**J9** | Jumper, hier kann kann man wählen, ob die Spannung, die zur Messung der Potis (*ton1*, *ton2*) angelegt wird, nur während der Messung anliegen soll (sie wird dann vom Pin *d7* geliefert), oder ob dauerhaft Spannung anliegen soll (*vcc*). Die Messung der Kapazität am Senderregler ist genauer und schwankt weniger, wenn keine Spannung an den anderen analog-in-Pins anliegt.

#### Diese Anschlüsse sind optional für Erweiterungen vorhanden:

Anschluss | Bechreibung
--- | --- 
**J6** | optionaler I2C-Anschluss mit 5V-Versorgungsspannung (*vcc*, *gnd*, *scl*, *sda*). Hier ließe sich beispielsweise ein entsprechendes Display anschließen (derzeit ungenutzt).
**J8** | optionaler Anschluss für ein weiteres Poti (derzeit ungenutzt).

### Testen der Platine

Hier die fast vollständig bestückte Platine. Bisher konnte noch kein Fehler festgestellt werden. Der Audio-Verstärker läuft schon mal. Um die richtigen Widerstände für den Lautstärkeregler ausprobieren (und ggf. ändern) zu können, wurden R5 bis R6 als Steckleisten ausgelegt. Links die beiden Audioeingänge (*radio*, *AUX*), rechts die Lautsprecheranschlüsse (als Klemmanschlüsse). 

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic038.jpg)

Lautstärkeregler und Originallautsprecher im Gehäuse sind angeschlossen und überraschenderweise funktioniert es ... Getestet wurde auch, ob der Seeeduino - welcher unter der weißen Platine sitzt - den Verstärker an- und ausschalten und den Audiokanal (*radio*, *AUX*) wechseln kann.

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic039.jpg)


Als nächstes wurde die Platine fertig bestückt und alles zusammen getestet. Und es lief! Zunächst war noch ein Grundrauschen zu hören, aber eine zusätzliche Leitung (das dunkelgrüne Kabel in der Mitte des Bildes unten) zwischen Audiobuchse-Erde am Verstärker und der Erde der DAB-Radioplatine löste das Problem zufriedenstellend. 

Ein Schwachpunkt ist immer noch der DAB-Empfang - man muss mit der Antenne und dem Kabel viel "suchen", bevor der Empfang richtig gut ist. Da ist vielleicht noch eine aktive Antenne notwendig.

Hier der vollständige Testaufbau. Links im Bild sieht man die RGB-LED, die zukünftig die Frontscheibe des Radios beleuchten soll und Statusinformationen über Emfang, Sendersuche etc. vermittelt. Falls die LED nicht hell genug sein sollte, kann eine zweite ge"daisy-chained" werden.

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic040.jpg)

Weiter zur [Montage](https://github.com/teuler/Grundig60/wiki/Montage) ...
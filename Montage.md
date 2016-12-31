###Montage der Platinen auf der alten Basis

Evolution der Platinenhalter aus dem 3D-Drucker:

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic042.jpg)

Diese Platinenhalter wurde auf die Basis geschraubt und wo passende Löcher im Metallchassis fehlten, mit Sekundenkleber befestigt. So ließ sich alles halbwegs übersichtlich anordnen und verkabeln: 

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic044.jpg)

Derzeit ist nur der eine Verstärkereingang belegt; hier ist der Audioausgang der DAB-Platine angeschlossen. ~~Der AUX-Eingang liegt noch brach - im Grunde fehlt hier nur ein Kabel, das zu einer Buchse in der Rückwand des Gehäuses führt (und die Software muss so angepasst werden, dass sie bei Drücken der TA-Taste den Verstärkereingang von Radio auf AUX wechselt.~~ 

EDIT: Inzwischen wurde ein Kabel vom AUX-Eingang zu einer Buchse für einen 3.5 mm Klinkenstecker in der Rückwand gelegt. Durch Drücken der TA-Taste schaltet ein Relais diesen Eingang auf den Audioverstärker. 

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic045.jpg)

Die Basis nochmal von oben:

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic046.jpg)

###Zusammenbau

Die Basis kann einfach in das Gehäuse geschoben werden; es wird mit vier Schrauben von unten befestigt und sitzt dann perfekt - sehr schön durchdacht von Grundig. 

Links im Bild sieht man den USB-Hub, der einfach zwischen Wand und Basis geklemmt wurde. Er versorgt den Seeeduino, das DAB-Board und den Audioverstärker jeweils über einen Anschluss. Oben in den USB-Hub sind ein USB-Kabel (zum Programmieren des Mikrokontrollers) und das Stromkabel eingesteckt; letzteres führt zu einer Buchse, die hinten aus der Rückwand ragt (siehe unten): 

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic053.jpg)

Hier ein Blick tiefer ins Radio. Fast soviele Drähte wie vorher ... Hinten am Lautsprecher sieht man die RGB-LED die "Senderanzeige" beleuchten.

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic050.jpg)

Dann nur noch die Rückwand eingesetzt. Folgende Kabel und Anschlüsse sind vorhanden:

* das Antennenkabel (rechts oben) - hier muss man vielleicht noch über eine aktive Antenne nachdenken. 
* das Kabel mit der Buchse für die Stromversorgung (Mitte links), hier passt der Stecker des USB-Hub-Netzteils
* ein USB-Kabel (ebenfalls Mitte links) für die Programmierung des Seeeduinos und um die Aktivität des Radios ggf. über ein serielles Termial zu beobachten oder steuern
* ein Kabel, das die I2C-Schnittstelle vom Radio-Shield plus 5V Stromversorgung und Reset-Leitung herausführt. Hier kann optional ein kleines [OLED-Display](https://learn.adafruit.com/monochrome-oled-breakouts/wiring-128x64-i2c-display) aufgesteckt werden (siehe [Verbesserungen und Erweiterungen](https://github.com/teuler/Grundig60/wiki/Verbesserungen-und-Erweiterungen)).
* eine Buchse für einen 3.5 mm Klinkenstecker, um ein externes Audiosignal auf den AUX-Eingang des Verstärkers zu geben (nicht sichtbar). 

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic052.jpg)

Weiter zum [fertigen Radio](https://github.com/teuler/Grundig60/wiki/Fertig) ...  
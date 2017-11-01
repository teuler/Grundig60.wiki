### "Werbungspause"

Lange Werbestrecken vor den Nachrichten nicht anzuhören zu wollen, aber das Radio rechtzeitig zu den Nachrichten wieder laut zu stellen, führte zu Diskussionen im Haushalt und in Folge zur Werbepausenfunktion. Die Idee, Werbung irgendwie zu erkennen (im DAB-Signal? Mittels intelligenter Algorithmen?), erschien viel zu aufwendig. 

Daher wurde eine simple Pausefunktion hinzugefügt, die, wenn aktiviert, das Radio bis zur nächsten halben oder vollen Stunde stumm schaltet, um rechtzeitig zu den Nachrichten die Lautstärke wieder hoch zu regeln. Damit muss man vor einer besonders langen Werbestrecke zwar noch einmal zum Radio gehen, um die Funktion zu aktivieren, verpasst aber dann keine Nachrichten mehr. 

Wie die Funktion aktiviert wird, ist unter [Endzustand](https://github.com/teuler/Grundig60/wiki/Endzustand) (bei **Tonregler**) beschrieben.

### Display

Über das Kabel, das die I2C-Schnittstelle vom Radio-Shield plus 5V Stromversorgung und Reset-Leitung herausführt (siehe auch [Montage](https://github.com/teuler/Grundig60/wiki/Montage)), wurde ein kleines, [monochromes OLED-Display](https://www.adafruit.com/product/938) mit 128x64 Pixeln angeschlossen. Wo das montiert wird, ist noch nicht entschieden - das Radio an sich sollte eigentlich nicht äußerlich verändert werden. 

Es zeigt den Funktionszustand des Radios an und führt durch die automatische Sendersuche und anschließende Kalibrierung des Senderwahl-Reglers. 

Hier die Anzeige im Radio-Betrieb:

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic054.jpg)

... und hier im AUX-Betrieb:

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic055.jpg)

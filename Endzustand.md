###Endzustand ...

Hier ist das (weitgehend) fertige Radio ...

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic047.jpg)

... mit stimmungsvoller Beleuchtung der Senderskala. Die Farbe muss man vielleicht noch anpassen.

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic048.jpg)

###Funktionen

* Die **AUS-Taste** bewirkt, dass alle gedrückten Tasten (bis auf die Sprache-Taste) hochspringen. Wenn weder UKW- TA- oder MW-Tast gedrückt sind, ist das Radio aus (stromlos).

* Die **MW-Taste** schaltet das Radio komplett an und das Relais, dass vor dem Audio-Verstärker sitzt, auf den Radio-Eingang. Das DAB-Radio wird aktiviert und der aktuell eingestellte Sender wird gespielt.

* Die **TA-Taste** schaltet das Radio komplett an und das Relais auf den AUX-Eingang.

* Der **Lautstärke-Regler** regelt die Lautstärke direkt am Audio-Verstärker (wird nicht vom Mikrokontroller abgefragt).

* Der **Senderwahl-Regler** stellt den DAB-Kanal/Sender ein. Die durch die automatische Sendersuche (noch nicht auf die Bedienelemente gelegt, siehe unten) gefundenen DAB-Sender werden auf den Bereich des Senderwahl-Reglers verteilt; die Software fragt die Position des Reglers ab (über die eingestellte Kapazität, siehe [Bedienelemente](https://github.com/teuler/Grundig60/wiki/Bedienungselemente)) und wechselt entsprechend den Sender.

  Da der Drehkondensator sehr empfindlich ist und z.B. selbst auf "Körpernähe" reagieren kann, muss man manchmal die Regler-Stellung etwas variieren, damit der Sender stabil ausgewählt wird. In sofern bekommt man unfreiwillig etwas vom alten Bedien"komfort" zurück.

* **UKW-** und **Sprache-Taste** sowie der **Ton-Regler** (der seitliche Knopf am Lautstärke-Regler) bewirken noch nichts; deren Zustände werden aber bereits intern von der Software abgefragt. 

* Die Farbe derSenderskalen-Beleuchtung (RGB-LEDs) zeigt den Betriebszustand an:
  - *weiss* - das Radio "bootet"
  - *rot* - ein Fehler ist aufgetreten, z.B. wenn der Empfang so schlecht ist, dass kein Sender eingestellt 
    werden kann.
  - *orange pulsierend* - der Sender wird gewechselt; das kann je nach Empfang ein paar Sekunden dauern
  - *gelb* - DAB-Radio wird gespielt; die Helligkeit variert mit der Empfangsstärke, je heller, desto besser.
  - *grün* - der AUX-Eingang des Audio-Verstärkers ist aktiviert
  - *blau* - die automatische Sendersuche läuft
  
* Bis auf die AUS-Taste und den Lautstärke-Regler wirken alle Bedienelemente "indirekt", d.h. die werden von der Software abgefragt. D.h. durch Umschreiben der software man kann die Funktionen fast beliebig ändern.

###Was weiter zu tun ist ...

Ein paar Dinge, die noch getan werden müssen:

* Empfang mit aktiver Antenne verbessern?
* Das Programm verbessern - derzeit ist es noch sehr rudimentär und erlaubt gerade mal den Sender zu wechseln und zwischen dem Radio (MW-Taste) und dem AUX-Eingang (TA-Taste) hin- und herzuschalten (siehe oben). Zum Beispiel braucht es:
  * eine Tastenkombination (z.B. bei laufendem Radio Sprache-Taste drücken) um den automatischen Sendersuchlauf zu starten und anschließend den Senderwahl-Regler zu kalibieren. 
  * eine sinnvolle Verwendung für den bislang unbenutzen Ton-Regler; hier könnte man die Equalizer-Einstellungen des DAB-Boards oder die Farbe der RGB-LEB-Beleuchtung auswählen lassen.
  * das DAB-Modul enthält auch einen konventionellen UKW-Empfänger; den könnte man auch ansteuern und auf die bisher unbenutzte UKW-Taste legen.

Weiter zu [Verbesserungen und Erweiterungen](https://github.com/teuler/Grundig60/wiki/Verbesserungen-und-Erweiterungen) ... 
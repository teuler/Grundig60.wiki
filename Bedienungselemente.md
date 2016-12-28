Ziel war es, möglichst alle bisherigen Bedienelemente zu verwenden, d.h. zum Beispiel, die TA-Taste führt dazu, dass der Verstärker mit dem AUX-Audioeingang verbunden wird, die MW-Taste verbindet das DAB-Radio mit dem Verstärker, etc. Daher galt es zunächst, alle Tasten und Drehregler abzugreifen

Bei den Tasten (Mitte des Bildes) und den Potis - der Lautstärke- und der Tonregler (links im Bild) - war das vergleichsweise einfach. Hier der Blick von unten:

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic024.jpg)

Eine Herausforderung (für mich) war den Senderwahl-Regler abzugreifen. Der Regler verstellt einen Drehkondensator mit einem recht kleinen Kapazitätsbereich (einige pF bis einige Hundert pF). Im Internet findet man eine Reihe von Lösungen, wie man mit einem Arduino Kapazität misst. Die interessanteste (u.a. weil ohne externe Komponenten auskommend) und genauste findet man jedoch bei [Jonathan Nethercott](http://wordpress.codewrite.co.uk/pic/2014/01/21/cap-meter-with-arduino-uno/) und diese funktioniert bei dem im Radio verbauten Drehkondensator ausreichend genau. 
Hier der Drehkondensator mit angelöteten Kabeln (oben wird nur eine Position verwendet):

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic023.jpg)

Hier die Basis des Radios mit allen Kabeln zu den Bedienelementen (ein paar Kabel sind "Ersatz", daher scheinen es so viele zu sein ...):

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic022.jpg)

Anschließend wurden die Bedienelemente mit dem [Aufbau](https://github.com/teuler/Grundig60/wiki/Der-neue-Aufbau) getestet:

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic021.jpg)

Nach etwas Suchen fanden sich eine Kontaktkombination, die immer geschlossen ist, wenn entweder die TA-, die UKW- oder die MW-Taste gedrückt ist, und die unterbrochen wird, wenn die Aus-Taste betätigt wird. Diese Kontakte wurden verwendet, um die Stromzufuhr zum USB-Hub zu kontrollieren. Ein neuer Hohlstecker, der in die Rückwand eingebaut wird, nimmt den Stecker des Netzteils auf. Hier die "elegante" Lösung:

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic034.jpg)

Weiter zu [Platine und Anschlüsse](https://github.com/teuler/Grundig60/wiki/Platine-und-Anschl%C3%BCsse) ...
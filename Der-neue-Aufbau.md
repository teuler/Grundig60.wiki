###Hauptkomponenten

* *[DAB/DAB+ FM Digital Radio Development Board](http://www.monkeyboard.org/products/85-developmentboard/80-dab-fm-digital-radio-development-board)*  
Das Board enthält ein kombinierter DAB/UKW-Radio (Keystone T1_L4A_8290C)

Designed in Australia, the DAB+ FM Digital Radio Development Board provides a platform for developing and evaluating DAB+ and FM receiver.  The board contains a Keystone T1_L4A_8290C DAB/FM module and a Microchip PIC18F14K50 microcontroller.  The T1_L4A_8290C module is an ultra low power DAB/FM receiver module with the following features:

    ETSI EN 300 401 compliant receiver
    DAB/DAB+ sensitivity to -99dBm (typical)  
    Decodes multiple audio services up to 256kbps without external RAM  
    FM with RDS (*** RDS reception only available for station name, station text and genre and is subjected to certain condition of power level and frequency deviation)
    Combined antenna input for FM / Band3
    Support DAB L-Band reception (*** Although the Keystone module supports L-Band, the SMA connector has no connection to the L-Band pin, customer will need to solder a separate antenna and other passive components to make it work.)
    Serial control interface  
    RoHS compliant

The Microchip PIC18F14K50 provides a USB to Serial interface for the T1_L4A_8290C module to communicate with the host PC.  Despite the sample code provided in this Development Board for communicating with the board is based on serial communication, user can analyse the serial communication and implements a driverless HID protocol by rewriting the firmware on the PIC18F14K50. 
***

* *[Seeeduino Mega](http://wiki.seeed.cc/Seeeduino_Mega/)*  
Hat mehr als eine serielle Schnittstelle in Hardware ausgeführt (eine wird für das Monkeyboard benötigt), mehr RAM und EEPROM als ein normaler Arduino, ist aber kompakter als der Arduino-Mega.

* *[WS2812 Breakout mit RGB LED](https://github.com/watterott/WS2812-Breakout)*  
Übernimmt die Beleuchtung der Senderanzeige des Radios und zeigt durch Farbwechsel verschiedene Zustände wie Sendersuche, Fehler etc. an. Diese RGB-LEDs lassen sich zu einer Kette verbinden, d.h. es können bei Bedarf mehr als eine LED verwendet werden, ohne den Aufbau groß zu modifizieren.

* *USB-Hub mit Netzteil* zur Stromversorgung  
Es werden nur 3 Anschlüsse benötigt, aber solche mit mehr USB-Anschlüssen haben i.d.R. den Vorteil, dass sie ein stärkeres Netzteil mitbringen (z.B. 3,5 A bei 7-fach).

###Optionale Komponten

* *[TFT-Display mit SPI-Anschluss](https://learn.adafruit.com/1-8-tft-display/overview)*  
Die Ansteuerung des Displays hat leider den DAB-Empfang gestört. Die Störungen traten nur auf, wenn der Bildschirminhalt geändert wurde, d.h. für seltene Statusmeldungen würde das wahrscheinlich akzeptabel sein. Allerdings war sowieso nicht klar, wo das angebracht werden sollte, ohne das Aussehen des Radios zu stark zu verändern. In der aktuellen Version wurde es daher weggelassen; das Shield enthält aber eine freie I2C-Schnittstelle, über die man an entsprechendes Display (z.B. ein [monochromes OLED-Display](https://www.adafruit.com/product/931)) anschließen könnte.

###Übersicht

Dieses Diagramm zeigt die wesentlichen Komponenten und Verbindungen:

![](https://github.com/teuler/Grundig60/blob/master/pictures/Schema.png)

###Testaufbau

Hier ein Bild des ersten Testaufbaus:

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic009.jpg)

Oben links der Seeeduino Mega (rot), am linken Rand das TFT-Display, rechts daneben das Monkeyboard. An der Linken Bildseite sieht man auch die RGC-LED. An der rechten Bildseite ist das USB-Hub mit Netzteil zur Stromversorgung und ein Breadboard mit der [Audio-Verstärkerschaltung](https://github.com/NikolaiRadke/NOKO/wiki/4_3_Verst%C3%A4rker).

Testaufbau mit angeschlossenem Originallautsprecher:

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic008.jpg)

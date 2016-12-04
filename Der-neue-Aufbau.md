### Komponenten

* Seeeduino Mega

* *OLED-Display mit SPI-Anschluss*  
Die Ansteuerung des SPI-Displays hat leider den DAB-Empfang gestört. Die Störungen traten nur auf, wenn der Bildschirminhalt geändert wurde, d.h. für seltene Statusmeldungen würde das wahrscheinlich akzeptabel sein. Allerdings war sowieso nicht klar, wo das angebracht werden sollte, ohne das Aussehen des Radios zu stark zu verändern. In der aktuellen Version wurde es daher weggelassen; das Shield enthält aber eine freie I2C-Schnittstelle, über die man an entsprechendes Display anschließen könnte.


### Testaufbau

Hier ein Bild des ersten Testaufbaus:

![](https://github.com/teuler/Grundig60/blob/master/pictures/pic009.jpg)

Oben links der Seeeduino Mega (rot), am linken Rand das SPI-OLED-Display

Die Ansteuerung des SPI-Displays hat leider den DAB-Empfang gestört. Die Störungen traten nur auf, wenn der Bildschirminhalt geändert wurde, d.h. für seltene Statusmeldungen würde das wahrscheinlich akzeptabel sein. Allerdings war sowieso nicht klar, wo das angebracht werden sollte, ohne das Aussehen des Radios zu stark zu verändern. In der aktuellen Version wurde es daher weggelassen; das Shield enthält aber eine freie I2C-Schnittstelle, über die man an entsprechendes Display anschließen könnte.

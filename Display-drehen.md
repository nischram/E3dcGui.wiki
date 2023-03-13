Um das Display auf dem Kopf einzubauen, muss die Einstellung für die Anzeige und den Touch gedreht.

Beide Einstellungen werden nicht in meiner Software vorgenommen, sondern im Raspberry.
Bearbeitung wird in der /boot/config.txt vorgenommen.
Hierfür die Datei mit diesem Befehl öffnen:   
`sudo nano /boot/config.txt`

**Anzeige drehen**:  
Irgendwo z.B. am Ende der Datei folgende Zeile einfügen:  
`lcd_rotate=2`

**Touch drehen**:  
folgende Zeile einfügen:  
`dtoverlay=rpi-ft5406,touchscreen-inverted-x=1,touchscreen-inverted-y=1`

Die Datei nach der Bearbeitung mit "STRG" + "o" speichern und mit "STRG" + "x" schließen.

Die Information habe ich aus folgenden Link bezogen:
[https://forums.raspberrypi.com/viewtopic.php?t=120785](https://forums.raspberrypi.com/viewtopic.php?t=120785)

**Information**:  
Ich habe bei mir festgestellt das die Zeile `lcd_rotate=2` vorhanden ist. Die Zeile für den Touch ist nicht eingefügt. Somit muss ich um das Display um 180° zu drehen die Zeile für die Anzeige mit einer "#" deaktivieren und die Zeile für den Touch einfügen. 
# WiringPI einrichten

Für diverse Anwendungen der GPIO des Raspberry Pi muss die Software WiringPi installiert werden.
Es ist folgendes einzugeben.  
Zum home Verzeichnis wechslen:  
```
pi@raspberrypi ~/E3dcGui $ cd
```   
Nun brauchen wir git:   
```
pi@raspberry:~$ sudo apt-get install git git-core
```   
Jetzt kann WiringPi heruntergeladen   
```
pi@raspberry:~$ git clone https://github.com/wiringpi/wiringpi
pi@raspberry:~$ cd wiringpi
```
und installiert werden:   
```
pi@raspberrypi ~/wiringPi $ ./build
```
Information: In der letzten Zeit gab es Probleme mit den Servern, sollten die Server nicht erreichbar sein, musst du ggf. Google befragen und einen anderen Weg suchen.  
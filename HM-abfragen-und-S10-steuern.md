_Diese Funktion steht ab der Version V2.04 zur Verfügung!_

Folgende Parameter können an Homematic abgefragt werden und damit das S10 gesteuert werden:
* Notstrom-Reserve  
* Batterie-Limits

## Parameter von der Homematic abfragen und an das S10 senden
Mit dieser Funktion kannst du über die Homematic dein S10 steuern oder einstellen. Die Funktion steht auch für die Wallbox zur Verfügung,  
siehe hier: [Wallbox in die Homematic einbinden](https://github.com/nischram/E3dcGui/wiki/Wallbox-in-die-Homematic-einbinden)  
Die gesamte Funktion muss in der _parameter.h_ aktiviert werden. Die Definition muss, wie hier gezeigt auf 1 gesetzt werden:  
`#define EP_RESERVE_ACTION   1`  
oder  
`#define BATTERYLIMIT_ACTION   1` 
 
Es wird eine Variable als Trigger in einem bestimmten Intervall abgefragt. Wenn die Variable in der HM auf "true" steht, werden die Parameter aus weiteren Variablen abgefragt und mit einer zusätzlichen RSCP-Applikation an das S10 gesendet. Diese Applikation nutze ich auch um beim antippen der Button den Menüs, die Parameter zu setzen.  
Folgende Variablen werden für diese Funktion benötigt:
|Systemvariable|Variablentyp|Werte|
| --- | --- | --- |
|S10_Notstromreserve_Send_Now|Logikwert|true/false|
|S10_Notstromreserve_Send_Reserve|Zahl|Power in kW|
| - | - | - |
|S10_Batterielimits_Send_Now|Logikwert|true/false|
|S10_Batterielimits_Send_Used|Logikwert|true/false|
|S10_Batterielimits_Send_Charge_Power| Zahl |Power in kW|
|S10_Batterielimits_Send_Discharge_Power| Zahl |Power in kW|

zum Beispiel die Variable "S10_Batterielimits_Send_Now" ist bei mir die Trigger-Variable. Der Abfrageintervall wird in der _parameter.h_ hier eingetragen:
`#define HM_Intervall                15`   
Sobald die Funktion die Parameter zum S10 gesendet hat, wird die "Trigger-Variable" wieder auf "false" (oder "falsch") gesetzt.  

## Funktion Senden der Parameter ohne Display verwenden
Wenn die Funktion **ohne Display** verwendet wird, muss ein zusätzliches Programm kompiliert werden. Da ohne Display das Programm _GuiMain_ nicht läuft, habe ich Teile aus der GuiMain zusätzlich in ein Programm gebracht **_Rscp/actionCheckHM.c_**. Das Kompilieren habe ich nicht automatisch in der Makefile eingebaut, es muss von Hand mit folgendem Befehl ausgeführt werden:  
```
make Rscp/actionCheckHM
```
Wenn die Applikation gestartet ist (über crontab etc.) kann ggf. mit `pstree`überprüft werden ob der Programmteil **_actionCheckHM_** läuft.  
**Information:** Diesen Programmteil überwache ich nicht mit dem **_watchdog_**

## In Planung sind noch folgende Funktionen:
* Powersave
* Wetterprognose

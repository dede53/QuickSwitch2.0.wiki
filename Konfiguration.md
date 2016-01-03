Der Zugang zu der Konfigutarion wird nur angezeigt wenn als aktueller Benutzer "Admin" ausgewählt ist! Für alle anderen Benutzer wird der Zugang ausgeblendet um Platz auf der Oberfläche zu sparen.

### Räume anlegen
Wechseln sie in die Einstellungen und dann zu den Räumen.
Hier können sie nach einem Klick auf "Neuen Raum anlegen" den Namen für den Raum festlegen. Anschließend speichern und für jeden Raum wiederholen.

### Geräte anlegen
Wechseln sie in die Einstellungen und dann zu den Geräten.
Ganz am Ende der Liste befindet sich eine Schaltfläche "Neues Gerät hinzufügen".
Nach dem sie darauf geklickt haben sehen sie den Dialog zum erstellen eines Gerätes.
* **Name:** Name des Gerätes
* **Buttontitel an:** Text der im Einschaltbutton später zu lesen ist
* **Buttontitel aus:** Text der im Ausschaltbutton später zu lesen ist
* **Einschaltcode:** Bei Funksteckdosen kommt hier der Masterdip (der Gruppencode) hin, bei Geräten des Types "URL", "EXEC" oder "RAW" kommt hier der Code zum Einschalten hin. Bsp: Masterdip: http://ip/switch.php?status=an
* **Ausschaltcode:** Bei Funksteckdosen kommt hier der Slavedip (der Gerätecode) hin, bei Geräten des Types "URL", "EXEC" oder "RAW" kommt hier der Code zum Ausschalten hin. Bsp: Masterdip: http://ip/switch.php?status=aus
* **Raum:** Raum des Gerätes
* **Protocol:** Das Protokol des Gerätes
* **Switchserver:** Immer "0" (NULL ohne Anführungszeichen), außer man nutzt mehrere SwitchServer.
Im Anschluss speichern und sie können das nächste Gerät hinzufügen

### Gruppen anlegen
Wechseln sie in die Einstellungen und dann zu den Gruppen.
Hier finden sie ein Auflistung aller vorhandenen Gruppen. Neue legen sie an indem sie im Dialog erst den Namen eingeben und dann an jedes Gerät welches zu der Gruppe gehören soll einen Häkchen geben.
Speichern und weiter gehts mit dem

### Temperaturen anlegen
Wechseln sie in die Einstellungen und dann zu den Temperaturen.
Einen neuen Sensor fügen sie mit dem Link unten hinzu.
* **Name:** Name des Sonsors
* **Sensorid:** ID des Sensors. Hier bei verwendung von DS1820 oder vergleichbaren die ID des Sonsors eingeben.
* **Type:** Darstellungstype im Diagram: Linie, gerundete Linie, Balken, ...
* **Farbe:** Farbe des Sonsors im Diagram
* **Linie:** Art der Linie im Diagram: durchgezogen, gepunktet, gestrichelt, Strich-Punkt, ...
Für jeden Sensor eine Linie im Diagram hinzufügen und dann speichern. **Jeder Sensor muss einzeln gespeichert werden!**

### Benutzer anlegen
**Diesen Schritt sollten sie erst machen wenn sie alle Geräte und Gruppen angelegt haben!**
Wechseln sie in die Einstellungen und dann zu den Benutzern.
Gehen sie auf "Neuen Benutzer anlegen" und geben Sie den Namen des Benutzers ein.
Anschließend bekommen wieder alle Geräte die als Favoriten markiert werden sollen wie bei den Gruppen einen Haken.

### Fertig

Nun können sie über die Schaltfläche oben Links wieder die Einstellungen verlassen und ihren Benutzer rechts im Dropdownmenu auswählen. Sie haben nun Ihre Favoriten in der Liste (PC: Links, Mobil: rechts)

Wenn sie erneut die Einstellungen aufrufen wollen müssen sie zuerst zu dem Benutzer "Admin" wechseln.
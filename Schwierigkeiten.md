### Vokabellisten
Ein Problem das sich bei den Vokabellisten stellte war dass Jython nur schwierig mit Datenbanken zu verbinden ist. <br>
Weiterhin war es schwierig, das Wörterbuch mit dem Erstellen der Lektionen zu verbinden. <br>
Auch das Leeren der Tabelle ohne dabei die geladene Lektion zu löschen hat einige Schwierigkeiten bereitet.<br>
Außerdem muss der User im letzten Feld der Tabelle die Enter-Taste drücken, was bei bisherigen Tests regelmäßig vergessen wurde. Dadurch wird die Zeile in der Datenbank mit dem Wert `None` gespeichert, der von DialogOS nicht gelesen werden kann. Hierfür haben wir leider noch keine Lösung gefunden.

### Abfrage
Bei der Abfrage war es problematisch, dass das Aussprachewörterbuch bei jedem Aufruf die Anzahl der Einträge verdoppelt hat, was eine sehr hohe Ladezeit in den Spracherkennerknoten verursacht hat. <br>
Des Weiteren war es 

### Wörterbuch




Autor: Marc Altmeyer 
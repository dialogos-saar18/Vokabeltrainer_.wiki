Bevor Sie den Dialog starten können, müssen Sie erst den Client starten.
Davor müssen Sie zuerst in der Python-Datei "client_ak.py", die Sie zusammen mit dem  den Wert der Variable
"url" zu "jdbc:sqlite:" gefolgt von dem Pfad auf dem die Datei "Lektionen.db" auf
Ihrem PC liegt (z.B. "jdbc:sqlite:C:/Users/marc_/Desktop/Dialogsysteme/Vokabeltrainer/VokTrainer2/Vokabeltrainer2/jython-demo-client-master/Lektionen.db" und den Wert der Variable "pfad" zum Pfad zur Datei "alleLektionen" gefolgt von ihrem Dateinamen ("C:/Users/marc_/Desktop/Dialogsysteme/Vokabeltrainer/VokTrainer2/Vokabeltraine
r2/jython-demo-client-master/jython-demo-clientmaster_neueLektion/Lektionen/alleLektionen") ändern. Dabei ist zu beachten, dass alle Backslashes in den Pfaden durch normale Slashes zu ersetzen sind.
Das sieht dann in etwa so aus:
![](https://i.ibb.co/H2BjCdL/pfade.png)

Das starten des Clients funktioniert über die Kommandozeile. Zuerst bewegst du dich
in das Verzeichnis, in dem sich der Client befindet, also
„C:\Users\marc_\Desktop\Dialogsysteme\Vokabeltrainer\Vokabeltrainer_halbfinal\jyt
hon-demo-client-master_Client“(sofern an der Ordnerstruktur der entpackten .zipDatei nichts geändert wurde). Im Ordner angekommen, gibst du den Befehl „gradlew
runClient“ ein und wartest, bis der auf dem Bild sichtbare Text in der
Kommandozeile steht.

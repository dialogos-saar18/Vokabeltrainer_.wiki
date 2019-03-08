Bevor Sie den Dialog starten können, müssen Sie erst den Client starten.
Davor müssen Sie zuerst in der Python-Datei "client_final.py", die Sie zusammen mit dem Vokabeltrainer heruntergeladen haben, den Wert der Variable
"url" zu "jdbc:sqlite:" gefolgt von dem Pfad auf dem die Datei "Lektionen.db" auf
Ihrem PC liegt (z.B. "jdbc:sqlite:C:/Users/marc_/Desktop/Dialogsysteme/Vokabeltrainer/VokTrainer2/Vokabeltrainer2/jython-demo-client-master/Lektionen.db" und den Wert der Variable "pfad" zum Pfad zur Datei "alleLektionen" gefolgt von ihrem Dateinamen ("C:/Users/marc_/Desktop/Dialogsysteme/Vokabeltrainer/VokTrainer2/Vokabeltraine
r2/jython-demo-client-master/jython-demo-clientmaster_neueLektion/Lektionen/alleLektionen") ändern. Dabei ist zu beachten, dass alle Backslashes in den Pfaden durch normale Slashes zu ersetzen sind.
Das sieht dann in etwa so aus:
![](https://i.ibb.co/H2BjCdL/pfade.png)

Das starten des Clients funktioniert über die Kommandozeile (Zum Öffnen der Kommandozeile gibt es hier mehr: [Link einfügen]). Zuerst bewegen Sie sich mit dem Kommandozeilenbefehl "cd [Pfad]" in das Verzeichnis, in dem sich der Client befindet, also „C:\Users\marc_\Desktop\Dialogsysteme\Vokabeltrainer\Vokabeltrainer_halbfinal\jyt
hon-demo-client-master_Client“(sofern an der Ordnerstruktur der entpackten .zipDatei nichts geändert wurde). Im Ordner angekommen, geben Sie den Befehl „gradlew runClient“ ein und warten, bis der auf dem Bild sichtbare Text in der
Kommandozeile steht.
![](https://i.ibb.co/Z1Z023V/shell.png)
Nachdem der Client startbereit ist, können Sie sich wieder dem Dialog zuwenden. 
Um den Dialog zu starten, müssen Sie nur auf den Button „Ausführen“ oben in der Leiste des eben geöffneten DialogOS klicken. 
![](https://i.ibb.co/VBSbJvf/Ausf-hren.png)
Dann startet der Dialog.


Autor: Marc Altmeyer
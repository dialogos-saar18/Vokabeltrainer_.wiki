Der Vokabeltrainer startet in einem Hauptdialog, von dem aus man in drei Unterdialoge kommen kann. Ein Unterdialog ist für das Wörterbuch, einer für das Erstellen neuer Lektionen und ein dritter für die Abfrage. In diesen Unterdialogen werden dann unterschiedliche Befehle an einen Jython-Clienten geschickt.<br> 
### Wörterbuch 
Der Unterdialog für das Wörterbuch schickt einen Befehl an den Clienten, sodass dieser eine Gui (alle Guis sind in jython swing geschrieben) öffnet, in der man deutsche Worte eintippen kann. Dann importiert er aus einem Python Programm eine Funktion, die dieses Wort in der API von leo.org eingibt und die englische Bedeutng aus der Rückgabe heraussucht. Leider mussten wir diesen Umweg gehen, da jython Probleme mit dem Importieren einiger Pyhton Bibliotheken hat und desshalb urllib2 nicht importierte. Das englische Wort wird wieder an Dialogos zurückgesendet und vorgelesen. 
### Lektionen erstellen
In diesem Unterdialog wird ein Befehl an den Clienten geschickt, sodass dieser wieder eine Gui öffnet, diesmal diejenige, in der die Lektionen bearbeitet werden können. 
### Abfrage

Autor: Leonie Harter
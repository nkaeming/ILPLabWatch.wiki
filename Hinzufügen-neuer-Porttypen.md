# Aufgaben von Ports
Portklassen sind die lesende Schnittstelle zwischen ILPLabWatch und der Hardware des Raspberry Pi. Portklassen stellen benutzerdefinierte Methoden bereit um:
* Sensordaten zu erfassen
* Einstellungsmöglichkeiten zu definieren
* Das Leseverhalten zu beeinflussen
# Schritt 0: Vorbereitung

Bevor die Entwicklung von Postklassen beginne kann, müssen folgende Dinge überlegt werden:
* Wie wird der Sensor von Python angesteuert?
* Wie häufig ist es technisch möglich den Sensor anzusteuern?
* Handelt es sich um ein Bus-System (z.B. OneWire)? Können mehrere physische Sensoren von einer Portklasse (z.B. Digital Analog Wandler) angesteuert werden?
* Ist der Port selbst reaktiv, kann er also ohne zeitlich wiederholenden Aufruf Veränderungen mitteilen? (Betrachte Hierzu das Entwurfsmuster Observer-Listener) Ein Beispiel sind die einfachen IO-Ports
# Schritt 1: Erstellen der Dateistruktur


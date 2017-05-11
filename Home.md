# Übersicht
ILP Lab Watch ist eine Software die zur Überwachung verschiedener Sensoren auf einem IoT Gerät installiert werden kann. Voraussetzung für die Installation ist Python 3.5.

Das System kann weitestgehend über den Webbrowser konfiguriert werden, lediglich das Mappen er Sensoren muss über einen Texteditor geschehen. Zur Verwaltung und zum Auslesen der Daten muss im Webbrowser die IP-Addresse des Gerätes eingegeben werden.

Eine vollständige Referenz zu den einzelnen Klassen und Modulen befindet sich in dem Ordner docs. In einem Browser der Wahl einfach index.html öffnen und das Modul suchen.

# Grundlagen
Das System arbeitet mit drei wesentlichen Bestandteilen. Es gibt Ports, Trigger und Alerts. Ports sind im Prinzip die Sensoren. Jeder Port repräsentiert einen Sensor. Ein Sensor ist dabei limitiert auf einen Ausgabewert, also z.B. die Temperatur. Werden Sensoren wie der DHT11 verwendet, welche in der Lage sind sowohl Temperatur als auch Luftfeuchtigkeit auszulesen, so werden diese beiden Werte durch zwei Ports repräsentiert. Ports können von einem Entwickler jeder Zeit in beliebiger Zahl hinzugefügt werden. Bei jeder Änderung eines Portwertes prüft das System, ob ein Trigger auf diesen Wert existiert. Ist das der Fall, so wird dieser ausgelöst. Beim Auslösen werden alle mit dem Trigger assoziierten Alerts ausgelöst. Ein Alert ist das Gegenstück zum Port. Er ist in der Lage einen Output zu steuern. Dies kann z.B. eine Lampe oder ein Relais sein. Alerts können wie Ports vom Benutzer in beliebiger Zahl entwickelt werden.

# Updates
Die neuste Version von ILPLabWatch ist im master Branch. Um das System auf die neuste Version zu bringen, kann im GUI unter dem Punkt Verwalten ein Upate ausgeführt werden. Das System startet dann neu. Während dieser Zeit wird das Logging unterbrochen.

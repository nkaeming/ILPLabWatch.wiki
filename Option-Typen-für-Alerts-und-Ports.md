Für Ports und Alerts lassen sich Options definieren, die über die elementare Verwendung hinaus gehen. Dies ermöglicht eine große Flexibilität beim Einsatz des Programms und ermöglicht es Programmierern einfach neue Ports und Alerts hinzuzufügen ohne sich Gedanken über das UI oder die Prüfung der Nutzereingaben zu machen. In dem Pythonmodul für einen Port oder einen Alert befindet sich neben der Pythonklasse und der leeren `__init__.py` optional auch eine **options.cfg**. Wird diese Datei angelegt, so erkennt sie das System und benutzt sie. Sie beinhaltet alle Informationen zu Einstellmöglichkeiten die der Benutzer später an dem Port oder dem Alert einstellen kann. Das System erkennt folgende Typen:
* Number
* Text
* Boolean

Die Datei wird im JSON Format geschrieben.
Zunächst ein Beispiel:
````
{
    "systemName": {
        "type": "text",
        "name": "Bezeichnender Name der Option",
        "description": "Beschreibung der Option",
        "standard": "Voreingestellter Wert",
        "final": True,
        "tabIndex": 1
    },
    "nächsteOption": {
    ...
    }
}
````
Jede Option hat unabhängig von ihrem Typ verschiedene Einstellmöglichkeiten. Sollen für einen Port oder Alert mehrere solcher Optionen angeboten werden, so werden diese nach JSON Regeln durch Kommata aneinander gefügt. 

systemName ist der Name der Option. Diesen wird nie ein Nutzer sehen. Er unterliegt [a-z][A-Z][0-9]. Er sollte so gewählt werden, dass ihn jeder spätere Programmierer versteht. In der Port- oder Alert-Klasse kann diese Option dann mit `self.getSetting("systemName")` aufgerufen werden.

|Schlüssel|Beschreibung|Standard wenn nicht spezifiziert|Notwendig|
|:-------:|:----------:|:------------------------------:|:-------:|
|type|Der Typ der Option (Number, Boolean, Text)||Ja|
|name|Der Name der Option den der Benutzer sieht||Ja|
|description|Eine Beschreibung der Option||Nein|
|standard|Der Standardwert der Option||Nein|
|final|Wenn hier True gesetzt wird, so kann diese Option vom Nutzer nach der Erstellung nicht mehr geändert werden|False|Nein|
|tabIndex|Das Auftreten in der Oberfläche, falls nicht gesetzt wird nach Name alphabetisch sortiert|0|Nein|
|required|Ist diese Einstellung auf True, so muss das Feld vom Nutzer ausgefüllt werden|False|Nein|

Jeder Optionstyp kann auch weitere notwendige oder auch optionale Einstellungen haben (siehe unten)

# Number
Eine Option des Typ Number wird in der Benutzeroberfläche als Numberinputfield angezeigt und durch das System geprüft. Es wird zunächst nicht zwischen Floats oder Integern unterschieden (siehe resolution). Weitere Einstellungen neben denen für alle Typen sind:

|Schlüssel|Beschreibung|Standard wenn nicht spezifiziert|Notwendig|
|:-------:|:----------:|:------------------------------:|:-------:|
|min|Der minimale Wert der Zahl|0|Nein|
|max|Der maximale Wert der Zahl|100|Nein|
|resolution|Die Auflösung der Zahl (entscheidet also über Integer (1) oder Float (z.B. 0.1))|1|Nein|

# Text
Eine Option des Typ Text wird als normales Textinputfield angezeigt. Im System werden Einstellungen als String gespeichert. Zusätzliche Einstellungen sind:

|Schlüssel|Beschreibung|Standard wenn nicht spezifiziert|Notwendig|
|:-------:|:----------:|:------------------------------:|:-------:|
|length|Die Anzahl der Zeichen, die ein Benutzer eingeben darf|20|Nein|
|regex|Ein regulärer Ausdruck (Pythonkonform), welcher nach der Eingabe überprüft wird||Nein|

# Select
Eine Option des Typ Select wird als Select Option angezeigt. Im System werden Einstellungen als Werttyp gespeichert. Zusätzliche Einstellungen sind:

|Schlüssel|Beschreibung|Standard wenn nicht spezifiziert|Notwendig|
|:-------:|:----------:|:------------------------------:|:-------:|
|options|Die auszuwählenden Optionen als Liste von zweier Tupel (Wert, Bezeichner)|[(None,None)]|Nein|
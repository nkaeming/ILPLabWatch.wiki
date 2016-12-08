Wenn dem System ein neuer Porttyp - also ein neuer Sensortyp - hinzugefügt werden soll, so geschieht dies in /Ports/PortTypes


Jeder PortTyp besteht aus einer eigenen Datei mit dem Portnamen. In der Datei wird eine Klasse geschrieben, welche den gleichen Namen trägt wie die Datei. Wird ein anderer Name verwendet, so kann das System den Port nicht finden. Namen für Ports bestehen aus [a-z],[A-Z] und [0-9]. Andere Zeichen sind nicht zulässig.

Die Klasse erbt von der Klasse abstractPort, welche in Ports/ zu finden ist.

## Klassenkonstanten
Es gibt einige Klassenkonstanten, welche jede Portklasse haben muss. Diese dienen zur Darstellung im UI und zur korrekten Verwendung vom System.
### description
Die Klassenkonstante **description** soll den Port beschreiben. Sie dient nur zur Übersicht im UI und hat keine technische Bedeutung.
### options
Manchmal ist es notwendig, dass bei der Einrichtung von Ports einige zusätzliche Informationen benötigt werden. Diese werden in der Klassenkonstante **options** festgeleget.
Eine options Konstante kann z.B. so aussehen:
`{
"randomSeed": {
            "name": "Random Seed",
            "type": "text",
            "description": "Ein Seed für den Zufallsgenerator.",
            "standard": "abc",
            "tab": 1,
            "final": True
        },
        "min": {
            "name": "minimaler Wert",
            "type": "number",
            "description": "Der minimale Wert als Integer den der Dummyport ausgeben soll.",
            "standard": 0,
            "tab": 2,
            "min": -2000,
            "max": 2000,
            "step": 1,
            "final": False
        }
}`




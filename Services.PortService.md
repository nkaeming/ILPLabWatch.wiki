# PortService
Der Portservice verwaltet alle Ports des System. Er stellt einen Speicherplatz für alle Ports in Form einer Liste zur Verfügung. Sie erbt aus den den Klassen Observable, Observer und PersistantObject. Der Portservice kennt einen zugeordneten Triggerservice.

## setTriggerService
setTriggerService ist eine Funktion zur Dependency Injection des TriggerService. Beim erzeugen der Services ist es wichtig, zunächst den Portservice und den Triggerservice zu initialisieren, da der Triggerservice bereits erstellte Ports braucht.

## setUp
Erzeugt Instanzen der Portklassen und legt diese in einer Liste ab.

## generateAndAddNewPort
Erzeugt einen neuen Port anhand einer Konfiguration und fügt diesem dem PortService hinzu. Sie kann als eine Art Fabrikmethode angesehen werden.

## generatePort
Erzeugt einen Port, fügt diesen aber im Gegensatz zu generateAndAddNewPort nicht dem Portservice hinzu und gibt diesen stattdessen zurück. Sie kann als Fabrikmethode angesehen werden.

## getPorts
Gibt eine Liste der registrierten Ports zurück. Der Parameter setting gibt an, nach welchem setting die Ports sortiert werden sollen. Der Standardwert ist name. Der Parameter reverse gibt die Möglichkeit die Sortierung umzukehren.

## getPortsByType
Gibt alle Ports einen bestimmten Typs zurück.

## getPortByID
Gibt einen Port zurück, der die übergebene ID hat. Andernfalls wird None zurückgegeben.

## getPortByName
Gibt einen Port zurück, der den übergebenen Namen hat. Andernfalls wird None zurückgegeben.



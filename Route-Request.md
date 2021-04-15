
#### Route Request (Flag=3)
|  |  |  |  |  |
|--|--|--|--|--|
| source | flag | ttl | hops | endNode |

**Format der Nachricht in Byte (x = 1 Byte)**
|  |  |  |  |  |
|--|--|--|--|--|
| xxxx | x | x | x | xxxx |

Die Route Request Nachricht geht an alle Knoten im Empfangsbereich. 
- **|** ist das Trennzeichen das vor und nach jedem Feld eingefügt wird.
- **source** enthält die Adresse des Anfragestellers der Route im _vierstelligen Format_ (zB. 0131) 
- **flag** enthält den Integer Wert 3
- **ttl** enthält die noch verbleibenden hops bis die Nachricht verworfen wird im _einstelligen Format_
  - Der ursprüngliche Absender setzt den Startwert = 5.
  - jeder weitere sendende Knoten subtrahiert 1 
  - bei 0 verarbeitet der Knoten das Paket, aber verwirft es danach. (Schliesst auch den Fall aus, dass die requested_node das Paket ungesehen verwirft.)
- **hops** Feld beinhaltet den Wert als signed integer die das Paket schon zurückgelegt hat im _einstelligen Format_
  - Der ursprüngliche Absender trägt der Startwert = 0 ein.
  - jeder empfangende Knoten addiert dem Wert beim Senden 1 hinzu.
- **endNode** beinhaltet die Adresse des Zielknotens der Route
  - solange die Adresse nicht mit eigener übereinstimmt wird RouteRequest weitergeleitet

![Erklärung source/endNode](https://github.com/s0540636/Protokoll/blob/main/explanation_source_end_node.jpg)

##### Beispiel

Die Bezeichnungen für die Adressen sind nur Platzhalter für eine bessere Lesbarkeit. Kn1 entspricht also 0131.
Knoten1 will an Knoten6 eine Nachricht schicken. Dafür sendet Kn1 eine Route-Request als Broadcast-Nachricht. 
Empfängt Knoten1 nach einer kurzen Wartezeit kein Route Reply, sendet er erneut einen Request. Erst nach dem 
dritten Fehlversuch wird die Request-Nachricht gelöscht. 

1. Knoten1 sendet einen RouteRequest als Broadcast und **Knoten2** empfängt:

`LR,Kn1,{len},|Kn1|3|5|0|Kn6|` (raw message)

| source | flag | ttl | hops | endNode |
|--------|------|-----|------|----------|
| Kn1 | 3 | 5 | 0 | Kn6 |

TTL wird heruntergezählt und bei Hops wird 1 hinzu addiert.
Nun trägt Knoten2 folgendes in seine Routingtabelle ein:

| Zielknoten | Nachbar |  Hops |
|------------|---------|-------|
| Kn1        | Kn1     | 1     |

2. Knoten2 wartet eine zufällige Zeit zwischen 0 und 2 Sekunden(Dient dazu, das Protokoll stabiler zu machen, da nicht alle Knoten gleichzeitig senden) und sendet dann einen RouteRequest als Broadcast und **Knoten5** empfängt:

 `LR,Kn2,{len},|Kn1|3|4|1|Kn6|`
| source | flag | ttl | hops | endNode |
|--------|------|-----|------|----------|
| Kn1 | 3 | 4 | 1 | Kn6 |

Nun trägt Knoten5 folgendes in seine Routingtabelle ein:

| Zielknoten | Nachbar |  Hops|
|--|--|--|
| Kn1 | Kn2 | 2 |

**Knoten5 weiß nun, dass er Knoten1 mit zwei Hops über Knoten2 erreichen kann.**

3. Knoten5 wartet wieder eine zufällige Zeit zwischen 0 und 2 Sekunden und sendet dann einen RouteRequest als Broadcast und **Knoten6** empfängt:

 `LR,Kn5,{len},|Kn1|3|3|2|Kn6|`
| source | flag | ttl | hops | endNode |
|--------|------|-----|------|----------|
| Kn1 | 3 | 3 | 2 | Kn6 |

Nun trägt Knoten6 folgendes in seine Routingtabelle ein:

| Zielknoten | Nachbar |  Hops|
|--|--|--|
| Kn1 | Kn5 | 3 |

**Knoten6 weiß nun, dass er Knoten1 mit drei Hops über Knote5 erreichen kann.**

Da Knoten6 sieht, dass `RequestedNode==self` sendet er einen RouteReply an Knoten1 (`source`) zurück.
Somit weiß Knoten 6 schonmal, dass die Route zu Knoten 1 über Knoten 5 mit 2 Hops geht. Jetzt muss nur noch Knoten 1 den Weg zu Knoten 6 durch den Reply erfahren.
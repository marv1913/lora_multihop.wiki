#### Ablauf der Nachrichtenübermittlung ohne Route
- Sende RREQ als Broadcast (Flag 3)
- Empfange RREP (Flag 4)
- Sende Nachricht nächsten Hop in Routingtablle (Flag 1)

#### Nachrichtenformat
- Alle Nachrichten beginnen mit SOURCE, FLAG, TTL
- Alle Felder werden durch das Trennzeichen `|` eingeleitet und beendet

|  |  |  |  |  |  |  |  
|--|--|--|--|--|--|--|
|\|| source |\||flag|\||ttl|\|

**Format der Nachricht in Byte (x = 1 Byte)**
|  |  |  |  |  |  |  | 
|--|--|--|--|--|--|--|
|x| xxxx |x| x |x| x |x|
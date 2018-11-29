### Sprintziel:<br>
Es wird "Alexa öffne Guidelines" aufgerufen. Alexa antwortet darauf entweder mit dem Vornamen, falls dieser bereits im Profil hinterlegt ist. Andernfalls wird der User gebeten seinen Vornamen zu nennen. Dieser wird dann abgespeichert und der 
User wird mit seinem Namen angesprochen. Der User kann die Hilfefunktion aufrufen und zwischen verschiedenen Optionen wählen.<br><br>
-Speicherung von Variablen wie beispielsweise des Vornamens in der DynamoDB<br>
-Auslesen von Variablen aus der DynamoDB und Weiterverarbeitung dieser<br>
-Einrichtung einer Begrüßung<br>
-Aufruf der Hilfefunktion mit Reply zu den jeweiligen Optionen<br>

### Teameinteilung:<br>
-Die Teamaufteilung erfolgt per Assignee der jeweiligen Issues

### Wesentliche User Stories:<br>
| Name der User Story        | User Story           | Akzeptanzkriterien  |
| ---- | ----- | ----- |
| Begrüßung (UC 1)    | Als Nutzer*in möchte ich zum Start die Information erhalten, ob eine Einrichtung bereits stattfand. Der Skill begrüßt den User abhängig von der vorhandenen Konfiguration und sagt zum Beispiel: “Guten Morgen <Vorname>”. | <ul><li>variierende Begrüßungen</li><li>Begrüßung gibt Hinweis auf Konfiguration</li></ul> |
|Ersteinrichtung Benutzerkonto (UC 2)  |  Als Nutzer*in möchte ich meine Adressdaten speichern können, sodass beim späteren Gebrauch mit geringem Aufwand ich die effektivste Route zum gewünschten Ziel erhalte.| <ul><li>Stabile Internetverbindung</li><li>Here-API/GPS-Signal steht zum Zeitpunkt der Einrichtung zur Verfügung</li></ul>|
|Vorname eingeben (UC 3)  |  Als Nutzer*in soll der Skill in der Lage sein, mich mit meinem Vornamen ansprechen zu können. Es ist aber auch möglich, hier einen fiktiven Namen anzugeben.| <ul><li>Vorname wird in lokaler Variable oder persistent gespeichert</li></ul>|
|Aufruf Hilfefunktion (UC 8)  | Als Nutzer will ich, dass der Skill eine Hilfefunktion hat, der mir vor allem bei der Einrichtung des Benutzerprofils beiseite steht.||
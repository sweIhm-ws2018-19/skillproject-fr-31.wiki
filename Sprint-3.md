### Sprintziel:<br>
- Komplette Einrichtung des Benutzerkontos (inkl. Heimadresse, Zieladressen)
- Überprüfung ob Benutzerprofil existiert
- Erfragen einer Route zu einem der gespeicherten Ziele

Das Einlesen/Auslesen der Adressen (Heimadresse, Zieladresse), welche mittels HERE-API ermittelt werden, ist über die DynamoDB möglich.

### Teameinteilung:<br>
-Die Teamaufteilung erfolgt per Assignee der jeweiligen Issues

### Wesentliche User Stories:<br>
| Name der User Story        | User Story           | Akzeptanzkriterien  |
| ---- | ----- | ----- |
| Einrichtung des Benutzerkontos (UC 2)    | Als Nutzer*in möchte ich meine Adressdaten speichern können, sodass beim späteren Gebrauch mit geringem Aufwand ich die effektivste Route zum gewünschten Ziel erhalten.| <ul><li>Adresse des Geräts steht zur Verfügung</li><li>Profilkonfiguration wird aufgerufen</li></ul> |
|Heimadresse und Startstation festlegen (UC 4)  |  Als Nutzer*in erteile ich Alexa, die Erlaubnis, die Geräteadresse als Startadresse zu nutzen. Mit Hilfe dieser Adresse wird automatisch per HERE - Abfrage die Startstation festgelegt | <ul><li>Heimatadresse wird persistent in der Datenbank gespeichert</li><li>Startstation wird in lokaler Variable oder persistent gespeichert</li></ul>|
|Zieladresse und Zielstation eingeben (UC 6)  |  Als Nutzer*in will ich dem Skill Zieladressen und Zielstationen mitteilen, damit bei der späteren Routenberechnung eine einfache Aufforderung zum Start der Suche ausreichend ist.| <ul><li>Zieladressen werden in lokalen Variablen oder persistent gespeichert</li><li>Die Zielstationen werden wiederum Durch die Adressen und eine HERE - Abfrage bereitgestellt</li></ul>|
|Nächste Fahrt zur Zieladresse erfragen (UC 7)  | Als Nutzer möchte ich nach erfolgreicher Einrichtung des Benutzerprofils, die nächste Fahrt zum gewünschten Ziel erfragen können. Der Alexa-Skill untersucht mittels Schnittstelle und dem vorhandenen Benutzerprofil die aktuelle Verkehrslage und teilt dem Nutzer die effektivste Route mit.| <ul><li>Die Zieladressen werden mithilfe eines Alias aus der Datenbank entnommen</li><li>Die Route wird berechnet und Alexa anwortet dem Nutzer mit einer Zeitangabe, wann er losgehen muss</li></ul>||
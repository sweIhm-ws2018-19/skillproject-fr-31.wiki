| **Name** | Begrüßung (UC 1) |
| --- | --- |
| **Kurzbeschreibung** | Der User wird zum Start kurz von Alexa begrüßt |
| **Akteure** | User |
| **Auslöser** | Der User sagt zu Alexa z.B. &quot;öffne GuideLines&quot; |
| **Vorbedingungen** | Keine |
| **Eingehende Informationen** | Keine |
| **Ergebnisse** | GuideLines begrüßt den User |
| **Ablauf** | Keine |
| **Alternativen** | Keine |
| **Offene Punkte** |   |
| **Änderungshistorie** | 10.11.2018 erstellt – Aaron Schredl <br> 12.11.2018 Änderung – Denis Angeletta |
| **Sonstiges, Anmerkungen** | Die Art der Begrüßung hängt davon ab, ob der User bereits ein Benutzerprofil hinterlegt hat |
| **Erweiterungen** | Keine |

| **Name** | Ersteinrichtung Benutzerkonto (UC 2) |
| --- | --- |
| **Kurzbeschreibung** | Es wird ein Konto für den neuen User angelegt, mit dessen Daten Routen zu den eingerichteten Zielen berechnet werden |
| **Akteure** | User |
| **Auslöser** | Der User sagt dem Skill, dass die Einrichtung starten soll. Der User sagt z.B. &quot;Starte Einrichtungsassistent&quot; |
| **Vorbedingungen** | UC 1 |
| **Eingehende Informationen** | Benutzerkonto soll eingerichtet werden |
| **Ergebnisse** | Alexa beginnt mit der Einrichtung des Benutzerprofils. Zu Beginn wird auf die Hilfe-Funktion hingewiesen, die bei Probleme zur Einrichtung Rede und Antwort steht |
| **Ablauf** | 1. Soll die Einrichtung starten? |
| **Alternativen** | 1a Okay &quot;Vorname&quot;, möchtest du mit der Einrichtung beginnen? (Erscheint wenn der User bereits eine Einrichtung vorgenommen hat) |
| **Offene Punkte** |   |
| **Änderungshistorie** | 10.11.2018 erstellt – Aaron Schredl <br> 12.11.2018 Änderung – Denis Angeletta |
| **Sonstiges, Anmerkungen** | Wenn der User bei der Einrichtung einen Vornamen bereits eingegeben hat und den Einrichtungsassistent startet, können die Benutzerdaten überschrieben werden. |
| **Erweiterungen** | Ermögliche es direkt in die Routenabfrage zu kommen ohne den Einrichtungsassistentin aufzurufen |

| **Name** | Vorname eingeben (UC 3) |
| --- | --- |
| **Kurzbeschreibung** | Der User gibt auf Aufforderung seinen Vornamen ein |
| **Akteure** | User |
| **Auslöser** | Der Einrichtungsassistent wurde vom User gestartet |
| **Vorbedingungen** | UC 2 |
| **Eingehende Informationen** | Der Vorname des Users |
| **Ergebnisse** | Der Vorname wird vom Alexa-Skill entgegengenommen und im Benutzerkonto gespeichert |
| **Ablauf** | 1. Vorname eingeben<br>2. War `<Vorname>` deine Eingabe? |
| **Alternativen** | 2a Reprompt Message (User soll seinen Vornamen nochmals eingeben) |
| **Offene Punkte** | keine |
| **Änderungshistorie** | 10.11.2018 erstellt – Aaron Schredl<br>12.11.2018 Änderung – Denis Angeletta |
| **Sonstiges, Anmerkungen** | keine |
| **Erweiterungen** | keine |

| **Name** | Heimatadresse und Startstation einrichten (UC 4) |
| --- | --- |
| **Kurzbeschreibung** | Auf Wunsch wird per GPS dem User seine Heimatadresse mitgeteilt. Der Adresse wird zusätzlich einen Namen gegeben. Daraufhin wählt der User eine aus drei möglichen Startstationen |
| **Akteure** | User |
| **Auslöser** | Der Einrichtungsassistent erreicht den Punkt, an dem die Einrichtung der Heimatadresse und der Startstation erfolgt |
| **Vorbedingungen** | UC 2, UC 3 |
| **Eingehende Informationen** | Heimatadresse und dessen Benennung |
| **Ergebnisse** | Die Heimatadresse, dessen Benennung und die Startstation werden im Benutzerprofil für die Weiterverwendung hinterlegt |
| **Ablauf** | 1. GPS Ortung für Heimatadresse erwünscht?<br>2. Heimatadresse benennen<br>3. Startstation auswählen |
| **Alternativen** | 1a Heimatadresse eingeben<br>1b Heimatadresse per GPS bestimmen |
| **Offene Punkte** | Keine |
| **Änderungshistorie** | 10.11.2018 erstellt – Aaron Schredl<br>12.11.2018 Änderung – Denis Angeletta |
| **Sonstiges, Anmerkungen** | Keine |
| **Erweiterungen** | Keine |

| **Name** | Bevorzugtes Transportmittel eingeben (UC 5) |
| --- | --- |
| **Kurzbeschreibung** | Der User teilt dem Alexa-Skill das bevorzugte Transportmittel mit |
| **Akteure** | User |
| **Auslöser** | Der Einrichtungsassistent erreicht den Punkt, an dem die Auswahl des präferierten Transportmittel getätigt wird |
| **Vorbedingungen** | UC 2, UC 3, UC 4 |
| **Eingehende Informationen** | Das bevorzugte Transportmittel |
| **Ergebnisse** | Das bevorzugte Transportmittel wird im Benutzerprofil für die Weiterverwendung hinterlegt |
| **Ablauf** | Der User gibt per Spracheingabe sein bevorzugtes Transportmittel ein |
| **Alternativen** | keine |
| **Offene Punkte** | keine |
| **Änderungshistorie** | 10.11.2018 erstellt – Aaron Schredl<br>12.11.2018 Änderung – Denis Angeletta |
| **Sonstiges, Anmerkungen** | - Zur Auswahl stehen BUS, U-BAHN, TRAM, S-BAHN |
| **Erweiterungen** | keine |


| **Name** | Zieladressen und Zielstationen einrichten (UC 6) |
| --- | --- |
| **Kurzbeschreibung** | Der User hat die Möglichkeit drei Zieladressen und deren Zielstationen einzugeben. Zur jeder Zieladresse ist eine Benennung notwendig. |
| **Akteure** | User |
| **Auslöser** | Nach erfolgreiche Eingabe der Heimatadresse und Startstation, ist der Einrichtungsassistent an dem Punkt angelangt, an dem er nach den Zieladressen, dessen Benennung und Zielstationen fragt |
| **Vorbedingungen** | UC 2, UC 3, UC 4, UC 5 |
| **Eingehende Informationen** | Zieladressen und deren Benennungen |
| **Ergebnisse** | Die Zieladressen, deren Benennungen und die zugehörigen Zielstationen werden entgegengenommen und im Benutzerprofil hinterlegt |
| **Ablauf** | 1. Erstes Ziel eingeben<br>2. Hast du `<Adresse>`; gemeint?<br>3. Benennung erstes Ziel<br>4. Erstes Zielstation auswählen<br>5. Möchtest du ein weiteres Ziel konfigurieren? |
| **Alternativen** | 2a Ja, weiter zu 3.<br>2b Bitte wiederhole nochmal die Zieladresse!<br>4a Zweites Ziel eingeben …<br>4b Ende |
| **Offene Punkte** |   |
| **Änderungshistorie** | 10.11.2018 erstellt – Aaron Schredl<br>12.11.2018 Änderung – Denis Angeletta |
| **Sonstiges, Anmerkungen** | - Die Zielstationen werden mit GPS ermittelt |
| **Erweiterungen** | Eventuell die Begrenzung von drei möglichen gespeicherten Zielen erhöhen |

| **Name** | Nächste Fahrt zu Zieladressen erfragen (UC 7) |
| --- | --- |
| **Kurzbeschreibung** | Der User ruft den Alexa Skill auf und nennt eines der Ziele, die in seinem Benutzerprofil hinterlegt sind |
| **Akteure** | User |
| **Auslöser** | Der User sagt z.B. Alexa, wie komme ich zum `<Ziel>`? |
| **Vorbedingungen** | UC 2 |
| **Eingehende Informationen** | Das gewünschte Ziel |
| **Ergebnisse** | Der User erhält auf Basis der aktuellen Verkehrslage, welche Verbindung er nutzen soll, um am effektivsten sein gewünschtes Ziel zu erreichen. Alexa sagt z.B. &quot;Von `<Startstation>`; nehme die `<Transportmittel>` um `<Uhrzeit>`. Steige `<Zwischenhalt>` um und nehme die nächste `<Transportmittel>` Richtung `<Endstation>`. Steige an der `<Zielhaltestelle>` aus. Momentan gibt es keine Betriebsstörungen&quot; |
| **Ablauf** |   |
| **Alternativen** |   |
| **Offene Punkte** | **Die exakte Sprachführung zwischen Alexa und dem User muss noch mit dem Product Owner geklärt werden** |
| **Änderungshistorie** | 10.11.2018 erstellt – Aaron Schredl<br>12.11.2018 Änderung – Denis Angeletta |
| **Sonstiges, Anmerkungen** | - Das gewünschte Ziel wird anhand des Namens bei der Einrichtung identifiziert<br>- Verspätungen, Baustellen etc. sollen dabei berücksichtigt werden |
| **Erweiterungen** | Keine |

| **Name** | Aufruf Hilfefunktion (UC 8) |
| --- | --- |
| **Kurzbeschreibung** | Der User kann während und vor der Einrichtung seines Profil Informationen zur Einrichtung erfragen |
| **Akteure** | User |
| **Auslöser** | Der User sagt zu einem beliebigen Zeitpunkt während oder vor der Einrichtung z.B. &quot;Alexa Hilfe&quot; |
| **Vorbedingungen** | Keine |
| **Eingehende Informationen** | Keine |
| **Ergebnisse** | Der User erhält Informationen zu dem Teilder Einrichtung, zu dem er die Hilfe benötigt |
| **Ablauf** | Der User frägt nach Informationen zu dem gewünschten Einrichtungsschritt |
| **Alternativen** | Keine |
| **Offene Punkte** | Keine |
| **Änderungshistorie** | 10.11.2018 erstellt – Aaron Schredl<br>12.11.2018 Änderung – Denis Angeletta |
| **Sonstiges, Anmerkungen** | Keine |
| **Erweiterungen** | - Wenn bereits eine Konfiguration vorgenommen wurde, kann die Hilfefunktion die aktuellen Daten ausgeben |
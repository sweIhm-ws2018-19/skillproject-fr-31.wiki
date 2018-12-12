### HERE-Api Hilfsklasse

Wir haben eine HERE-Api Hilfsklasse, welche die Adressen, welche aus der Datenbank entnommen werden als Input erhält.<br>
Mit Hilfe dieser Adressen wird eine Abfrage an die HERE-API gestellt. Diese Abfrage gibt eine Map zurück, in der 0-5 Stationen enthalten sind. (Die Map wird mit Stationen gefüllt, die sich in einem Maximalradius von 500 Metern um die angegebene Adresse befinden. An erster Position in der Map steht die Haltestelle mit der geringsten Entfernung zur Heimadresse).<br>
Unter diesen Stationen wird die günstigste vom User gewählt und mit dieser weiter fortgefahren.
<br>

![images/HereApi.svg](images/HereApi.svg)
# BugFix

Behebt einige Bugs:

### GnomeAgeBug
Die Obergrenze des Attributs GnomeAge beträgt 1.000.000 Spielsekunden (278 Spielstunden). Wenn danach ein Kind geboren wird, ist es älter als 0 Wiggle-Jahre.

-> Behoben, indem das Attribut GnomeAge nicht mehr verwendet wird.

### Kleine Schreibfehler im Quellcode
* KI der Computergegner hatte einen Syntaxfehler
* Wachhaus-Arbeit hatte einen Syntaxfehler
* Transport-Erfahrung wurde an drei stellen falsch berechnet
* es konnte passieren, dass eine Holzkiepe beim Ablegen nicht richtig geleert wurde
* Zwergenstatistik (F3) hatte einen Schreibfehler und eine Funktion wurde zweimal deklariert 


# ChangeGameSettings

Man kann Einstellungen an Spiel-Werten vornehmen:
### MAX_AGE 
Verändert das Maximal-Alter der Wiggle.
* Typ: int (Zahl)
* Standard-Spiel-Wert: 24
* Wertebereich: 12-999


### POP_SOLL

![Grafik zur Visualisierung der Population](http://wiggles.ruka.at/forum/download/file.php?id=44)
Verschiebt die Populationsgrenze. D. h. man kann bestimmen, wie viele Wiggle man gleichzeitig haben kann. (Man verschiebt die waagerechte Linie ab 0,6 nach oben oder unten)

* Typ: int (Zahl)
* Standard-Spiel-Wert: 22
* Wertebereich: 18-99


# Lagerverbesserung
# Powertrank
# Produktionsstatistik
# Randlos
# RareResources
# Schubkarre
# Zwergenstatistik
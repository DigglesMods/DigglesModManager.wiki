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

### MIN_EXP
Verändert das Start-Erfahrungs-Maximum der Wiggle. Achtung: Der Wert muss kleiner als MAX_EXP sein! (es werden noch zwei Nullen der Zahl hinzugefügt)
* Typ: int (Zahl)
* Standard-Spiel-Wert: 1 (entspricht 100 im Spiel)
* Wertebereich: 1-999

### MAX_EXP
Verändert das Maximal-Erfahrungs-Maximum der Wiggle. (es werden noch zwei Nullen der Zahl hinzugefügt)
* Typ: int (Zahl)
* Standard-Spiel-Wert: 2 (entspricht 200 im Spiel)
* Wertebereich: 1-999

# Lagerverbesserung
Hier kann man mit dieser Mod differenziert auswählen, welche Items man im Lager lagern möchte.
* Es wurde "Mineralien lagern" zu "Steine einlagern", "Kohle einlagern", "Eisen einlagern", "Gold einlagern", "Kristall einlagern".
* Aus "Pilze einlagern" wurde "Pilzhüte einlagern" und "Pilzstämme einlagern".
* Man kann zusätzlich "Waffen einlagern", "Werkzeuge einlagern" und "Tränke einlagern"
* Das obere Regal wird auch genutzt. ([nach Chris1231 Anleitung](http://wiggles.ruka.at/forum/viewtopic.php?f=10&t=27))
* Pro Regalplatz werden anstatt 3 Items 9 Items gelagert. ([nach Chris1231 Anleitung](http://wiggles.ruka.at/forum/viewtopic.php?f=10&t=27))
* Holzkiepen werden bei "Werkzeuge einlagern" auch eingelagert.

Dabei wurden auch folgende Probleme und Lösungen berücksichtigt:
* Problem behoben: Es wird nicht nach neuen Problemen gesucht ([nach Zed2000 Anleitung](http://wiggles.ruka.at/forum/viewtopic.php?f=10&t=27))
* Problem behoben: Einige Waffen sind nicht lagerfähig ([nach Zed2000 Anleitung](http://wiggles.ruka.at/forum/viewtopic.php?f=10&t=27))
* Problem behoben: Items, die an der Decke kleben oder einfach nicht erkannt werden ([nach Zed2000 Anleitung](http://wiggles.ruka.at/forum/viewtopic.php?f=10&t=27))
* Problem behoben: Es musste ein neues Spiel gestartet werden, damit die Items gelagert werden. ([nach Zed2000 Anleitung](http://wiggles.ruka.at/forum/viewtopic.php?f=10&t=27))
* Problem behoben: Wenn eine gefüllte Holzkiepe eingelagert wurde, ging der Inhalt verloren. -> Jetzt wird sie vor dem Einlagern geleert.

###Einstellungen:
### ITEMS_PER_SLOT
Man kann einstellen, wie viele Items an einem Slot im Lager eingelagert werden können.
* Typ: int (Zahl)
* Standard-Spiel-Wert: 3 
* vorgeschlagener Mod-Wert: 9 
* Wertebereich: 1-20

### ADD_STORE_ROW
Man kann einstellen, ob die obere Regalreihe hinzugefügt werden soll.
* Typ: bool (Wahrheitswert)
* Standard-Spiel-Wert: false (entspricht: Nein)
* vorgeschlagener Mod-Wert: true (entspricht: Ja)
* Wertebereich: true, false

# Powertrank
Fügt dem Spiel ein neues Item "Powertrank" hinzu. Es sieht aus wie Bier und kann auch in der Brauerei hergestellt werden (1x Pilzstamm, 6x Raupe). Die Werte sind besser als beim Bier:
* beim Bier: {{atr_Hitpoints -0.01} {atr_Mood 0.3} {atr_Nutrition 0.03} {atr_Alertness -0.1}}
* beim Powertrank: {{atr_Mood 0.5} {atr_Nutrition 0.05} {atr_Alertness 0.5}}

# Produktionsstatistik
# Randlos
Entfernt den abgerundeten schwarzen Rand des Spiels.

# RareResources
# Schubkarre
# Zwergenstatistik
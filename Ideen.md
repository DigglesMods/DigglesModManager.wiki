# Mod Ideen
* AI-Verbesserung: Gegner etwas schlauer machen
* Schwierigkeitsgrad erhöhen mit Zufallsevents. Bspw. Trolle oder andere Monster greifen dein Lager an oder spawnen in nicht aufgedecktem Gebiet
* Sonnenbillen-Mod ([wiggles.ruka.at](http://wiggles.ruka.at/forum/viewtopic.php?f=10&t=71#p271))
* Texturen verbessern (siehe auch [wiggles.ruka.at](http://wiggles.ruka.at/forum/viewtopic.php?f=7&t=98) [wiggles.ruka.at](http://wiggles.ruka.at/forum/viewtopic.php?f=10&t=56)) Hierzu gibt es schon eine Mod, die bei mir aber zu Abstürzen geführt hat: DigglesHdMod
* [SammelThread im alten foren-city.de-Forum](http://web.archive.org/web/20090519021049/http://wiggles.foren-city.de/topic,94,-modding-vorschlaege.html)

# Diskussionen

### GameValue und StdValue zusammenführen
aehrraid: Die Verwendung im .dm-Format ist unklar. Der Wert ModVar.GameValue wird nie verwendet. Aktuell ist im JSON-Format nur ein Default-Value vorgesehen. Reicht der aus?

cech12: Ja das stimmt. Die Idee hinter der Unterscheidung war ursprünglich, dass man 2 Buttons hat (Standard und GameValue). Die Standardwerte sind die Standard-Einstellungen der Mod (bspw. beim Lager, dass alles aufgeteilt ist und 9 Items pro Inventarplatz). Die GameValues sind die Werte ohne Mod (also nichts aufgeteilt, 3 Items pro Inventarplatz) Das hat sich aber für viele Werte nicht angeboten, da die Werte erst durch die Mods dazukamen.

### Zentrale Nachschlageseite für alle Mods 
aehrraid: Es wäre gut, wenn es eine Seite (im Wiki) gäbe, auf der die Informationen zu allen Mods zusammengefasst wären. Diese Seite könnte man möglicherweise aus den Wiki-Einträgen der Mod-Repos zusammenbauen.

cech12: Ich wäre eher dafür, dass es pro Mod eine Seite gibt und dann vielleicht noch eine Auflistungsseite, wo auf alle Einzelseiten verlinkt wird.

### Hilfe-Links Mods
aehrraid: Im Client wäre eine Funktion gut, mit der man die Hilfe/Beschreibungsseite der Mod hier auf github ansteuern kann. Mindestens wäre aber ein zentraler Link gut.

cech12: Ja, das wollte ich in dem Atemzug auch ansprechen. Also Ideal wäre so eine Art Kurzinformation pro Mod, die Am Ende einen Link zu Mod-Info-Seite hat. Wenn wir diese Github-Pages nutzen, könnte man dort für jede Mod eine Seite einrichten, die dann simpel ansteuerbar ist.

### Download der Mods im Client

cech12: Es wäre cool, wenn man nicht per Mods.zip die Mods downloadet, sondern im ModManager die Mods, die man haben möchte, einzeln herunterladen könnte. Und vielleicht auch bei Updates der einzelnen Mods informiert werden würde. 

# Ideen & Bugs

### Gebäude-Umzug-Bug
* Nach einem Umzug in eine neue Welt werden zurückgelassene Gebäude nicht gelöscht
* [Beschreibung im alten wiggles-kochstudio.de Beitrag 3](http://web.archive.org/web/20040429203228/http://wiggles-kochstudio.de/forum/read.php?f=13&i=98&t=98)
* Aufgabe: Bug beheben in der BugFix-Mod

Nach Tests: Das Problem scheint nicht mehr aufztreten. Vielleicht wurde das in einem Patch behoben.

### Wiggle-Aufgaben-Vergessen-Bug?
* Problem beim Aufbauen/Abbauen von Gebäuden in späteren Welten ([wiggles.kochstudio.de](http://web.archive.org/web/20040531131942/http://wiggles-kochstudio.de/forum/read.php?f=28&i=2456&t=2456), [wiggles-kochstudio.de](http://web.archive.org/web/20040429203228/http://wiggles-kochstudio.de/forum/read.php?f=13&i=98&t=98))
* Problem beim Krankenhaus: "kranker" Wiggle legt sich nicht ins Bett ([wiggles-kochstudio.de (engl.)](http://web.archive.org/web/20040925133938/http://wiggles-kochstudio.de/forum/read.php?f=32&i=98&t=98))
* Wenn die Bar voll ist, teilt die Bedienung nicht mehr Bier aus.
* Aufgabe: Finde heraus, was es damit auf sich hat.

### Multiplayer-Mod
* Aufgabe: Finde heraus, wie der Multiplayer-Modus (Deathmatch, Counter Wiggles, Capture the Flag) zum Laufen gebracht werden kann.
* [foren-city.de-Beitrag Seite 1](http://web.archive.org/web/20091219101910/http://wiggles.foren-city.de/topic,168,-wiggles-multiplayer.html)
* [foren-city.de-Beitrag Seite 2](http://web.archive.org/web/20100305140937/http://wiggles.foren-city.de/topic,168,15,-wiggles-multiplayer.html)
* [Recherche zum Multiplayermodus (wiggles.ruka.at)](https://wiggles.ruka.at/forum/viewtopic.php?f=10&t=200)

### Wiggle-Skin-Änderung
* Die Kampagne mit anderen Wiggle Skins spielen
* [foren-city.de Beitrag](http://web.archive.org/web/20090519045732/http://wiggles.foren-city.de/topic,95,-mod-clan-mod.html)
* Achtung es gab einige Probleme in der Kampagne
* Aufgabe: Mod erstellen
* Vielleicht etwas einfachere Art ([Issue #22](https://github.com/DigglesMods/DigglesModManager/issues/22)): [wiggles.sux.cz](https://translate.google.com/translate?hl=en&sl=auto&tl=de&u=http%3A%2F%2Fwiggles.sux.cz%2Ftema%2F10920-scripty-aneb-menime-svet)


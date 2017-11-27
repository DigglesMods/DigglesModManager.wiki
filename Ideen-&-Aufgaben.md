# Aufgaben
* Probleme, wenn die Admin-Rechte fehlen (bspw. wenn Wiggles in C:/Programme installiert wurde) -> ggf. Adminrechte prüfen und einholen
* Bessere/Genauere Fehlerausgaben (in welche Dateien bei welchen Kommandos Fheler aufgetreten sind, Logging?)
* Produktionsstatistik Bug im Manager beheben (wenn Wiggle stirbt, der einen Erfahrungsbereich zugewiesen hatte, geht Manager nicht mehr) (existiert womöglich nicht mehr^^)
* SpielEinstellungsMod erweitern um Pilz-Wachstum und Pilzausschüttung ([Pilz-Mod von SosTheKing](http://wiggles.ruka.at/forum/viewtopic.php?f=10&t=101))
* Tip von Carsten Orthbandt: _"Wäre es nicht sicherer, das "normale" PatchDiff-Format zu benutzen? Die Suchen-Ersetzen-Methode ist u.U. zu unscharf, um Änderungen korrekt abzubilden. Sie benutzen ja schon Github und damit wohl auch git selbst. Das Format, dass "git diff" ausspuckt ist das reguläre patch-diff-Format."_

### Auf JSON-Format umsteigen, um 'proprietäres' .dm abzulösen.
cech12: Finde ich sehr gut! Können wir gern machen

### Auf github Mod-Client von Mods trennen. Jede Mod bekommt ein eigenes Repo. 
cech12: Mhh, wäre vielleicht wirklich ganz gut. Problematisch könnte sein, dass dann die User beim Zusammenstellen ihrer Mods nicht alle finden und es werden ziemlich viele Repos für doch ziemlich kleine Mods.

aehrraid: Ja, die Repos wären möglicherweise überdimensioniert, korrekt. Aber zu dem Punkt Usability steht uns ja nichts im Wege, eine Binary mit allen Mods an einer einheitlichen Stelle anzubieten. Die Mods werden nur getrennt entwickelt. Eine Kompromisslösung wäre ein Repo nur für Mods und ein Repo nur für den Client.

### GameValue und StdValue zusammenführen
aehrraid: Die Verwendung im .dm-Format ist unklar. Der Wert ModVar.GameValue wird nie verwendet. Aktuell ist im JSON-Format nur ein Default-Value vorgesehen. Reicht der aus?

cech12: Ja das stimmt. Die Idee hinter der Unterscheidung war ursprünglich, dass man 2 Buttons hat (Standard und GameValue). Die Standardwerte sind die Standard-Einstellungen der Mod (bspw. beim Lager, dass alles aufgeteilt ist und 9 Items pro Inventarplatz). Die GameValues sind die Werte ohne Mod (also nichts aufgeteilt, 3 Items pro Inventarplatz) Das hat sich aber für viele Werte nicht angeboten, da die Werte erst durch die Mods dazukamen.

### Zentrale Nachschlageseite für alle Mods 
aehrraid: Es wäre gut, wenn es eine Seite (im Wiki) gäbe, auf der die Informationen zu allen Mods zusammengefasst wären. Diese Seite könnte man möglicherweise aus den Wiki-Einträgen der Mod-Repos zusammenbauen.

cech12: Ich wäre eher dafür, dass es pro Mod eine Seite gibt und dann vielleicht noch eine Auflistungsseite, wo auf alle Einzelseiten verlinkt wird.

### Hilfe-Links Mods
aehrraid: Im Client wäre eine Funktion gut, mit der man die Hilfe/Beschreibungsseite der Mod hier auf github ansteuern kann. Mindestens wäre aber ein zentraler Link gut.

cech12: Ja, das wollte ich in dem Atemzug auch ansprechen. Also Ideal wäre so eine Art Kurzinformation pro Mod, die Am Ende einen Link zu Mod-Info-Seite hat. Wenn wir diese Github-Pages nutzen, könnte man dort für jede Mod eine Seite einrichten, die dann simpel ansteuerbar ist.

### Build-Prozess zum Verpacken aller Mods
aehrraid: Bei der Auslieferung einer neuen Version von DigglesModManager sollten alle mods mitgeliefert werden. Ein Skript, das alle Mods aller Repos in einen Ordner "Mods" zusammenpackt, wäre hilfreich.

cech12: Sinnvoll!

### Download der Mods im Client

cech12: Es wäre cool, wenn man nicht per Mods.zip die Mods downloadet, sondern im ModManager die Mods, die man haben möchte, einzeln herunterladen könnte. Und vielleicht auch bei Updates der einzelnen Mods informiert werden würde. 

# Ideen & Bugs

### Stimmung der Zwerge
* Mit höherem Zeitalter werden die Wiggles immer anspruchsvoller 
* Überlegen, wie man das nicht zur Frustration führen lässt
* [Details zu dem Problem sind im Forum zu finden. (wiggles.ruka.at)](https://wiggles.ruka.at/forum/viewtopic.php?f=3&t=58&start=10)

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

### weitere Ideen:
* Sonnenbillen-Mod ([wiggles.ruka.at](http://wiggles.ruka.at/forum/viewtopic.php?f=10&t=71#p271))
* Texturen verbessern (siehe auch [wiggles.ruka.at](http://wiggles.ruka.at/forum/viewtopic.php?f=7&t=98) [wiggles.ruka.at](http://wiggles.ruka.at/forum/viewtopic.php?f=10&t=56))
* [SammelThread im alten foren-city.de-Forum](http://web.archive.org/web/20090519021049/http://wiggles.foren-city.de/topic,94,-modding-vorschlaege.html)
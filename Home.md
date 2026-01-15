## Grobe Priorisierung
(detaillierter dann in Issues)
### Backend
- [ ] Programm/Server soll starten können i.e. main Funktion
- [ ] Logs produzieren
- [ ] Filesystem Events produzieren
- [ ] Filesystem Events konsumieren/in DB schreiben
- [ ] Datenbank lesen/schreiben über StorageManager-Funktionen
- [ ] Transaktionen
- [ ] Webserver
- [ ] PluginManager
### Frontend
- [ ] Position Tabelle/Sidebar aka index
- [ ] Tabelle
- [ ] Entry
- [ ] Sequence
- [ ] EntryInfo
- [ ] MetadataEditor (komplex)
- [ ] Logpanel

jeweils für verwendete Komponenten zuerst Platzhalter verwenden
Häufigste Layout Probleme sind mit Flexbox, hier gutes Tutorial https://flexboxfroggy.com/
Für Styling zuerst schauen ob es schon fertige Komponenten gibt https://daisyui.com/components/
## Änderungen zu Backend/Frontend Code
- alles in einem Repo, Inhalt unter backend/frontend, für test/run Befehle immer zuerst cd in den jeweiligen Ordner
- Link zu jetzigem Repo: https://github.com/oddrm/pse25
- backend: Plugins kommunizieren nicht mehr nur mit dem Pluginmanager, sondern nutzen selbstständig den gleichen Web Server wie das Frontend (wird um Methoden erweitert)
- Transaktionen sind nicht mehr auf StorageInstance Ebene implementiert sondern auch beim Web Server sichtbar
- StorageInstance wird zu StorageManager umbenannt
## Issues
Todos als neue Issues erstellen
<img width="868" height="363" alt="image" src="https://github.com/user-attachments/assets/e8e93d8a-2dfa-4b12-9e87-0957262a9b56" />

Titel/Beschreibung, Assignee sowie Project auswählen

<img width="339" height="379" alt="image-1" src="https://github.com/user-attachments/assets/1dc99f83-2f44-4a1c-8b2c-5001a24a8774" />

## Branches
Für alles außer sehr kleinen Änderungen erstmal neuen Branch erstellen
<img width="1042" height="835" alt="image-2" src="https://github.com/user-attachments/assets/4797d277-5b43-48f6-9c27-2344e81dd46d" />

Benamung sowas wie "feature/#30/serialization" (#30 ist Issue Nummer)
<img width="448" height="282" alt="image-3" src="https://github.com/user-attachments/assets/d39f7ae7-0074-4a81-ab28-a73a987212db" />

Publish Branch nicht vergessen
### Commits
Commits möglichst nur ein Feature/Fix
Commit Messages zuerst Typ:
feat: feature
fix: bugfix
test: nur tests geändert
refactor: keine Funktionaliätsänderungen, nur umschreiben
chore: nur kleine Maintenance Sachen wie Readme ändern
docs: Dokumentation

Dann Inhalt und je nach dem so was wie closes #30 
Optional längere Beschreibung

sowas wie feat! (mit Ausrufezeichen) wenn es Breaking changes gibt
Breaking Changes immer beschreiben
Beispiele für Commit Messages:
"""
 feat: Add euclidean_norm to ReachableStates, closes #30
 """
 
 """
 feat!: new() constructors for units now take a value instead of using 0.
 
 BREAKING CHANGE: new() constructors for units now take a value instead of using 0.")
"""


"""
test: Add random walk integration test
"""


=> macht uns auch das Dokument für die Implementierungsphase schreiben einfacher
### Pull Request
wenn fertig mit Implementierung, pushen, dann Pull Request erstellen
ich sollte relativ schnell draufschauen, ich hab mir Notifications dafür eingerichtet
<img width="888" height="259" alt="image-4" src="https://github.com/user-attachments/assets/adae8a1a-1c66-4ffa-8884-8697e86c3eca" />

<img width="887" height="858" alt="image-5" src="https://github.com/user-attachments/assets/4a3c5425-3641-4539-8aed-d39cdda828dc" />

Alle können bei der Pull Request die vorgenommenen Änderungen sehen, Kommentare machen/reviewen und wenn alles passt dann mit Merge pull request auf den main branch mergen
<img width="607" height="955" alt="image-6" src="https://github.com/user-attachments/assets/447b3fa6-57b5-45a1-abd2-9e5ba90aa345" />

---
das ganze kann als Git Graph dann zum Beispiel so aussehen
<img width="977" height="692" alt="image-7" src="https://github.com/user-attachments/assets/e2eefb51-e01b-4da6-b90e-de8c87f12723" />

## KI
Copilot/kleine Sachen generieren/sich Sachen erklären lassen ok, große Teile ohne gut überprüfen nicht. Schlechten Code korrigieren ist deutlich aufwendiger als neu schreiben, im Zweifel lieber Issue an jemand anderen abgeben/gar nicht machen.
## Testing
- es braucht erst mal ein bisschen bis Frontend und Backend soweit sind, dass diese zusammen laufen
- backend Funktionen über unit tests testen https://doc.rust-lang.org/book/ch11-02-running-tests.html
	- ist meistens das einfachste + müssen wir spätestens in der Qualitätssicherungsphase sowieso machen
	- irgendwas überlegen welche Daten dabei verwendet werden
	- ansonsten Postman
	- alle müssen sich die Daten von SSD kopieren; beim nächsten Treffen Laptop mitbringen
		- Backendentwickler schnell wichtig, Frontend hat etwas länger Zeit
		- vielleicht lade ich auch ein abgespecktes Datenset irgendwo hoch
- frontend muss für Datenbankanfragen Mock data erstellen
	- mock data sollte halbwegs groß sein, z.B. gleich 100 entries erstellen weil sonst Layout Probleme nicht auffallen
	- mock data als Objekte in extra Datei definieren
	- kann man generieren
	- Hauptaufwand ist Layouts/Styling schreiben/fixen, einzelne Funktionen testen ist weniger wichtig
	- optional mit storybook, wahrscheinlich erstmal overkill https://storybook.js.org/
- um beides zusammen testen muss erst mal backend größtenteils funktionieren
## Sonstiges
- Backend: in fertigem Code am Ende nirgends unwrap/todo und panic nur an sinnvollen Stellen
- Dokumentation: kann erstmal relativ knapp ausfallen, wir haben ja schon viel im Entwurfsheft stehen, es sollte aber Kommentare da sein *warum* man etwas so oder so implementiert
- Wenn man im Frontend Types (spezifisch "type" und "interface", nicht "enum" oder Funktionen) muss man "import type {x} from "y"" verwenden, ansonsten ohne das type im Import. Ansonsten bekommt man einen build error wenn man das über yarn build oder docker startet.
- wenn man den backend server ausführen will muss momentan eine postgres db irgendwo laufen. Entweder man startet die selbst oder man nutzt die docker compose (stark empfohlen), ansonsten bekommt man einen Fehler. Das ist nicht unbedingt notwendig wenn man bloß unit tests ausführt.
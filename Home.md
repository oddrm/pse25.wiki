## Grobe Priorisierung
(detaillierter dann in Issues)
### Backend
- [x] Programm/Server soll starten können i.e. main Funktion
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
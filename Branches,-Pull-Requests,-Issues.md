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
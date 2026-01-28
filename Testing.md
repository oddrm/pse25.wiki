Tests ausführen grundsätzlich über das run.tests.sh script. Das erste Mal ausführen braucht immer länger v.a. e2e bis zu mehrere Minuten. Weitere Ausführungen (auch bei Code Änderungen) sind aber deutlich schneller. Das Skript ist bis jetzt nur unter Linux getestet; es *sollte* unter Mac relativ problemlos funktionieren und unter Windows hoffentlich. Probleme dabei als Issues schreiben. 

# Arten von Tests
## Backend

Der `./run.tests.sh backend` Befehl führt sowohl unit als auch integration tests aus
Der Build findet dabei *lokal* statt, i.e. Rust muss installiert sein aber builds sind sehr schnell. Benötigt Docker Compose. Es wird eine frische Datenbank aufgesetzt, die auch verwendet werden kann (siehe tests/integration_test::test_database_connection)

### unit tests
in den Klassendateien selbst

### integration tests
im tests Ordner

## Frontend

## unit tests

mit `./run.tests.sh frontend`. Wird komplett lokal ausgeführt. Tests liegen als extra Dateien in Ordnern z.B. Entry.test.ts in components und entry.test.ts in utils.

## e2e (end to end) tests
startet sowohl backend als auch frontend und führt außerdem playwright tests aus. Unit tests werden *nicht* ausgeführt. Playwright simuliert verschiedene Browser und testet die gesamte Anwendung. Verwendet nur Docker builds, Rust oder JS Build tools werden *nicht* benötigt. Es wird ein html Report unter frontend/playwright-report generiert, kann man im Browser anschauen.

# Dev
Startet die gesamte Anwendung und baut neu bei Änderungen (momentan nur bei Änderungen im Backend). Brauch keine Rust build tools.

# Links
- [https://doc.rust-lang.org/book/ch11-00-testing.html](https://doc.rust-lang.org/book/ch11-00-testing.html)
- [https://playwright.dev/](https://playwright.dev/)
- [https://vitest.dev/](https://vitest.dev/)
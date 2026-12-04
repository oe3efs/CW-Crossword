# CW Crossword 2.0

Alle Dateien und den Ordner `raetsel` in das Hauptverzeichnis eines öffentlichen GitHub-Repositories hochladen. Settings → Pages → Deploy from a branch → main → / (root) → Save.

Lokal: im Ordner `python -m http.server 8000` starten und http://localhost:8000 öffnen. Doppelklick auf index.html funktioniert wegen JSON-Fetch nicht zuverlässig.

Neue Rätsel: JSON-Datei nach dem Muster raetsel/16-01.json anlegen und einen Eintrag in katalog.json ergänzen. id eindeutig wählen, lesson, title, allowed (exakter Zeichenvorrat) und file setzen. Koordinaten sind nullbasiert [x,y]; b ist Fragefeld, p sind Lösungsfelder, arrow ist → oder ↓. Maximal zehn Wörter. Fragen in Großbuchstaben, nur erlaubte Zeichen und Leerzeichen. Antworten A-Z und 0-9. Die Anwendung prüft Zeichenvorrat, Positionen und Kreuzungen. Für vollständiges Offline-Update Cache-Version in sw.js bei jeder Veröffentlichung erhöhen.

PWA: auf iOS Safari → Teilen → Zum Home-Bildschirm; Android/Chrome → Menü → App installieren bzw. Zum Startbildschirm. Offline nach erfolgreichem erstmaligem Online-Aufruf. Fortschritt und Einstellungen bleiben im jeweiligen Browser gespeichert.

Lektion 16 ist enthalten; weitere Lektionen erst nach Bestätigung der Zeichenfolge.

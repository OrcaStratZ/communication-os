COMMUNICATION OS — Version 1.0

Die App speichert Daten ausschließlich im lokalen Webspeicher. Die App-Dateien werden beim ersten Online-Aufruf per Service Worker für Offline-Nutzung zwischengespeichert. 
Eine direkt aus Dateien geöffnete HTML-Datei ist keine zuverlässig installierbare iPhone-PWA. Die Hosting-Adresse beibehalten, da Daten an die jeweilige App/Adresse gebunden sind.

NUTZUNG
Heute: Basisübungen und wechselnder Fokus, + und − zum Zählen.
Skills: 10 Bereiche mit 52 Unterfähigkeiten.
Statistik: Reps, Tage, Streak, 7-Tage-Ansicht und Historie. Die Planquote gilt für den zuletzt ausgewählten Tagesfokus; alle Reps zählen zum Volumen.
Journal: Situation, altes Verhalten, neues Verhalten.
Setup: Ziele ändern, JSON-Backup exportieren/importieren, heutige Reps zurücksetzen.
Ein neuer Kalendertag erzeugt automatisch eine neue Liste. Frühere Tage bleiben gespeichert.

WICHTIG: Lokaler Speicher ist kein garantiert dauerhaftes Backup. 
Bei Löschen der App/Webdaten, Speicherbereinigung oder Gerätewechsel können Daten verloren gehen. Regelmäßig unter Setup exportieren. 
Keine Synchronisation zwischen Geräten. Import ersetzt den vorhandenen Datenbestand.

LOKAL AM COMPUTER TESTEN
Im App-Ordner: python3 -m http.server 8000
Dann http://localhost:8000 im Browser aufrufen. Für die iPhone-Installation ist HTTPS erforderlich (außer lokalen Entwicklungs-Sonderfällen).

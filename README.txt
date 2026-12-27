3D-Druck-Rechner – Version 6

Enthalten:
- index.html – vollständige App mit reparierter Filamentverwaltung
- manifest.json – PWA-Manifest
- sw.js – Offline-Cache, Version v6
- icon.svg – App-Symbol

Update auf GitHub Pages:
1. ZIP entpacken.
2. Alle fünf Dateien im Hauptverzeichnis des Repositories hochladen und vorhandene Dateien ersetzen.
3. Änderungen committen.
4. Die App auf dem Handy einmal online neu öffnen.

Filament hinzufügen:
Der Button legt ein neues Profil (bis maximal 11) mit Standardpreis 20 €/kg an.
Das Profil erscheint sofort in der erweiterten Verwaltung und in der Rechneransicht.
Profile und Einstellungen werden lokal im Browser gespeichert.

„Neue Berechnung“ leert die Druckeingaben, nicht die Profile oder Einstellungen.
Stromkosten sind Schätzwerte auf Basis der eingestellten Druckerleistung.
Die Marge bezieht sich auf den Verkaufspreis; Steuern und weitere Verkaufskosten sind nicht enthalten.


Version 7 – Startwerte:
- Erstes Profil heißt standardmäßig „Filament 1“.
- Alle Verbrauchs- und Zeiteingaben sowie Verkaufspreis starten bei 0.
- „Neue Berechnung“ setzt diese Eingaben wieder auf 0.
- Bestehende lokal gespeicherte Filamentprofile und Kosteneinstellungen bleiben erhalten.

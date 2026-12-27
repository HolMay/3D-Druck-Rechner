3D-Druck-Rechner – Offline-fähige Mini-App

Dateien: index.html, manifest.json, sw.js und icon.svg.

Für eine installierbare Android-PWA und Offline-Funktion muss die App einmal über HTTPS geladen werden. Eine lokal geöffnete HTML-Datei reicht dafür nicht.

Einfacher Veröffentlichungsweg:
1. Entpacke den ZIP-Ordner.
2. Lade die vier Dateien in ein neues GitHub-Repository hoch.
3. Repository Settings > Pages > Deploy from a branch > main > /root > Save.
4. Öffne die erzeugte HTTPS-Adresse auf dem Android-Handy in Chrome.
5. Wähle „App installieren“ oder Chrome-Menü > „App installieren“ / „Zum Startbildschirm hinzufügen“.
6. Einmal online laden; danach kann die App offline starten.

Einstellungen werden lokal auf dem Gerät gespeichert. Es werden keine Berechnungen an einen Server übertragen.

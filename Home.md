# Evolution verfolgen:

## Gesamt-Checkliste Abschlussprojekt – Secure Software Engineering

### 🔐 Anmeldung & Registrierung

* [X] Anmeldung mit Nutzername und Passwort möglich
* [ ] Sinnvolle Fehlermeldungen bei fehlgeschlagener Anmeldung
* [ ] Registrierung als Benutzer möglich
* [ ] Passwortstärke wird überprüft
* [ ] Passwörter werden sicher gespeichert (z. B. Hashing + Salt)
* [ ] E-Mail-Adresse gehört nachweislich dem Benutzer
* [ ] Eingabeformulare sind vor Angriffen geschützt (z. B. XSS, CSRF)
* [ ] Schnittstellen für Anmeldung sind vor Angriffen geschützt
* [ ] Schnittstellen für Registrierung sind vor Angriffen geschützt
* [ ] Rolenauswahl möglich (nur bei Gruppengröße = 3)

---

### 🛂 Authentifizierung & Autorisierung

* [ ] Angemeldete Nutzer werden authentifiziert
* [ ] Angemeldete Nutzer werden autorisiert
* [ ] Autorisierungsinformationen werden sicher gespeichert
* [ ] Nutzer haben nur die ihrer Rolle entsprechenden Rechte (Gruppengröße = 3)

---

### 📝 Notizen & Markdown

* [ ] Notizen können mit Markdown erstellt werden
* [ ] Markdown-Rendering ist sicher gegen Angriffe
* [ ] HTML-Tags im Markdown werden sicher verarbeitet
* [ ] Öffentliche und private Notizen sind korrekt getrennt
* [ ] Private Notizen sind nicht über erratbare Links zugänglich
* [ ] Zugriff auf Notizen über Direktlinks ist korrekt abgesichert
* [ ] Schnittstellen zum Erstellen von Notizen sind sicher
* [ ] Schnittstellen zum Abfragen von Notizen sind sicher
* [ ] Schnittstellen sind sicher für andere Anwendungen nutzbar

---

### 📺 Social Plugins (YouTube)

* [ ] YouTube-Videos können per Markdown-Erweiterung eingebettet werden
* [ ] Eingebettete iFrames sind sicher konfiguriert

---

### 🔎 Suche

* [ ] Suche nach öffentlichen Notizen möglich
* [ ] Suche nach eigenen Notizen möglich
* [ ] Suchbegriff wird über den Ergebnissen angezeigt
* [ ] Suchbegriff erscheint als Query-Parameter in der URL
* [ ] Suchfeld ist vor Angriffen geschützt

---

### 🔁 CI/CD & DevOps

* [ ] Dependencies werden automatisch aktualisiert
* [ ] Warnungen bei Sicherheitslücken in Dependencies
* [ ] Automatischer Test für das Frontend vorhanden
* [ ] Automatischer Test für das Backend vorhanden
* [ ] Docker-Container werden automatisch gebaut
* [ ] Docker-Container werden in einer Container-Registry gespeichert

---

### 📦 Abgabe & Organisation

* [ ] Docker-Compose-Datei zum Starten der Anwendung vorhanden
* [ ] Präsentation als PDF im Repository enthalten
* [ ] Dozenten wurden zum Repository hinzugefügt
* [ ] Abgabe-Link wurde in Moodle eingereicht


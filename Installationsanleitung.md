# Installationsanleitung

Die Installation dieser Mehrschichtanwendung benötigt ein wenig Programmiererfahrung.

## 1. Datenbank-Installlation

Erstellen Sie eine MongoDB-Datenbank in ihrem Netzwerk oder bei einem Cloud-Anbieter. Der Name der Datenbank kann frei gewählt werden.

## 2. Backend-Installation

Verwenden Sie einen NodeJS und deployen Sie Verzeichnis build. Sie können auch das mitgelieferte Dockerfile nutzen.

Setzen Sie den Connection String zur Datenbank in die Umgebungsvariable MONGODB_URI. Setzen Sie außerdem die Variable AUTH_MODE entweder auf `jwt` oder `ntlm`.

Wenn Sie die Variable auf jwt setzen, benötigen Sie zwei zusätzliche Variablen:
 * JWT_SERVER_KEY enthält das Geheimnis zum Signieren des JWT-Tokens.
 * SALT enthält einen Wert zwischen 12 und 16, mit dem Sie die Verschlüsselungsstärke für die Passwörter festlegen. 12 ist normale Sicherheit und benötigt ca. 500 ms für die Verschlüsselung, 15 ist sicherer, benötigt aber rund 2 Sekunden.

Wenn Sie die Umgebungsvariable AUTH_MODE auf ntlm setzen, benötigen Sie einen Windows-Server für die Anwendung.

## 3. Frontend-Installation

Verwenden Sie einen beliebigen Web-Server für das Angular-Projekt CMDB. Sie können auch einen beliebigen Web-Server einsetzen, bei dem der HTTP-Fehler 404 auf die Seite index.html umgeleitet wird. CORS funktioniert mit der Anwendung, weil das Backend sich darum kümmert.

Falls Sie nicht mit Angular vertraut sind, hier eine Kurzanleitung:

1. Installieren Sie NodeJS auf Ihrer Entwicklungsmaschine.
2. Starten Sie eine Eingabeaufforderung im Verzeichnis ng-frontend
3. Führen Sie `npm install` aus. Für diesen Befehl wird eine Internetverbindung benötigt.
4. Führen Sie `ng build backend-access --prod` aus.
5. Führen Sie `ng build --prod cmdb` bzw. `ng build --prod dcman` aus. Für die automatische englische Übersetzung von cmdb geben Sie `--configuration=production,en` statt `--prod` ein.
6. Kopieren Sie die Dateien aus dem Verzeichnis `dist/cmdb` bzw. `dist/dcman` auf den Web-Server in das entsprechende Verzeichnis. Beide Applikationen können nebeneinander auf demselben Server angeboten werden.
7. Konfigurieren Sie den Web-Server so, dass der HTTP-Fehler 404 auf index.html umgeleitet wird
8. Passen Sie in der Datei `asset/config/config.production.json` die URL an, mit der das Backend erreicht werden soll.
9. Testen Sie, ob die Anwendung startet, indem Sie die URL für das Frontend aufrufen.
10. Erzeugen Sie mindestens einen Benutzer mit der Rolle Administrator, so dass die Sicherheitsmechanismen wirksam werden.

Die Anwendung cmdb ist vollständig in Deutsch geschrieben, kann aber mit dem Angular-Werkzeug i18n internationalisiert werden. Eine englische Übersetzung aller Begriffe ist in den i18n-Attributen enthalten. DCMan ist vollständig englisch, derzeit existiert keine deutsche Übersetzung.

Sie können auch das mitgelieferte Dockerfile benutzen.

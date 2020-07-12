# Installationsanleitung

Die Installation dieser Mehrschichtanwendung benötigt ein wenig Programmiererfahrung und eine Visual Studio IDE.

## 1. Datenbank-Installlation

Erstellen Sie eine Datenbank auf einem MS SQL Server in ihrem Netzwerk. Vresion 2012 oder höher wird benötigt. Der Name der Datenbank kann frei gewählt werden; und weil ich Präfixe für alle Tabellen und Stored Procedures verwende, ist auch die Integration in eine existierende Datenbank mit anderen Applikationsdaten möglich, wenn auch nicht empfohlen. Es muss zwingend das dbo-Schema verwendet werden, sonst müssen Dutzende Stored Procedures geändert werden.

Verwenden Sie den Schemaabgleich im Kontextmenü des Database-Projekts, um damit automatisiert die Tabellen und Stored Procedures zu erzeugen.

Der Benutzer, mit dem die Anwendung auf die Datenbank zugreift - auch ein Computerkonto kann verwendet werden - benötigt keine Schreibrechte auf Tabellen. Es ist nur notwendig, alle Stored Procedures ausführen zu dürfen.

## 2. Backend-Installation

Verwenden Sie einen Internet Information Server und deployen Sie das kompilierte Projekt CMDB in ein Verzeichnis Ihrer Wahl. Erzeugen Sie daraus eine Anwendung, die ASP.NET in der Version 4.8 ausführen kann. Der Benutzer für den Anwendungspool muss sich auf der Datenbank anmelden und gespeicherte Prozeduren ausführen können.

Ändern Sie die Datei web.config, um die Verbindungszeichenfolge im Wert ConnectionString anzupassen.

## 3. Frontend-Installation

Verwenden Sie einen beliebigen Web-Server für das Angular-Projekt CMDB. Der IIS für das Backend darf verwendet werden, Sie können aber auch einen anderen Server einsetzen. CORS funktioniert mit der Anwendung, weil das Backend sich darum kümmert.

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


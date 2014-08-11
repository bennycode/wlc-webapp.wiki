# Run We Love Coding

## Voraussetzungen

- Java SE Development Kit 8 ([Download](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html))
- NetBeans IDE 8.0 ([Download](https://netbeans.org/downloads/))
- Zugang zum Google Drive: [We Love Coding (secrets)](https://drive.google.com/#folders/0BzoU6aPJEmzOWHd5UzZMampEVWc)
- Zugang zum GitHub Repository: [wlc-webapp](https://github.com/bennyn/wlc-webapp)
- MySQL Datenbank (via [XAMPP](https://www.apachefriends.org/de/index.html) o.Ä.)

## Schnellanleitung

- Datenbank erstellen
- ```nbactions.xml``` vom Google Drive ins Web-Projekt kopieren
- Node installieren
- LESS Compiler über Node installieren
- LESS Compiler in NetBeans einstellen
- Projekt durchbauen
- Datenbank starten
- Projekt deployen

## Einzelschritte

### Datenbank erstellen

Für die Entwicklung an der We Love Coding Webapp wird eine MySQL 5-Datenbank benötigt. Für die Datenbank muss ein eigener Benutzer mit allen Rechten für diese Datenbank angelegt werden. Folgende Account-Details sind dabei zu berücksichtigen:

- Database: welovecoding
- User: welovecoding
- Password: 123456
- Host: localhost

Benutzer von XAMPP können die oben angegebene Konfiguration ganz einfach über phpMyAdmin anlegen:

![](https://dl.dropboxusercontent.com/u/74217418/we-love-coding/webapp-setup/1-mysql-database.png)

### nbactions.xml kopieren

Wir haben ein Google-Drive Laufwerk, auf dem Dateien und Informationen zu unserem Projekt speichern. Das Laufwerk auf dem Dateien gespeichert werden, die nur für interne Verwendungszwecke gedacht sind, heißt "We Love Coding (secrets)". Dateien, die auch für die Öffentlichkeit bestimmt sind, werden in "We Love Coding" (ohne "secrets") abgelegt.

Die Datei ```nbactions.xml``` enthält Informationen zu Access Token und Auth Credentials unserer Webseite. Aus diesem Grund ist die Datei nicht für die Öffentlichkeit bestimmt und nur mit bestimmten Zugriffsrechten  abrufbar.

Hat man Zugriff auf die Datei ```nbactions.xml```, so muss man diese in das Hauptverzeichnis der auf GitHub ausgecheckten ```wlc-webapp``` kopieren. Die Datei wird von Git ignoriert und darf nicht in öffentlichen Repositories eingecheckt werden!

### Node und LESS installieren

Um während der Entwicklung on-the-fly LESS-Dateien zu kompilieren, muss ein LESS Compiler installiert werden. Damit ein LESS Compiler installiert werden kann, muss vorher [node](http://nodejs.org/) installiert werden. 

Es folgen die benötigten Schritte zur Installation von LESS:

1. [Install NodeJS](http://nodejs.org/)
2. On command line: 
**npm install -g less**
3. Add **lessc.cmd** (for Windows) to the LESS path in NetBeans:
**C:\Users\username\AppData\Roaming\npm\lessc.cmd**

### LESS Compiler in NetBeans einstellen

Damit NetBeans den installierten LESS Compiler kennt, muss er in NetBeans angegeben werden:

Achtung: "Generate extra information" bitte ausschalten (bei SASS und auch bei LESS)! (Siehe [Disable debug info](https://netbeans.org/bugzilla/show_bug.cgi?id=237855#c1))

![](https://dl.dropboxusercontent.com/u/74217418/we-love-coding/webapp-setup/2-less-netbeans.png)

Im Projekt sollte man nochmal überprüfen, ob dort auch die richtigen Pfade hinterlegt sind. Hat man die ```nbactions.xml``` richtig kopiert, sollte das bereits der Fall sein.

![](https://dl.dropboxusercontent.com/u/74217418/we-love-coding/webapp-setup/3-less-project.png)


### Projekt durchbauen und starten

Nach Installation aller benötigten Komponenten, kann man ein ```Clean & Build``` für die Webapp ausführen. Dabei werden Tests mit einer in-memory-Datenbank ausgeführt. Startet man die Webapp, sollte man darauf achten, dass der MySQL-Server auch gestartet ist, da es sonst zu Verbindungsproblemen mit der Datenbank kommen kann, die den erfolgreichen Start der App verhindern.
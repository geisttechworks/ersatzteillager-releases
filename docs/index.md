# Datenschutzerklärung für Ersatzteillager

Diese Datenschutzerklärung gilt für die Microsoft-Store-Ausgabe von Ersatzteillager und für die Windows-EXE einschließlich des WinGet-Pakets GeistTechworks.Ersatzteillager. Die Angaben zu Konten, Lagerdaten und Browser gelten für beide Ausgaben. Die EXE-spezifischen Angaben beziehen sich auf Version 1.0.8. Die Besonderheiten der Versionen 1.1.2 und 1.1.2.0 sowie der Store-Sicherung und -Deinstallation sind unten beschrieben.

## Wer verwaltet die Daten?

Die Person oder Organisation, die das Lager betreibt, verwaltet Konten, Zugriffe und Sicherungen. Für Auskunft, Berichtigung und Löschung wenden Sie sich an diesen Betreiber. Technische Fragen zur App beantwortet Geist Techworks unter [geisttechworks@proton.me](mailto:geisttechworks@proton.me).

## Konto, Zugangsdaten und Speicherorte

Bei der Ersteinrichtung legen Sie mit Anzeigenamen, E-Mail-Adresse und Passwort ein lokales Administratorkonto für die App an. PocketBase speichert Konten, Berechtigungen und Passwort-Hashes in der lokalen Datenbank. Das vorläufige technische Einrichtungskonto wird nach erfolgreicher Einrichtung gelöscht. Ein technisches Wiederherstellungskonto bleibt bestehen. Das dafür erzeugte Zufallspasswort wird verworfen.

Die EXE speichert ihre Daten standardmäßig im Windows-Profil unter `%LOCALAPPDATA%\Ersatzteillager`. Der Unterordner `pb_data` enthält die Datenbank, hochgeladene Anhänge und Sicherungen. Dazu gehören Artikel, Bestände, Lieferanten, Bestellungen und Buchungen. Die Buchungshistorie kann Zeitpunkt, Mengenänderung, Benutzername oder E-Mail-Adresse und die Browserkennung enthalten. Im Datenordner liegen außerdem Einrichtungsstatus, Laufzeitkonfiguration, technische Protokolle sowie lokale Zertifikate und private Schlüssel für HTTPS. Protokolle können Anfragen, IP-Adressen und Fehler enthalten.

Freitexte, Anhänge und importierte Dateien können personenbezogene Angaben enthalten. Mit Ihrer Browserfreigabe liest die Kamera QR-Codes lokal. Nur der gelesene Code wird für die Artikelsuche an die eigene Installation gesendet. Kamerabilder werden dazu nicht übertragen. Die App fragt Ihren Standort nicht ab.

Auf jedem verwendeten Gerät speichert der Browser unter anderem die Anmeldesitzung mit Zugriffstoken, Einstellungen, Einrichtungsfortschritt und zwischengespeicherte Programmdateien. Je nach Nutzung bleiben auch Ordnerfreigaben, die Adresse des KI-Adapters sowie Informationen zu bearbeiteten Scans gespeichert. Abmelden beendet die lokale Sitzung. Andere Einstellungen können erhalten bleiben.

## Sicherungen und Aufbewahrung

- **Datenbank:** PocketBase ist in 1.0.8 auf eine tägliche Sicherung um 02:00 Uhr nach dem Zeitplan des Dienstes eingestellt. Dafür muss der Dienst laufen. Er behält bis zu 30 automatische Sicherungen in `pb_data\backups`. Das ist eine Anzahl, keine feste Löschfrist in Tagen.
- **Update und Deinstallation:** Das EXE-Setup sichert vorhandene Daten vor dem Update und vor der Deinstallation. Es kopiert `pb_data` und, soweit vorhanden, den Einrichtungsstatus nach `%USERPROFILE%\GeistTechworks\Ersatzteillager-Backups\Installer`. Nach einer erfolgreichen Sicherung bleiben die fünf neuesten Installer-Sicherungen erhalten. Dieser Ordner liegt außerhalb des Datenordners.
- **Eigene Kopien:** Die Funktion „Backup erstellen“ sichert `pb_data` als ZIP mit separater Prüfsumme am gewählten Ort. Im Browser können Sie Bestand und Buchungen als Excel-Dateien sichern. Bei aktiviertem Zeitplan und freigegebenem Zielordner prüft die App beim Laden, ob das tägliche oder wöchentliche Intervall abgelaufen ist. Diese Exporte ersetzen keine vollständige Sicherung. ZIP-Dateien, Exporte und eigene Kopien löscht die App nicht nach einer festen Frist.

Sicherungen können Konten, frühere Datensätze und vertrauliche Dokumente enthalten. Schützen Sie die Speicherorte vor unbefugtem Zugriff. Bei einer Wiederherstellung können bereits gelöschte Daten wieder erscheinen.

## Netzwerk und externe Dienste in 1.0.8

- **Einrichtung und Betrieb:** Zur Einrichtung startet vorübergehend ein lokaler Dienst auf einem freien Port. Im Betrieb läuft PocketBase standardmäßig auf dem eigenen PC unter `127.0.0.1:8090`. Der Webserver Caddy leitet Anfragen der App über HTTPS auf Port 8443 an PocketBase weiter. Über HTTP auf Port 8080 stellt er die Einrichtungsseite und das öffentliche Stammzertifikat bereit. Die Windows-Firewallregeln für diese beiden eingehenden TCP-Ports gelten für das private Netzwerkprofil. Verwenden Sie ein vertrauenswürdiges Netzwerk. Prüfen Sie den Zertifikatfingerabdruck am Betreiber-PC.
- **Externe Verbindungen:** Die Standardinstallation richtet keinen öffentlichen Tunnel ein. Sie sendet keine Lagerdaten zur Synchronisierung an Geist Techworks und enthält kein Analyse-Tracking oder automatisches Fehlerreporting an den Herausgeber. Beim Öffnen externer Links, etwa zu Lieferanten, Anhängen oder dieser Datenschutzerklärung auf GitHub Pages, verbindet sich der Browser mit dem jeweiligen Anbieter. Dieser erhält unter anderem die IP-Adresse und Browserinformationen. Bei Netzwerkordnern oder synchronisierten Verzeichnissen können Scans und Sicherungen über die gewählten Datei- oder Cloud-Dienste übertragen werden.
- **Lieferscheine und KI:** In 1.0.8 können Sie JSON-Daten lokal importieren. Wenn Sie für einen ausgewählten Scan die KI-Auswertung starten, sendet der Browser die Datei einschließlich Dateinamen an die eingerichtete Adapteradresse. Der Adapter kann lokal oder extern laufen und das Dokument an einen KI-Anbieter wie Google Gemini weitergeben. Auch ein lokaler Adapter kann daher eine Internetverbindung herstellen. Die App akzeptiert HTTP und HTTPS. Bei HTTP ist die Übertragung zum Adapter unverschlüsselt. Wenn Sie Inhalte selbst in einen externen KI-Dienst kopieren, erhält dieser die eingefügten Daten.

## Deinstallation und Löschung

Die EXE-Deinstallation lässt den Datenordner standardmäßig bestehen. Auch bei einer ausdrücklich gewählten Datenlöschung bleiben die getrennten Installer-Sicherungen erhalten. Für eine vollständige Entfernung gehen Sie für jedes betroffene Windows-Profil wie folgt vor.

1. Beenden Sie Ersatzteillager und die zugehörigen Dienste. Deinstallieren Sie die EXE, falls Sie die Anwendung nicht mehr benötigen.
2. Löschen Sie den oben genannten Datenordner und separat die Installer-Sicherungen, soweit Sie die Daten nicht mehr benötigen. Prüfen Sie auch eigene Sicherungsorte, Downloads, Exporte, ursprüngliche Scans, Netzlaufwerke und synchronisierte Kopien.
3. Löschen Sie auf allen verwendeten Geräten die Websitedaten der App einschließlich Browser-Speicher und Cache. Entfernen Sie das zu dieser Installation gehörende Stammzertifikat aus dem Windows-Zertifikatsspeicher und von den verbundenen Geräten, wenn es nicht mehr benötigt wird.
4. Eine lokale Löschung entfernt keine bereits an externe Dienste übermittelten Daten. Wenden Sie sich dafür an den Betreiber des Adapters oder den jeweiligen Anbieter.

## Unterschiede in späteren Versionen und im Microsoft Store

**Version 1.1.2 / 1.1.2.0:** Die Einstellungen für den Scan-Ordner liegen auf dem Betreiber-PC. Bei ausgeschalteter KI verarbeitet die App Scans und manuell erfasste Positionen lokal. Der Hintergrunddienst überwacht den eingerichteten Scan-Ordner. Beim bestätigten Wareneingang wird das Original mit Lieferant und Lieferscheinnummer lokal im Belegarchiv gespeichert. Die KI-Auswertung ist standardmäßig ausgeschaltet. Bei manueller Erfassung ist kein KI-Dienst erforderlich. Administratoren können den Sicherungszeitplan ändern.

Wenn ein Administrator die KI-Auswertung aktiviert und einen Anbieter einrichtet, werden neu eingehende PDF- oder Bildscans automatisch zur Auswertung übertragen. Ältere Scans und fehlgeschlagene Auswertungen werden nur nach ausdrücklicher Auswahl gesendet. Je nach Konfiguration erhält Google Gemini, OpenAI oder OpenRouter den Dokumentinhalt und die Anweisungen zur Auswertung über HTTPS. Bei OpenRouter kann auch der ausführende Modellanbieter die Daten verarbeiten. Der API-Schlüssel wird auf dem Betreiber-PC serverseitig verschlüsselt gespeichert und für die Anmeldung beim Dienst verwendet. Für übermittelte Inhalte gelten die Datenschutz- und Aufbewahrungsbedingungen der beteiligten Anbieter.

## Microsoft Store – Sicherungen und Deinstallation

Die Store-Ausgabe 1.1.2.0 speichert Lagerdaten und Konfiguration im Windows-Profil unter `%USERPROFILE%\GeistTechworks\Ersatzteillager-Store`. Neben dem einstellbaren PocketBase-Zeitplan (bei Neueinrichtung täglich um 02:00 Uhr, bis zu 30 automatische Sicherungen) gibt es eigene Start-Sicherungen.

Beim Start nach einem Versionswechsel und beim ersten Start eines Tages, für den noch keine Start-Sicherung vorliegt, sichert die App eine vorhandene Datenbank samt Anhängen und gegebenenfalls dem Einrichtungsstatus. Sie behält die fünf neuesten dieser Kopien unter `%USERPROFILE%\GeistTechworks\Ersatzteillager-Backups\Store`. Bereits die Store-Version 1.0.8.0 sicherte eine vorhandene Datenbank beim ersten Start des Tages.

Bei der normalen Deinstallation des Store-Pakets bleiben dieser Datenordner und die getrennten Start-Sicherungen außerhalb des Paketbereichs erhalten. Für eine vollständige Löschung beenden Sie die Dienste und entfernen Sie nach der Deinstallation beide genannten Ordner im jeweiligen Benutzerprofil. Prüfen Sie auch die oben beschriebenen Browserdaten, Zertifikate, Exporte und weiteren Kopien. Die Übernahme aus einer älteren Store- oder EXE-Installation kopiert Daten. Prüfen Sie daher auch den ursprünglichen Speicherort.

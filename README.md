# Ersatzteillager für Windows

Wo liegt das passende Kugellager und wie viele sind noch da? Suche nach Artikelnummer oder Bezeichnung, scanne den QR-Code am Regal und buche die Entnahme direkt am Artikel.

[Im Microsoft Store öffnen](https://apps.microsoft.com/detail/9NG43QL14B73) · [Windows-Installer und frühere Versionen](https://github.com/geisttechworks/ersatzteillager-releases/releases) · [Datenschutzhinweise](docs/index.md)

[![Kurztrailer ansehen – vom Scan bis zum Wareneingang](docs/1.1.2/preview.png)](https://github.com/geisttechworks/ersatzteillager-releases/releases/download/v1.1.2/Kurztrailer-Mitarbeiter.mp4)

[Video herunterladen · MP4 · 38 Sekunden](https://github.com/geisttechworks/ersatzteillager-releases/releases/download/v1.1.2/Kurztrailer-Mitarbeiter.mp4)

## Bestand und Nachschub

Die Übersicht zeigt, welche Artikel unter dem Mindestbestand liegen. Hinterlege Lagerorte, Lieferanten und Bestelllinks. Bei Teillieferungen bleibt die offene Menge sichtbar. Für Regalfächer und Teile kannst du QR-Etiketten drucken.

![Lagerübersicht mit einer Sicherung unter Mindestbestand](docs/1.1.2/Uebersicht.png)

## Lieferscheine und Belegarchiv ab 1.1.2

Öffne als Administrator einen Scan, ordne die Positionen den Artikeln zu und prüfe die Mengen. Wenn du den Wareneingang bestätigst, archiviert die App das Original automatisch mit Lieferant und Lieferscheinnummer. Das **Belegarchiv** findest du direkt in der Hauptnavigation unter **Historie**.

![Artikel mit Lagerplatz und Lieferschein-Import](docs/1.1.2/Bestand.png)

![Belegarchiv mit Suche und Belegarten](docs/1.1.2/Belegarchiv.png)

## KI-Auswertung und Datenschutz

Die KI-Auswertung ist **standardmäßig aus**. Du kannst Positionen von Hand erfassen. Lagerdaten und Belege bleiben dabei auf dem Windows-PC. Für die mobile Nutzung muss die App auf dem PC laufen. Richte den HTTPS-Zugriff im privaten Netzwerk nach der Anleitung in der App ein.

Aktiviert ein Administrator die KI-Auswertung und richtet einen Anbieter ein, werden neue PDF- und Bildscans automatisch an diesen Anbieter gesendet. Ältere Scans und fehlgeschlagene Auswertungen werden nur nach ausdrücklicher Auswahl übertragen. Prüfe vor dem Einschalten die Datenschutz- und Aufbewahrungsbedingungen des Anbieters.

## Inventur und Buchungen

Wähle einen Lagerort, erfasse die gezählten Mengen und prüfe Abweichungen vor der Freigabe. Die Historie zeigt, wer welchen Bestand wann geändert hat.

![Inventur nach Bereich starten](docs/1.1.2/Inventur.png)

![Buchungshistorie mit Zu- und Abgängen](docs/1.1.2/Historie.png)

Alle Abbildungen zeigen Demodaten aus Version 1.1.2.

## Installation und Updates

Für Windows 10 oder 11 (64 Bit) ist Version 1.1.2.0 im Microsoft Store verfügbar. Installiere und aktualisiere sie dort. Alternativ kannst du die EXE-Ausgabe direkt von GitHub herunterladen.

[Windows-Installer 1.1.2](https://github.com/geisttechworks/ersatzteillager-releases/releases/download/v1.1.2/Ersatzteillager-Setup-1.1.2.exe) · [SHA-256](https://github.com/geisttechworks/ersatzteillager-releases/releases/download/v1.1.2/Ersatzteillager-Setup-1.1.2.exe.sha256) · [Versionshinweise](https://github.com/geisttechworks/ersatzteillager-releases/releases/tag/v1.1.2)

Vergleiche vor dem Start den mit PowerShell Get-FileHash ermittelten SHA-256-Wert mit der Prüfsumme. Starte das Setup nur bei Übereinstimmung und folge der Ersteinrichtung.

Erstelle vor einem Update eine Vollsicherung einschließlich Anhängen. Installiere eine neuere EXE über die vorhandene EXE-Version. Store- und EXE-Ausgabe lassen sich für dasselbe Windows-Konto nicht parallel installieren.

## Lizenz

Die App steht unter der [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0). Kommerzielle Nutzung erfordert eine vorherige schriftliche Genehmigung. Für Drittanbieterkomponenten gelten die jeweiligen Lizenzen in der Installation.

[App-Lizenz](https://github.com/geisttechworks/ersatzteillager-releases/releases/download/v1.1.2/LICENSE.md) · [Drittanbieter](https://github.com/geisttechworks/ersatzteillager-releases/releases/download/v1.1.2/THIRD-PARTY-LICENSES.md) · [PocketBase](https://github.com/geisttechworks/ersatzteillager-releases/releases/download/v1.1.2/PocketBase-LICENSE.txt) · [Caddy](https://github.com/geisttechworks/ersatzteillager-releases/releases/download/v1.1.2/Caddy-LICENSE.txt)

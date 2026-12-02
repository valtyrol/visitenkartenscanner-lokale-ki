# Visitenkartenscanner mit lokaler KI für iPhone

Ein Kurzbefehl für Apple Kurzbefehle: Visitenkarte fotografieren, Felder automatisch erkennen, Kontakt als vCard anlegen. Texterkennung und KI-Auswertung laufen **auf dem iPhone**, geprüft im Flugmodus (siehe [Selbst prüfen](#selbst-prüfen-läuft-die-ki-wirklich-lokal)). Die Kartendaten gehen dafür an keinen Cloud-Dienst. Einzige Ausnahme ist die LinkedIn-Suche: Dabei gehen Name und Firma an LinkedIn (Details unter [Datenfluss](#datenfluss)).

![Visitenkarte wird zum Kontakt: Illustration mit erfundenen Daten](screenshots/vorschau.png)

*Illustration (KI-generiert) mit erfundenen Daten. Sie zeigt den Ablauf von der Karte zur vCard-Vorschau.*

## Was er macht

1. Kamera öffnet sich, du fotografierst die Karte.
2. iOS erkennt den Text auf dem Foto (auf dem Gerät).
3. **Apple Intelligence auf dem Gerät** ordnet den Text in 12 Felder: Vorname, Nachname, Firma, Position, Telefon, Mobil, E-Mail, Web, Straße, PLZ, Ort, Land.
4. Duplikat-Prüfung: Gibt es die E-Mail schon in deinen Kontakten, fragt der Kurzbefehl nach.
5. LinkedIn-Suche nach Name und Firma öffnet sich. Profil-URL kopieren, zurück zum Kurzbefehl, URL bestätigen.
6. Eine vCard entsteht, mit dem Scan-Datum als Notiz.
7. Vorschau: Du prüfst die Daten und legst den Kontakt selbst an.
8. Danach den Kurzbefehl mit der Stopp-Taste beenden (siehe [Bekannte Grenzen](#bekannte-grenzen)).

Die Regeln für die Feldzuordnung (Titel weglassen, Mobilnummern erkennen, Ländervorwahl ergänzen usw.) stehen im Prompt: [docs/prompt.md](docs/prompt.md).

## Datenfluss

| Schritt | Wo die Daten verarbeitet werden |
|---|---|
| Foto und Texterkennung | Auf dem iPhone |
| Feldzuordnung mit KI | Apple Intelligence auf dem Gerät (fest eingestellt) |
| Duplikat-Prüfung | Deine lokalen Kontakte |
| **LinkedIn-Suche** | **Vorname, Nachname und Firma gehen als Suchbegriff an LinkedIn (Microsoft, USA)** |
| vCard und Vorschau | Auf dem iPhone |

Der LinkedIn-Schritt ist der einzige, bei dem Daten das Gerät verlassen. Wer das vermeiden will, löscht im Kurzbefehl die Aktionen von „Text“ (Name und Firma) bis „Variable festlegen“ (LinkedIn) und entfernt die Zeile `URL;TYPE=LinkedIn` aus der vCard.

Hinweis: Visitenkarten enthalten personenbezogene Daten. Für den Umgang mit gescannten Kontakten gelten die üblichen Datenschutzregeln, wie bei jeder anderen Kontaktverwaltung.

## Selbst prüfen: Läuft die KI wirklich lokal?

Geprüft am 29.11.2026 auf einem iPhone 17 mit iOS 26: Im Flugmodus erkennt der Kurzbefehl den Text und ordnet alle Felder zu. Nur die LinkedIn-Suche braucht eine Verbindung.

So prüfst du es bei Bedarf selbst:

1. Flugmodus einschalten, WLAN und Mobilfunk aus.
2. Kurzbefehl starten und eine Visitenkarte fotografieren.
3. Beim LinkedIn-Schritt zurück zum Kurzbefehl wechseln, das Feld leeren und bestätigen. Die Suche lädt ohne Netz nicht.
4. In der Vorschau stehen Name, Firma, Nummern und Adresse in den richtigen Feldern. Die Verarbeitung lief damit auf dem iPhone.

## So übernehmen Sie das LinkedIn-Profil

Der Schritt ist optional. Er ist der einzige, bei dem Daten das iPhone verlassen (siehe [Datenfluss](#datenfluss)). Der Kurzbefehl öffnet die LinkedIn-Suche mit Vorname, Nachname und Firma.

1. Den passenden Treffer antippen.
2. Im Profil auf „…“ tippen, dann auf „Teilen“.
3. „Kopieren“ wählen. Über den App-Umschalter zurück zum Kurzbefehl wechseln. Die Profil-URL steht schon im Feld, bestätigen.

<p>
<img src="screenshots/linkedin-1-treffer.png" width="32%" alt="Schritt 1: Treffer in der LinkedIn-Suche antippen">
<img src="screenshots/linkedin-2-teilen.png" width="32%" alt="Schritt 2: im Profil auf die drei Punkte und dann auf Teilen tippen">
<img src="screenshots/linkedin-3-kopieren.png" width="32%" alt="Schritt 3: Kopieren wählen">
</p>

*Screenshots vom iPhone, persönliche Angaben unkenntlich gemacht.*

Tipp: Der kopierte Link endet oft mit Tracking-Angaben (`?utm_source=…`). Wer sie nicht im Kontakt haben will, löscht im Feld alles ab dem Fragezeichen. Wer kein Profil übernehmen will, lässt das Feld leer.

## Voraussetzungen

* iPhone mit **Apple Intelligence** (nach aktuellem Stand ab iPhone 15 Pro)
* iOS-Version mit der Aktion „Modell verwenden“ in Kurzbefehle (iOS 26 oder neuer)
* Apple Intelligence aktiviert, Sprache Deutsch eingestellt
* Zugriff auf Kamera und Kontakte für Kurzbefehle

Getestet auf: iPhone 17 mit iOS 26. Rückmeldungen zu anderen Geräten sind willkommen.

## Installation

**Variante A: iCloud-Link (empfohlen)**
Auf dem iPhone öffnen und „Kurzbefehl hinzufügen“ tippen:
https://www.icloud.com/shortcuts/f5ec83f7d6ee49618266925902c128fc

**Variante B: Datei**
[`Visitenkartenscanner.shortcut`](Visitenkartenscanner.shortcut) auf das iPhone laden und öffnen. Die Datei ist von Apple signiert. Die Signatur gilt bis Dezember 2027. Danach kommt hier eine neu signierte Version.

Tipp: Den Kurzbefehl auf den Home-Bildschirm legen oder der Aktionstaste zuweisen. Am schnellsten geht es per Sprache: „Hey Siri, Visitenkartenscanner“ startet den Kurzbefehl direkt mit der Kamera. Siri bekommt dabei nur den Befehl, die Kartendaten verarbeitet weiter das Modell auf dem Gerät.

## Bekannte Grenzen

* Erkennt der Kurzbefehl keinen Text, endet er mit einem Hinweis. Für einen neuen Versuch einfach neu starten.
* Die Duplikat-Prüfung läuft nur über die E-Mail. Karten ohne E-Mail werden nicht geprüft.
* Das KI-Modell kann Felder falsch zuordnen. Deshalb immer die Vorschau prüfen.
* Wird beim LinkedIn-Schritt nichts kopiert, schlägt das Feld den bisherigen Inhalt der Zwischenablage vor. Vor dem Bestätigen prüfen oder leeren.
* Ein Semikolon auf der Karte kann die vCard-Felder verschieben (selten).
* Unter iOS 26 endet der Kurzbefehl nach dem Speichern des Kontakts nicht von selbst. In der App Kurzbefehle die Stopp-Taste tippen. Der Kontakt ist dann schon gespeichert, es geht nichts verloren.

## Aufbau des Repos

```
Visitenkartenscanner.shortcut   signierte Kurzbefehl-Datei
docs/prompt.md                  Prompt für Apple Intelligence
screenshots/                    Bilder für dieses README
CHANGELOG.md                    Versionen
```

## Lizenz

MIT, siehe [LICENSE](LICENSE).

Entwickelt von Fritz Fahringer · bereitgestellt von [VALTYROL](https://www.valtyrol.com)

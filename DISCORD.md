# Phock mit Discord

Phock gibt es in zwei Versionen mit derselben Versionsnummer.

| Datei | Discord |
|---|---|
| `Phock-Setup.exe`, `Phock.exe` | Mute und Deafen über Tastenkürzel (siehe unten) |
| `Phock-Discord-Setup.exe` | Direkte Steuerung: Mute, Deafen, Teilnehmerliste mit Lautstärke pro Person |

Warum zwei Versionen: Discord vergibt die Rechte für die direkte Steuerung (rpc, rpc.voice.read, rpc.voice.write) nicht allgemein. Der Freigabeantrag für Phock wurde am 2026-12-16 abgelehnt. Mit einer eigenen Discord-App bist du selbst Besitzer und darfst die Rechte für dein Konto nutzen.

## Download

- Hauptversion: [Phock-Setup.exe](https://github.com/Rhulksack/phock/releases/latest/download/Phock-Setup.exe)
- Zusatzversion mit Discord: [Phock-Discord-Setup.exe](https://github.com/Rhulksack/phock/releases/latest/download/Phock-Discord-Setup.exe)

Die Dateien sind nicht signiert, Windows kann beim ersten Start warnen. Prüfsummen stehen in der [Release-Beschreibung](https://github.com/Rhulksack/phock/releases/latest).

## Einfache Variante: Tastenkürzel (Hauptversion)

1. Im Phock-Editor in der Bibliothek unter "Discord (Tastenkürzel)" die Tasten "Mute (Kürzel)" und "Full Mute (Kürzel)" auf dein Profil ziehen.
2. In Discord: Einstellungen, Tastenbelegungen, Tastenbelegung hinzufügen. Aktion "Mikrofon stummschalten" mit Strg+Umschalt+M, Aktion "Ton ausschalten" (Deafen) mit Strg+Umschalt+D belegen.
3. Damit das Kürzel auch im Spiel wirkt, muss es in Discord als globales Kürzel angelegt sein. Discord fragt dazu unter Umständen nach einer Berechtigung.

Das Kürzel schaltet um. Phock kennt den echten Zustand in Discord nicht, die Taste zeigt ihn also nicht an.

## Direkte Variante: Zusatzversion mit eigener Discord-App

1. `Phock-Discord-Setup.exe` installieren. Sie ersetzt eine vorhandene Phock-Installation, Profile und Einstellungen bleiben.
2. Auf discord.com/developers/applications "New Application" wählen, Namen vergeben.
3. Links auf OAuth2. Unter Redirects `http://localhost` eintragen und speichern.
4. Auf derselben Seite die Client ID kopieren. Bei Client Secret "Reset Secret" wählen und den Wert kopieren.
5. Im Phock-Editor oben auf Discord klicken (die Schritte stehen dort auch in der App), Client-ID und Client-Secret einfügen, "Speichern & verbinden" wählen.
6. In Discord erscheint die Anfrage. "Autorisieren" klicken.
7. Aus der Bibliothek, Abschnitt "Discord", Mute, Teilnehmer und Full Mute auf das Profil ziehen.

Discord muss am PC laufen. Die Webversion von Discord wird nicht unterstützt. Client-Secret und Anmeldung liegen nur lokal unter `%APPDATA%\Phock`. Es darf nur ein Programm gleichzeitig Discords Sprachsteuerung übernehmen.

## Stand der Tests

- Getestet: Die Zusatzversion startet unter Wine und meldet die Discord-Funktion als aktiv. Die Hauptversion lehnt Discord-Aufrufe ab.
- Bestätigt durch den Entwickler: Die direkte Verbindung funktioniert mit der Phock-App für ihn als eingetragenen Tester.
- Nicht getestet: Verbindung mit einer fremden eigenen Discord-App in Version 1.2.0, die Tastenkürzel mit echtem Discord, Installation auf echtem Windows.

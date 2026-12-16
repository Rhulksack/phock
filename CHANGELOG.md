# Änderungsprotokoll

Jede veröffentlichte Version steht hier und als Release auf GitHub. Die Versionsnummer ist in der App (Editor, oben neben dem Namen), im Installer, im Release-Namen und auf der Website dieselbe.

## 1.2.1 (2026-12-17)

- Zusatzversion: Der Discord-Dialog in der App erklärt jetzt Schritt für Schritt, wie man eine eigene Discord-App anlegt und Client-ID und Client-Secret einträgt. Der alte Satz "Eine eigene Discord-App ist nicht nötig" ist entfernt, er stimmte nicht mehr.
- Die Anleitung [DISCORD.md](DISCORD.md) enthält jetzt die Download-Links, die Website einen Download-Link für die Zusatzversion.
- Sonst unverändert gegenüber 1.2.0. Die Hauptversion trägt dieselbe Versionsnummer, der Dialog ist dort ausgeblendet.
- Nicht getestet: Installation auf echtem Windows, Verbindung mit einer fremden eigenen Discord-App.

## 1.2.0 (2026-12-17)

- Aufteilung in zwei Versionen. Die Hauptversion (`Phock-Setup.exe`, `Phock.exe`) enthält die Discord-Anbindung nicht mehr. Die Zusatzversion `Phock-Discord-Setup.exe` enthält sie weiterhin.
- Grund: Discord hat die Freigabe der Scopes rpc, rpc.voice.read und rpc.voice.write für Phock am 2026-12-16 abgelehnt (Ticket 70669057). Ohne diese Freigabe funktioniert die direkte Discord-Steuerung nur für den App-Besitzer und eingetragene Tester.
- Hauptversion: Im Editor gibt es statt der Discord-Tasten die Bibliothekseinträge "Mute (Kürzel)" und "Full Mute (Kürzel)". Sie senden Strg+Umschalt+M beziehungsweise Strg+Umschalt+D. Dasselbe Kürzel trägst du in Discord unter Einstellungen, Tastenbelegungen ein. Ein Button "Discord" in der Kopfleiste und der Aktionstyp "Discord" entfallen. Bereits angelegte Discord-Tasten melden einen Hinweis statt zu schalten.
- Zusatzversion: Die Discord-Dialogtexte sagen jetzt, dass außer Testern eine eigene Discord-App nötig ist. Anleitung: [DISCORD.md](DISCORD.md).
- Beide Versionen tragen dieselbe Versionsnummer und installieren in denselben Ordner. Wer die andere Version installiert, ersetzt die bisherige. Profile und Einstellungen bleiben erhalten.
- Getestet: Beide Builds starten unter Wine, die Hauptversion meldet "discord: false" und lehnt Discord-Aufrufe ab, die Zusatzversion meldet "discord: true". Nicht getestet: Installation und Start auf echtem Windows, Hotkey-Tasten mit echtem Discord, Discord-Anbindung mit fremder eigener Discord-App.

## 1.1.1 (2026-12-16)

- Start: Der Installer legt Phock jetzt als entpackten Ordner ab, statt eine einzelne 220-MB-Datei bei jedem Start erst zu entpacken. Das war der wahrscheinliche Grund für 20 bis 30 Sekunden Startzeit. Unter Wine startet der Server in etwa einer Sekunde; die Zeit auf echtem Windows ist ungemessen.
- Discord: Wird "Client-ID" im Editor geleert, wird auch ein altes gespeichertes Secret verworfen, damit nicht versehentlich der alte Ablauf läuft.
- Discord: Ohne gespeicherten Zugang öffnet die Statusabfrage keine Verbindung zu Discord mehr.
- Discord: Fehlermeldungen nennen jetzt den Schritt (Autorisierung, Token-Austausch oder Anmeldung). Die Schritte mit Zeitstempel stehen in %APPDATA%\Phock\discord.log (keine Tokens).
- Gemeldeter Fehler "Invalid Scope": Ursache nicht belegt. Die Scopes rpc, rpc.voice.read und rpc.voice.write werden von Discord bei der Autorisierung für das Konto des Besitzers angezeigt. Ob der Fehler beim Token-Austausch ohne Secret oder bei der Anmeldung entsteht, zeigt erst die Schrittangabe im neuen Build.
- Die einzelne Programmdatei Phock.exe bleibt als portable Variante, startet aber weiter langsamer, weil sie sich bei jedem Start entpackt.

## 1.1.0 (2026-12-16)

- Discord: Phock bringt seine eigene Discord-App mit. Nutzer müssen keine Client-ID und kein Client-Secret mehr eintragen. Beim Verbinden zeigt Discord die Zustimmungsanfrage, danach gilt sie für diesen Account.
- Der Token-Austausch läuft mit PKCE ohne Client-Secret. Ein Secret ist nicht in der Programmdatei enthalten.
- Eine eigene Discord-App kann weiter im Editor eingetragen werden (optional, unter "Eigene Discord-App verwenden").
- Der Editor zeigt die Version an.
- Bekannte Einschränkung: Die Discord-Scopes rpc, rpc.voice.read und rpc.voice.write sind bei Discord nur für freigegebene Apps offen. Ohne Freigabe funktioniert die Anmeldung nur für den App-Besitzer und bis zu 50 eingetragene Tester. Die Freigabe ist noch nicht beantragt; es gibt keine Zusage von Discord.
- Nicht getestet: echte Windows-Installation dieser Version, Anmeldung mit fremden Accounts, Verhalten ohne aktivierte Option "Public Client" im Discord-Portal.

## 1.0.0 (2026-12)

- Erste veröffentlichte Windows-Version (Installer und einzelne Programmdatei). Nicht signiert, Windows kann beim Start warnen.

Hinweis zu 1.0.0: Die Dateien von 1.0.0 wurden versehentlich durch den Stand 1.1.0 überschrieben, bevor das Release 1.1.0 angelegt war. Die ursprünglichen 1.0.0-Dateien sind nicht mehr vorhanden; das Release 1.0.0 enthält deshalb keine Downloads mehr.

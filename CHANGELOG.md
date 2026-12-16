# Änderungsprotokoll

Jede veröffentlichte Version steht hier und als Release auf GitHub. Die Versionsnummer ist in der App (Editor, oben neben dem Namen), im Installer, im Release-Namen und auf der Website dieselbe.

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

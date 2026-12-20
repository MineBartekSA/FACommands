<div align="center">

<img src="docs/flags/de.svg" height="14" alt="DE"> <b>Deutsch</b> &nbsp;·&nbsp; <img src="docs/flags/gb.svg" height="14" alt="GB"> <a href="CHANGELOG.md">English</a>

# Änderungen

**Alle Neuerungen in FACommands, die neueste Version zuerst.**

[Download](../../releases/latest) · [README](README.md)

</div>

## 1.9.1

- Fehlende Version im NuGet-Paket korrigieren

## 1.9.0

- Plugin auf .NET 9 portiert
- Auf TShock 6.2.1 aktualisiert (Terraria 1.4.5.8)
- Cooldowns werden je Spieler mit monotoner Zeit gemessen, Änderungen der Systemuhr verlängern sie nicht mehr
- Befehle werden nur einmal registriert und beim Entladen des Plugins sauber wieder entfernt

## 1.8.0

- Auf .NET 6 portiert
- Auf TShock 5.1.3 aktualisiert
- README mit allen Befehlen und Rechten ergänzt

## 1.7.1

- Spielersuche (`FindPlayer`) repariert
- Fehlende NPCs bei `/npcr` ergänzt
- Fehlermeldung, wenn das Neuladen der Konfiguration fehlschlägt
- `/binfo` erkennt fehlende Parameter jetzt korrekt

## 1.7.0

- Auf TShock 4.4.0 aktualisiert
- Mitgelieferte Bibliotheken aus dem Repo entfernt

## 1.6.0

- Plugin komplett neu geschrieben
- Neue Konfigurationsdatei `FACommands.json`, neu ladbar mit `/facreload`

## 1.5.0

- `/slay` repariert
- Diverse Fehlerbehebungen

## 1.4.0

- Neuer Befehl `/diceroll`
- An die neue TShock-API angepasst

## 1.0.0

- Erste Version

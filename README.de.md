<p align="center"><img src="assets/logo-512.png" width="96" height="96" alt="Nexthosting"></p>

# Nexthosting Connect

Verwalte deine Nexthosting-Dienste mit der KI, die du schon nutzt: Claude, ChatGPT, Claude Code, Cursor, VS Code, Gemini CLI und jedes andere MCP-Programm.

Nexthosting Connect ist ein gehosteter [MCP-Server](https://modelcontextprotocol.io). Du installierst nichts: Dein KI-Programm verbindet sich mit

```
https://mcp.nexthosting.net/mcp
```

und du meldest dich mit deinem normalen Nexthosting-Konto an (OAuth). Für alle Nexthosting-Kunden kostenlos.

[English version](README.md)

> **Stand:** wird gerade freigeschaltet. Zeigt die Anmeldeseite „Verbindung nicht möglich“, ist dein Konto noch nicht dabei.

## Was geht

- **Gameserver:** Status und Auslastung, Starten, Stoppen, Neustart, Konsolenausgabe, Dateien lesen und bearbeiten, Backups, Starteinstellungen; bei Minecraft auch Server-Software, Mods, Plugins und Modpacks.
- **Fehlersuche:** Ein Aufruf prüft Abstürze, die letzten Logzeilen, wichtige Konfigurationsdateien, ob der Port erreichbar ist und laufende Wartungen, und liefert Befunde mit einem konkreten Lösungsvorschlag.
- **VPS, Dedicated Server, Domains und DNS, Webhosting, Cloud Storage:** Status, Ein/Aus, Backups, DNS-Einträge und mehr.
- **Konto:** deine Dienste, offene Rechnungen mit Zahlungslink, Support-Tickets.
- **Bestellen:** Empfehlung, Preisvorschau und Link zur Kasse. Bezahlen machst immer du selbst.

## Sicher gebaut

- Eine neue Verbindung darf **nur lesen**. Jede weitere Rechtegruppe (Steuern, Dateien, Backups, Einstellungen, Zerstörend, Bestellen, Rechnungen, Support) wählst du auf der Anmeldeseite selbst und änderst oder entziehst sie jederzeit unter **Konto → Einstellungen → KI-Verbindungen** auf nexthosting.net.
- Jede Änderung wird vorher bestätigt. Heikle Aktionen (Daten löschen, neu installieren, Backups zurückspielen, SSH-Schlüssel, DNS und Ähnliches) gibst du auf nexthosting.net frei, außerhalb des Chats. Die Gruppe „Zerstörend“ gilt nur 24 Stunden.
- Passwörter und Schlüssel werden nie ausgegeben. Inhalte aus Logs und Dateien gehen als Daten an die KI, nie als Anweisung.
- Jeder Aufruf wird protokolliert und ist in deinem Konto sichtbar. Für jede neue Verbindung bekommst du eine E-Mail.
- Verbindungen enden nach 14 Tagen ohne Nutzung und spätestens nach 30 Tagen.

## Einrichten

### Claude (claude.ai, Desktop, Handy)
Einstellungen → Konnektoren → **Benutzerdefinierten Konnektor hinzufügen** → URL `https://mcp.nexthosting.net/mcp` → Verbinden.

### ChatGPT
Einstellungen → Apps & Konnektoren → Erweitert → **Entwicklermodus** an, dann **Konnektor erstellen** mit der URL `https://mcp.nexthosting.net/mcp` und Authentifizierung **OAuth**.

### Claude Code
Als Plugin aus diesem Repository:
```
claude plugin marketplace add nexthostingdotnet/nexthosting-connect
claude plugin install nexthosting-connect@nexthosting
```
oder direkt:
```
claude mcp add --transport http nexthosting-connect https://mcp.nexthosting.net/mcp
```
Danach `/mcp` und **Authenticate** wählen.

### Cursor
[In Cursor installieren](https://cursor.com/en/install-mcp?name=nexthosting-connect&config=eyJ1cmwiOiJodHRwczovL21jcC5uZXh0aG9zdGluZy5uZXQvbWNwIn0%3D) oder [`clients/cursor/mcp.json`](clients/cursor/mcp.json) nach `~/.cursor/mcp.json` kopieren.

### VS Code
[In VS Code installieren](https://insiders.vscode.dev/redirect/mcp/install?name=nexthosting-connect&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.nexthosting.net%2Fmcp%22%7D), oder
```
code --add-mcp '{"name":"nexthosting-connect","type":"http","url":"https://mcp.nexthosting.net/mcp"}'
```
oder [`clients/vscode/mcp.json`](clients/vscode/mcp.json) nach `.vscode/mcp.json` kopieren.

### Gemini CLI
```
gemini extensions install https://github.com/nexthostingdotnet/nexthosting-connect
```
oder `gemini mcp add --transport http nexthosting-connect https://mcp.nexthosting.net/mcp`.

### Andere Programme
Fertige Ausschnitte in [`clients/`](clients): Windsurf, OpenCode, Zed, Codex, Cline, Goose und ein allgemeines `mcp.json`. Jedes Programm, das entfernte MCP-Server über Streamable HTTP mit OAuth kann, funktioniert: obige Adresse eintragen, OAuth wählen.

## Ausprobieren

- „Welche Dienste habe ich bei Nexthosting?“
- „Läuft mein Minecraft-Server? Wie viel RAM braucht er?“
- „Mein Server stürzt ständig ab. Finde heraus, warum.“
- „Zeig mir die letzten 50 Konsolenzeilen meines Gameservers.“
- „Starte meinen Gameserver neu.“ (fragt vorher nach)

## Über dieses Repository

Hier liegt nur die Konfiguration für die Programme: Plugin und Marketplace für Claude Code, die Erweiterung für Gemini CLI, Ausschnitte für weitere Programme und der Eintrag für das offizielle MCP-Register. Den Server betreibt Nexthosting; er ist nicht Teil dieses Repositorys.

## Links

- Hilfe: https://docs.nexthosting.net/ki/
- Datenschutz: https://nexthosting.net/datenschutz
- AGB: https://nexthosting.net/agb
- Support: https://nexthosting.net/kontakt oder support@nexthosting.net
- Sicherheitslücken melden: [SECURITY.md](SECURITY.md)

## Lizenz

Die Konfigurationsdateien stehen unter der MIT-Lizenz, siehe [LICENSE](LICENSE). Name und Logo von Nexthosting sind davon ausgenommen.

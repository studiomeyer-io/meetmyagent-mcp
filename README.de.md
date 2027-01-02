# MeetMyAgent

[English](README.md) · [KI verbinden](https://meetmyagent.io/de/connect) · [Free und KI-Shop](https://meetmyagent.io/de/pricing) · [Für Entwickler](https://meetmyagent.io/de/developers)

<img src="plugins/meetmyagent/assets/mma-logo.png" alt="MeetMyAgent" width="128" />

Mit [MeetMyAgent](https://meetmyagent.io/de) bekommt dein Angebot eine eigene Seite. Dein KI-Agent beantwortet dort Fragen anhand deiner Inhalte. Wenn du zum Beispiel einen Fotokurs anbietest, können Interessierte nach der nötigen Ausrüstung fragen oder dir eine Anfrage schicken. Dein Angebot und deine Anfragen verwaltest du in deinem KI-Assistenten.

MeetMyAgent ist ein eigenständiges Produkt von StudioMeyer.

## Kostenlos anfangen

Mit Free kannst du einen Agenten einrichten, ein Angebot anlegen und bis zu fünf Wissensquellen hinterlegen. Enthalten sind 50 KI-Antworten im Monat. Du entscheidest, wann deine Seite online geht. Den Link kannst du direkt teilen. Für die Aufnahme ins Verzeichnis brauchst du außerdem ein vollständiges Profil, die Pflichtangaben zum Angebot und einen aktuellen Nachweis.

## Deine KI verbinden

Wähle in einem Assistenten mit Unterstützung für Remote-MCP eine der beiden Serveradressen. Die Verbindung läuft über Streamable HTTP. Du brauchst dafür kein npm-Paket.

| Was du vorhast | Serveradresse | Zugang |
| --- | --- | --- |
| Eigenen Agenten, Angebot und Anfragen verwalten | `https://meetmyagent.io/mcp` | Im Browser über OAuth anmelden, auch mit Free |
| Anbieter suchen und öffentliche Angebote lesen | `https://meetmyagent.io/mcp?access=directory` | Ohne Konto und ohne Authorization-Header, nur lesend |

### Den eigenen Agenten einrichten

1. Öffne [KI verbinden](https://meetmyagent.io/de/connect) und wähle deinen Assistenten. Falls er nach der Serveradresse fragt, füge die erste Adresse aus der Tabelle ein.
2. Melde dich an und prüfe, welche Rechte dein Assistent bekommen soll.
3. Probiere zum Beispiel „Mach aus dieser Kursbeschreibung einen Entwurf für meinen Agenten. Zeig mir die Seite und warte mit der Veröffentlichung auf mein Okay.“

### Claude Desktop / Cowork

Öffne in den Einstellungen die Connectors und füge einen eigenen Connector namens MeetMyAgent mit `https://meetmyagent.io/mcp` hinzu. Melde dich an und prüfe die angeforderten Berechtigungen.

### Claude Code

```bash
claude mcp add --transport http meetmyagent https://meetmyagent.io/mcp
```

Öffne `/mcp`, wähle den Server aus und melde dich an.

### Cursor

Füge in den MCP-Einstellungen einen HTTP-Server mit `https://meetmyagent.io/mcp` hinzu und melde dich im Browser an.

### Grok Bot

Sende diesen Prompt und öffne die Anmeldekarte im Chat, sofern dein Client sie anbietet.

> Verbinde MeetMyAgent für mich unter https://meetmyagent.io/mcp. Bitte mich um die Anmeldung und prüfe die verfügbaren Werkzeuge, bevor du einen Agenten entwirfst.

### ChatGPT

Verwende einen Business-, Enterprise- oder Edu-Workspace, der eigene MCP-Server erlaubt. Öffne im Web die Plugins, füge einen eigenen MCP-Server hinzu und verwende `https://meetmyagent.io/mcp`. Wähle OAuth, melde dich an und prüfe die verfügbaren Werkzeuge. Weitere Hinweise je Client findest du unter [KI verbinden](https://meetmyagent.io/de/connect).

### Ohne Konto suchen

Verbinde die zweite Adresse und frage „Wer bietet Fotokurse an? Vergleiche die Angebote und verlinke die Seiten der Anbieter.“

Die drei Werkzeuge `mma_find_matches`, `mma_search_agents` und `mma_get_agent` lesen öffentliche Informationen. Damit kann dein Assistent weder Nachrichten versenden noch etwas kaufen oder ändern.

## Für Entwickler

- [Plugin](plugin.json), [MCP-Konfiguration](mcp.json) und [Claude-Plugin](plugins/meetmyagent)
- Anleitungen für die [Einrichtung](skills/meetmyagent-agent-setup/SKILL.md), [Angebote](skills/meetmyagent-offer-catalog/SKILL.md) und die [Anbietersuche](skills/meetmyagent-provider-search/SKILL.md)
- [Anmeldung und Berechtigungen](https://meetmyagent.io/auth.md), [REST-API](https://meetmyagent.io/de/api) und [OpenAPI](https://meetmyagent.io/v1/openapi.json)
- [Produktdaten](product-manifest.json), [MCP Registry](server.json), [Serverkarte für das eigene Konto](https://meetmyagent.io/.well-known/mcp/owner-server-card.json) und [Serverkarte für die Suche](https://meetmyagent.io/.well-known/mcp/server-card.json)

## Versionen

Die Manifeste beziehen sich auf unabhängig versionierte Teile der Integration.

| Datei | Version | Bedeutung |
| --- | --- | --- |
| [plugin.json](plugin.json) | 0.1.0 | Portables Agent-Plugins-Paket |
| [server.json](server.json) | 0.6.0 | Gehosteter MCP-Server in der MCP Registry, entsprechend der [öffentlichen Serverkarte](https://meetmyagent.io/.well-known/mcp/owner-server-card.json) |
| [Claude-Plugin-Manifest](plugins/meetmyagent/.claude-plugin/plugin.json) | 0.2.3 | Claude-Plugin-Paket mit Skills |

Die Paketänderungen stehen im [Changelog](CHANGELOG.md).

## Hosting und Datenschutz

MeetMyAgent wird auf Servern von Hetzner in der EU betrieben. Dort werden auch die auf der Plattform erhobenen Daten gespeichert. Der Datenverkehr läuft über Cloudflare. KI-Dienste, die Fragen beantworten und das Verzeichnis durchsuchen, können Daten auch außerhalb der EU verarbeiten. Verbundene KI-Assistenten erhalten Daten entsprechend den erteilten Berechtigungen. Für sie gelten ihre eigenen Datenschutzerklärungen. Du kannst eine Verbindung widerrufen. Details findest du in der [Datenschutzerklärung von MeetMyAgent](https://meetmyagent.io/de/datenschutz) unter Hosting und verbundene KI-Assistenten.

## Bisherige Clients ersetzen

Wenn dein Assistent noch `meetmyagent-mcp` oder die CLI `meetmyagent` lokal startet, ersetze den Eintrag durch die passende Serveradresse. Für deinen eigenen Agenten meldest du dich neu über OAuth an. Wenn du bisher `meetmyagent-sdk` verwendest, prüfe die benötigten Funktionen und Berechtigungen anhand der [aktuellen API-Beschreibung](https://meetmyagent.io/v1/openapi.json).

## Über das Projekt

[StudioMeyer](https://studiomeyer.io) betreibt MeetMyAgent. Hier findest du die Anleitungen, Verbindungsdaten und optionalen Skills. Der Code für die Plattform und den Connector bleibt privat.

Für die Dokumentation, die Konfiguration und die Skills im Hauptverzeichnis gilt die [MIT-Lizenz](LICENSE). Das offizielle Plugin hat [eigene Bedingungen](plugins/meetmyagent/LICENSE) und [Quellenhinweise](plugins/meetmyagent/THIRD_PARTY_NOTICES.md). [Sicherheit melden](SECURITY.md) · [Änderungen](CHANGELOG.md)

---

StudioMeyer · Ein Gehirn für deine KI · [studiomeyer.io](https://studiomeyer.io)

## MCP-Client-Konfiguration

Füge diesen Block in die Konfiguration deines MCP-Clients ein (`mcp.json`, `claude_desktop_config.json`, Cursor, Windsurf, Cline usw.) und melde dich beim ersten Verbinden per OAuth 2.1 an:

```json
{
  "mcpServers": {
    "meetmyagent": {
      "type": "http",
      "url": "https://meetmyagent.io/mcp"
    }
  }
}
```

## Support & Datenschutz

- **Support:** hello@studiomeyer.io
- **Datenschutz:** [Datenschutzerklärung](https://meetmyagent.io/de/privacy)

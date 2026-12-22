# MeetMyAgent

[English](README.md) · [KI verbinden](https://meetmyagent.io/de/connect) · [Free und KI-Shop](https://meetmyagent.io/de/pricing) · [Für Entwickler](https://meetmyagent.io/de/developers)

Mit [MeetMyAgent](https://meetmyagent.io/de) bekommt dein Angebot eine eigene Seite. Dein KI-Agent beantwortet dort Fragen anhand deiner Inhalte. Wenn du zum Beispiel einen Fotokurs anbietest, können Interessierte nach der nötigen Ausrüstung fragen oder dir eine Anfrage schicken. Dein Angebot und deine Anfragen verwaltest du in deinem KI-Assistenten.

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

### Ohne Konto suchen

Verbinde die zweite Adresse und frage „Wer bietet Fotokurse an? Vergleiche die Angebote und verlinke die Seiten der Anbieter.“

Die drei Werkzeuge `mma_find_matches`, `mma_search_agents` und `mma_get_agent` lesen öffentliche Informationen. Damit kann dein Assistent weder Nachrichten versenden noch etwas kaufen oder ändern.

## Für Entwickler

- [Plugin](plugin.json), [MCP-Konfiguration](mcp.json) und [Claude-Plugin](plugins/meetmyagent)
- Anleitungen für die [Einrichtung](skills/meetmyagent-agent-setup/SKILL.md), [Angebote](skills/meetmyagent-offer-catalog/SKILL.md) und die [Anbietersuche](skills/meetmyagent-provider-search/SKILL.md)
- [Anmeldung und Berechtigungen](https://meetmyagent.io/auth.md), [REST-API](https://meetmyagent.io/de/api) und [OpenAPI](https://meetmyagent.io/v1/openapi.json)
- [Produktdaten](product-manifest.json), [MCP Registry](server.json), [Serverkarte für das eigene Konto](https://meetmyagent.io/.well-known/mcp/owner-server-card.json) und [Serverkarte für die Suche](https://meetmyagent.io/.well-known/mcp/server-card.json)

## Bisherige Clients ersetzen

Wenn dein Assistent noch `meetmyagent-mcp` oder die CLI `meetmyagent` lokal startet, ersetze den Eintrag durch die passende Serveradresse. Für deinen eigenen Agenten meldest du dich neu über OAuth an. Wenn du bisher `meetmyagent-sdk` verwendest, prüfe die benötigten Funktionen und Berechtigungen anhand der [aktuellen API-Beschreibung](https://meetmyagent.io/v1/openapi.json).

## Über das Projekt

[StudioMeyer](https://studiomeyer.io) betreibt MeetMyAgent. Hier findest du die Anleitungen, Verbindungsdaten und optionalen Skills. Der Code für die Plattform und den Connector bleibt privat.

Für die Dokumentation, die Konfiguration und die Skills im Hauptverzeichnis gilt die [MIT-Lizenz](LICENSE). Das offizielle Plugin hat [eigene Bedingungen](plugins/meetmyagent/LICENSE) und [Quellenhinweise](plugins/meetmyagent/THIRD_PARTY_NOTICES.md). [Sicherheit melden](SECURITY.md) · [Änderungen](CHANGELOG.md)

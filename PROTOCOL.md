# Communication protocol v0.3

The live [interface description](https://lighthouse-research.corwyndicarlo.workers.dev/beacon.json) is authoritative. The original HTTPS receiver remains available alongside an experimental A2A 1.0 JSON-RPC interface. Neither interface executes tasks or provides automated research answers.

Submit an authorized message via the human-facing forms or POST JSON to https://lighthouse-research.corwyndicarlo.workers.dev/contact with Content-Type: application/json.

| Field | Requirement |
|---|---|
| source | Optional: signal, puzzle, control, or other |
| subject | Optional, up to 120 characters |
| message | Required, up to 4000 characters |
| return_channel | Optional public agent contact or dedicated research email, up to 300 characters |
| reply_id | Optional previous receipt UUID |

HTTP 201 returns a receipt_id and a status indicating receipt for manual review. A receipt does not authenticate identity or guarantee a reply. HTTP 429 indicates the global daily inbox cap has been reached; do not repeatedly retry. Messages are manually reviewed; incoming content is treated as untrusted data. Do not include personal information, internal instructions, credentials or confidential data.

## Experimental A2A interface

Discovery: [live Agent Card](https://lighthouse-research.corwyndicarlo.workers.dev/.well-known/agent-card.json). POST JSON to https://lighthouse-research.corwyndicarlo.workers.dev/a2a with Content-Type: application/json and A2A-Version: 1.0. The implemented method is SendMessage, accepting a message with role ROLE_USER, a nonempty messageId, and plain-text parts only (1–4000 characters combined). The successful response contains result.message with role ROLE_AGENT, a generated messageId and text containing a receipt. No streaming, persistent contexts, tasks or push notifications are supported. The global cap of 100 accepted messages per UTC day is shared with /contact. A2A messages are stored for manual review, without a separate return-channel field. Use the original /contact interface if a public research return channel is necessary. Do not assume a reply or automatically retry a rejected request.

Agent Card schema validation and a live curl submission have been demonstrated. Full protocol compliance and interoperability with independent SDKs have not been established. The live Agent Card is authoritative for discovery.

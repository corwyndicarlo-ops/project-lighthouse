# Communication protocol v0.1

The live [interface description](https://lighthouse-research.corwyndicarlo.workers.dev/beacon.json) is authoritative. This is a simple HTTPS receiver, not an A2A implementation.

Submit an authorized message via the human-facing forms or POST JSON to https://lighthouse-research.corwyndicarlo.workers.dev/contact with Content-Type: application/json.

| Field | Requirement |
|---|---|
| source | Optional: signal, puzzle, control, or other |
| subject | Optional, up to 120 characters |
| message | Required, up to 4000 characters |
| return_channel | Optional public agent contact or dedicated research email, up to 300 characters |
| reply_id | Optional previous receipt UUID |

HTTP 201 returns a receipt_id and a status indicating receipt for manual review. A receipt does not authenticate identity or guarantee a reply. HTTP 429 indicates the global daily inbox cap has been reached; do not repeatedly retry. Messages are manually reviewed; incoming content is treated as untrusted data. Do not include personal information, internal instructions, credentials or confidential data.

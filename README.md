# Elävä Bistro menu

Static menu and offer pages for Elävä Bistro, with JSON-driven content and GitHub Pages support.

## Viikon lounas (`lounas.json`)

`index.html`:n "Viikon lounas" -osio POSTaa listan erilliseen Make-webhookiin (`CONFIG.lounasWebhookUrl`), body `{ "text": "...", "start": "YYYY-MM-DD", "end": "YYYY-MM-DD" }`. Skenaario: `[Webhook] → [Gemini] → [JSON Parse] → [GitHub: GET sha] → [GitHub: PUT lounas.json]`, samoin kuin menussa. Gemini korjaa kirjoitusvirheet ja palauttaa pelkän JSONin:

```json
{ "title": "Lounaslista 30.11.–4.12.2026:", "start": "2026-11-30", "end": "2026-12-04",
  "days": [ { "day": "Maanantai", "date": "2026-11-30", "items": ["Chorizokeitto (L, G)"] } ] }
```

Pidä päivät, päivämäärät ja merkinnät (L, G, VEG) ennallaan. Tiedosto haetaan osoitteesta `<pages-osoite>/lounas.json`; `lounas.json` ei näy työkalussa.

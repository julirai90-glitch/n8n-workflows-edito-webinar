# n8n Workflow-Templates – Edito Webinar

Hier findest du die n8n-Workflows aus dem Webinar als importierbare JSON-Dateien.

## Workflows

| Datei | Was macht er? |
|-------|--------------|
| `01_gerichtsmonitor_TEMPLATE.json` | Liest täglich neue Gerichtsentscheide per RSS, fasst sie mit KI zusammen und schickt eine E-Mail |
| `02_emailtransformer_TEMPLATE.json` | Empfängt E-Mails mit PDF/Word-Anhang, wandelt sie per KI in einen Artikel um und speichert ihn in Google Docs |
| `03_veranstaltungsemail_TEMPLATE.json` | Holt täglich Events aus einer API und schickt eine formatierte HTML-E-Mail |
| `04_audionotizen_TEMPLATE.json` | Empfängt Sprachnachrichten via Telegram, transkribiert sie mit Whisper und speichert sie in Google Docs |
| `05_livetranskription_TEMPLATE.json` | Transkribiert Audio (Telegram oder Browser-Webhook), korrigiert per KI und speichert in Google Docs + Google Sheets |

---

## Import in n8n

### Schritt 1: Workflow importieren
1. In n8n oben rechts auf **+** (New workflow) klicken
2. Dann: **⋮ → Import from file**
3. JSON-Datei auswählen
4. Workflow wird geöffnet

### Schritt 2: Credentials verbinden
Alle Nodes mit einem roten Ausrufezeichen brauchen deine eigenen Zugangsdaten.

Klick auf den Node → **Credentials** → eigene Verbindung auswählen oder neu erstellen.

Typische Credentials je nach Workflow:
- **Gmail** – Gmail OAuth2
- **OpenAI** – OpenAI API Key
- **Google Docs / Google Sheets** – Google OAuth2 oder Service Account
- **Telegram** – Telegram Bot Token

### Schritt 3: Platzhalter ersetzen
Suche in den Nodes nach Feldern mit `DEINE_...` und ersetze sie:

| Platzhalter | Ersetzen durch |
|-------------|---------------|
| `DEINE-EMAIL@example.com` | Deine E-Mail-Adresse |
| `KOLLEGE1@example.com` etc. | E-Mails weiterer Empfänger (optional) |
| `DEINE_GOOGLE_DOC_ID` | ID deines Google Docs (aus der URL) |
| `DEINE_GOOGLE_SHEET_ID` | ID deines Google Sheets (aus der URL) |
| `DEINE_OPENAI_ASSISTANT_ID` | ID deines OpenAI Assistants (falls vorhanden) |
| `DEIN_PIN` | Eigener PIN für den Webhook-Zugang |
| `*@DEINE-ORGANISATION.ch` | E-Mail-Domain deiner Organisation |

**Google Doc/Sheet-ID findest du in der URL:**
```
https://docs.google.com/document/d/[HIER_STEHT_DIE_ID]/edit
```

### Schritt 4: Testen
- Workflow mit **Test workflow** (Play-Button) manuell ausführen
- Erst aktivieren (Toggle oben rechts), wenn der Test erfolgreich war

---

## Voraussetzungen

- **n8n** (self-hosted oder n8n Cloud): [n8n.io](https://n8n.io)
- **OpenAI API Key** für die KI-Schritte (Whisper, GPT): [platform.openai.com](https://platform.openai.com)
- Je nach Workflow: Gmail, Google Docs/Sheets, Telegram Bot

---

*Workflows aus dem Edito Webinar von [Julian Reich](https://julianreich.ch)*

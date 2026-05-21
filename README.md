# felai.se — SMS-verifiering för utvecklare

API som verifierar att ett telefonnummer ägs av en faktisk person genom att
låta hen skicka en kort kod via SMS. Backed av [46elks](https://46elks.com)
för in/utgående SMS. Hostad på [felai.se](https://felai.se).

```
Användarflöde:
   1. Din app POST /api/verify { name, phone }       (server-to-server)
   2. Vi returnerar { id, code: "AB7C2", sms_number }
   3. Du visar koden + numret för slutanvändaren
   4. Användaren SMS:ar "AB7C2" till sms_number
   5. Vi pingar ditt callback_url med { id, status: "verified" }
      eller appen pollar GET /api/verify/{id}
```

## API

| Endpoint | Method | Beskrivning |
|---|---|---|
| `POST /api/verify` | Bearer auth | Skapa ny verifiering. Body: `{name, phone?, callback_url?}` |
| `GET /api/verify/{id}` | – | Hämta status (`pending` / `verified` / `expired`) |
| `GET /api/lookup/{phone}` | Bearer auth | Slå upp tidigare verifierat namn för ett nummer |
| `POST /sms/incoming` | 46elks webhook | Tar emot inkommande SMS från 46elks |

### Exempel

```bash
# Starta en verifiering
curl -X POST https://felai.se/api/verify \
     -H 'Authorization: Bearer DIN_API_NYCKEL' \
     -H 'Content-Type: application/json' \
     -d '{"name":"Anna","phone":"+46701234567","callback_url":"https://din-app.se/cb"}'

# {"id":"abc123","status":"pending","verify_url":"https://felai.se/verify/abc123",
#  "code":"AB7C2","sms_number":"+46..."}

# Polla status
curl https://felai.se/api/verify/abc123
# {"id":"abc123","status":"verified","name":"Anna","phone":"+46701234567",...}
```

## Stack

- **Backend:** Python 3.10+ / Flask / SQLite
- **SMS:** [46elks](https://46elks.com) (in- och utgående)
- **QR-koder:** `qrcode` (för verify-URL)
- **Process:** Gunicorn under systemd, nginx framför

## Konfiguration

Kopiera `.env.example` till `.env` och fyll i:

```bash
ELKS_USERNAME=u0...           # 46elks API username
ELKS_PASSWORD=...             # 46elks API password
ELKS_NUMBER=+46...            # 46elks-nummer som tar emot SMS
VERIFY_SECRET=$(openssl rand -hex 32)   # API-bearer för demo
SESSION_SECRET=$(openssl rand -hex 32)  # Flask session signing
BASE_URL=https://din-domän.se
```

Båda secrets är **obligatoriska** — appen vägrar starta utan dem.

## Köra lokalt

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
export $(cat .env | xargs)
python app.py    # eller: gunicorn -w 2 -b 127.0.0.1:8000 app:app
```

## Deployment

På servern:

```ini
# /etc/systemd/system/felai-verify.service
[Service]
WorkingDirectory=/var/www/felai-verify
EnvironmentFile=/var/www/felai-verify/.env
ExecStart=/var/www/felai-verify/venv/bin/gunicorn -w 2 -b 127.0.0.1:8100 app:app
```

Och 46elks-konfig — peka det inkommande SMS-numret mot
`https://felai.se/sms/incoming`.

## Repo-layout

```
felai-verify/
├── app.py          # Flask routes
├── config.py       # env-config + konstanter
├── database.py     # SQLite-schema och queries
├── static/         # CSS, JS, fonts
├── templates/      # Jinja-vyer (signup, login, account, demo, docs)
└── requirements.txt
```

## License

MIT.

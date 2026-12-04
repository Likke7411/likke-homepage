# likke-homepage

Website **likke.de** (LIKKE). Getrennt vom LIKKE Studio (Repo `likke-studio`).

## Aufbau

- `website/`: alles, was auf likke.de liegt (derzeit Coming-soon-Seite: Startseite, Impressum, Datenschutz, lokale Schriften IBM Plex Sans, `robots.txt` mit noindex).
- `.github/workflows/website-strato.yml`: automatischer Upload zu Strato.

## Automatischer Upload

Sobald eine Änderung an `website/` auf `main` landet, lädt GitHub sie per SFTP zu Strato hoch.
Es wird nur hochgeladen und überschrieben, auf dem Server wird nichts gelöscht.
Manuell starten: Reiter **Actions** → „Website zu Strato“ → **Run workflow**.

Zugangsdaten nur als Repository-Secrets (Settings → Secrets and variables → Actions):
`SFTP_SERVER`, `SFTP_USER`, `SFTP_PASSWORD`. Nie in Dateien oder Chats.

# Event Reminders – Prototype

Clickable, bilingual (Thai / English) prototype of the Event Reminders tool. One static file, no build step, runs entirely in the browser on **sample data**. It makes **no API or network calls** (only the optional Google Font).

**Pages inside `index.html`:** Home (role picker) · User Manual · Dashboard (filter by Advisor / Executive / MD, run job, audit log).
Light and dark-blue themes follow your device setting.

## Run locally
Open `index.html` in a browser, or:
```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Publish on GitHub Pages
1. Create a new repository and push these files to `main`.
2. In the repo go to **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. The included workflow deploys automatically. Your site will be at `https://<user>.github.io/<repo>/`.

## Notes
- Sample reminders live in the `MOCK_REM` / `MOCK_AUD` arrays inside `index.html`. The `call()` function reads them directly; there is no `fetch`.
  "Run job" marks unsent sample reminders as sent and adds an audit entry, all in memory (a page reload resets it).
- Role permissions are simulated: Run job needs `backend_dev`, Audit log needs `it_audit`.
- Backend service: see the companion `event-reminders` repository (FastAPI).

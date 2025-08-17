# Render Blueprint — Qenani Client DB

Kjo paketë ka dy mënyra deploy-i në Render:
1) **Blueprint pa Docker** (më i thjeshtë) → `render.yaml`
2) **Blueprint me Docker** (opsional) → `render.docker.yaml` + `Dockerfile`

## 0) Sigurohu për `app.py`
Në krye të `app.py`, vendos këtë rresht për DB:
```python
DB_PATH = os.environ.get("CLIENTS_DB_PATH", os.path.join(BASE_DIR, "clients.db"))
```
Kjo e bën DB-në të ruhet te disku persistent i Render: `/var/data/clients.db`.

## 1) Përgatit repo-n në GitHub
Struktura minimale:
```
.
├─ app.py
├─ requirements.txt
├─ static/
│   ├─ index.html
│   ├─ app.js
│   └─ styles.css
├─ data/
│   └─ seed.xlsx        (opsional, për importin e parë)
└─ render.yaml          (OSE përdor 'render.docker.yaml' + 'Dockerfile')
```

## 2A) Deploy me **render.yaml** (pa Docker)
- Shto skedarin `render.yaml` në rrënjë të repo-s.
- Shko te **Render → New → Blueprint** → zgjidh repo-n → **Apply**.
- Render do krijojë:
  - Web Service me Python, 
  - Disk 1GB te `/var/data`,
  - Env var `CLIENTS_DB_PATH=/var/data/clients.db`,
  - Nisjen me `uvicorn app:app`.
- URL publike krijohet automatikisht.

## 2B) Deploy me **Dockerfile**
- Në rrënjë vendos `Dockerfile` dhe `render.docker.yaml` (në këtë paketë).
- Te Render → New → Blueprint → zgjidh repo-n → **Apply**.
- Render do ndërtojë imazhin Docker dhe do montojë diskun.

## 3) Seed automatik i të dhënave
Në nisjen e parë, nëse `/var/data/clients.db` nuk ekziston, aplikacioni lexon `data/seed.xlsx` dhe mbush DB.
Më pas, të dhënat janë persistente në disk.

## 4) Import/Export nga UI
- **Importo Excel/CSV** funksionon nga UI.
- **Shkarko CSV** eksporton një skedar me klientët.

## 5) Çfarë nëse shfaqet “model i vjetër”?
Aplikacioni vendos `Cache-Control: no-store`. Nëse sërish shfaqet i vjetër, bëj **Hard Refresh** (Ctrl+F5).

Suksese!

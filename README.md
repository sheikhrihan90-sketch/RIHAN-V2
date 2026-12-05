# RIHAN

Free Fire TCP Guild Bot & Rank System web application.

**Brand:** RIHAN  
**Theme:** Black background + Red accents + White text  
**Features:** Guest account generator (JISAN prefix), live console, dashboard, admin panel.

## Configuration

Set environment variables: `API_SECRET_KEY`, `CLIENT_SECRET`, `ADMIN_PASSWORD`.

## Run

Install dependencies from `requirements.txt`, then use `Procfile`, `Dockerfile`, or `railway.json`.

Logo: `/assets/fire_jisan_logo.png` (YouTube channel avatar of RIHAN 2.0)

## Deploy to Render with Blueprint

1. Push the contents of this repository to a GitHub repository (keep `render.yaml` in the repository root).
2. In Render, choose **New → Blueprint** and connect that GitHub repository.
3. Review the `rihan-web` service and deploy it.
4. When prompted, set `ADMIN_PASSWORD` to `RIHAN` if you want the requested default admin password. Keep the repository private if you retain any sensitive project data.

The service starts with `python app.py` and listens on Render's `PORT` environment variable. The root URL (`/`) is used for the health check.

### Important hosting note

The free Render filesystem is ephemeral and free web services may sleep when idle. Runtime-generated accounts, tokens, teams, and other JSON data can be lost on redeploy/restart. Use a persistent disk or an external database before relying on this as a permanent production data store. Do not commit real game-account credentials or live tokens to GitHub.

# OAuth demo: Google Calendar (read only)

Open [oauth_calendar_readonly.ipynb](oauth_calendar_readonly.ipynb) and follow its setup instructions. Use Python 3.10+ and run Jupyter locally with your browser on the same machine.

```sh
uv venv .venv
source .venv/bin/activate
uv pip install jupyterlab ipykernel google-auth-oauthlib requests
python -m jupyter lab oauth/oauth_calendar_readonly.ipynb
```

Run the command from the repository root. The notebook installs its two API dependencies, explains OAuth roles and authorization code flow with PKCE, obtains consent, caches and refreshes credentials, and reads the next ten events. It requests only `https://www.googleapis.com/auth/calendar.readonly`.

Download your own Desktop app client configuration as `credentials.json` in this folder. Client configuration and token files are ignored by Git. Clear notebook outputs before committing or sharing, since event output contains calendar data.

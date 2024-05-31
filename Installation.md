# Installation
Prerequisites:
- Python installed (developed on 3.11)
- Node.js/npm installed (developed on Node 20.04)

1. Clone the repository
2. in `.../cryptICS/backend`, run:
    - `pip install -r requirements.txt`
3. in `.../cryptICS/frontend`, run:
    - `npm install`

# Running CryptICS
To run the frontend only without exposing the backend API for direct consumption, the backend does not need to be exposed externally, all frontend requests to the backend are done server-side.
## For Developing
- in `.../cryptICS/backend`, run:
    - `uvicorn.exe main:app --reload`
    
    This will automatically reload the webserver when changes to files are detected.

    The backend is now available at http://localhost:8000

- in `.../cryptICS/frontend`, run:
    - `npm run dev`

    This will automatically reload the webserver when changes to files are detected.

    The frontend is now available at http://localhost:5137

# Installation for Production
- First follow the same Installation instructions as before. You may want to move the directories to dedicated paths with permissions set up for the non-root user running the webserver
- If installing on Linux, you may want to consider using [NVM](https://github.com/nvm-sh/nvm), which makes it easier to install and run nodeJS.

- Launch the backend either directly with uvicorn as before, or consider using [Gunicorn with Uvicorn workers](https://fastapi.tiangolo.com/deployment/server-workers/)

- If you are not running FastAPI on the same server or on the default port, update the backend location configured in `/frontend/src/lib/config.js`
- Build the frontend for production by running `npm run build` in the frontend directory
- Launch the frontend by running `node build`

- Set up a reverse proxy to handle incoming connections to the node server with TLS, e.g. [Caddy](https://caddyserver.com/).
Example caddyfile, by default handles getting an HTTPS certificate, HTTP to HTTPs redirects, and reverse proxies to the node running locally.
```
cryptics.ch {
        reverse_proxy localhost:4000
}
```

- For easier management, consider using a service manager, e.g. [PM2](https://pm2.keymetrics.io/).
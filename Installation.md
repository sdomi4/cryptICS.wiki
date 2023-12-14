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

## To Host
To host CryptICS publically, additionaly consider the following:
- Run uvicorn / sveltekit in production-ready versions, maybe behind a reverse proxy
- Add certificates to the frontend (and the backend if it's being exposed)
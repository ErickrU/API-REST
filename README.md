# API-REST


<img align="left" width="" height="130px" src="https://i.postimg.cc/V6RzrBk2/index.png">

<img align="center" width="" height="130px" src="https://i.postimg.cc/66bNkQ2V/index2.png">


This project is done with docker, fast API and other powerful libraries, trying to bring all the good programming practices and set up professional development.

## What it does

A REST API built with FastAPI that manages a `clientes` table in SQLite and delegates sign-up and login to Firebase Authentication (through `pyrebase`). Academic project (UTEC Tulancingo, 2022), not maintained.

| Method | Route | Auth | Description |
|---|---|---|---|
| GET | `/user/validate/` | HTTP Basic (email and password) | Logs in against Firebase and returns a token. |
| GET | `/user/` | Bearer token | Validates the token and returns the user level. |
| POST | `/signup/` | none | Creates a user. |
| GET | `/clientes/` | Bearer token | Lists all clients. |
| GET | `/clientes/{id}` | Bearer token | Returns one client. |
| POST | `/clientes/` | Bearer token | Adds a client. |
| PUT | `/clientes/` | Bearer token | Updates a client. |
| DELETE | `/clientes/{id}` | Bearer token | Deletes a client. |

## Layout

```
code/main.py        FastAPI application
code/sql/           schema scripts (.sql) and the SQLite databases with sample rows
Frontend/           static HTML and JavaScript client (login, sign-up and client forms)
docker/             Ubuntu 20.04 image with Python 3, SQLite and the Python requirements
```

Each folder has its own README with more detail.

## Run it

The API opens its databases with paths relative to the repository root, so start it from there:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r docker/requirements.txt pyrebase4
uvicorn code.main:app --reload
```

Interactive documentation: `http://127.0.0.1:8000/docs`.

Serve the front end from another terminal:

```bash
cd Frontend
python3 -m http.server 8080 --bind 127.0.0.1
```

## Before you run it

- `code/main.py` imports `pyrebase`, which `docker/requirements.txt` does not list. Install it separately, as in the block above.
- Replace the `firebaseConfig` dictionary in `code/main.py` with the configuration of your own Firebase project (Authentication and Realtime Database enabled).
- To rebuild the databases from the scripts: `sqlite3 code/sql/clientes.sqlite < code/sql/clientes.sql`.

## License

    GNU General Public License, Version 3

    This program is free software: you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.

    This program is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU General Public License for more details.

    You should have received a copy of the GNU General Public License
    along with this program. If not, see <http://www.gnu.org/licenses/>.

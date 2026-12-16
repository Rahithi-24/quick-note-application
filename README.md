# Quick Notes Application

A simple and user-friendly web application that allows users to create and save notes. It uses Flask as the backend and SQLite to store notes permanently, even after restarting the server.

![Application Screenshot](screenshot.png)

## Built With

- Python
- Flask
- SQLite
- HTML
- CSS
- JavaScript (Fetch API)

## Features

- Create and save notes.
- Display all saved notes.
- Show newest notes first.
- Prevent empty notes from being saved.
- Store notes permanently using SQLite.
- Display success and error messages without reloading the page.

## Run It on Your Computer

**Requirements:** Python 3.10 or newer.

### Windows (PowerShell)

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python app.py
```

### macOS / Linux

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python app.py
```

Open your browser and visit:

http://127.0.0.1:5000

## API Documentation

| Method | Endpoint | Description |
|---|---|---|
| GET | `/notes` | Retrieves all notes, newest first. |
| POST | `/notes` | Saves a new note. |

### POST Request Example

```json
{
  "text": "Learning Full Stack Development"
}
```

### Response

- `201` – Note successfully created.
- `400` – Invalid or empty note.

## How I Tested It

The application was tested using the provided `check_notes.py` script.

**Test results:**

- GET `/notes` returns HTTP 200 – PASS.
- Notes are saved successfully – PASS.
- Empty notes are rejected – PASS.
- Notes remain saved after restarting the server – PASS.

## Project Structure

```text
starter/
│
├── app.py
├── notes.db
├── requirements.txt
│
└── static/
    ├── index.html
    ├── app.js
    └── style.css
```

## What I Learned

- Understanding Flask and backend development.
- Creating API routes using Flask.
- Connecting JavaScript with Python using Fetch API.
- Handling GET and POST requests.
- Working with SQLite databases.
- Storing and retrieving data using SQL queries.
- Testing APIs and handling errors.

## Credits

Developed as part of the VirtualWorks Full Stack Development Internship.

Learning resources:
- Flask Documentation
- MDN Web Docs
- Python SQLite Documentation

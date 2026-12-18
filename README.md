# Profile Card Generator

The Profile Card Generator is a web application that allows users to create profile cards by entering their name, bio, and avatar image URL. It is built for anyone who wants to create a simple personal profile card.

![Valid profile card](starter/valid-test.png)

![Invalid URL error](starter/invalid-test.png)


## Built with
Python, Flask, HTML, CSS, JavaScript (fetch)

## Run it on your computer
Requirements: Python 3.9 or newer.

Windows (PowerShell):
```
py -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
.\.venv\Scripts\python app.py
```
macOS / Linux:
```
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python app.py
```
Open http://127.0.0.1:5000

## API
| Method | Path | What it does |
|---|---|---|
| POST | `/profile` | Validate a profile and return it as JSON |

## How I tested it
Started the Flask server and ran python check_profile.py in a separate terminal.

Result: 23 passed, 0 failed.
starter/
  app.py
  static/
    index.html
    app.js
    style.css
check_profile.py
avatar_urls.txt
## What I learned
- Creating REST API endpoints using Flask.
- Validating user input in Python.
- Sending data using JavaScript fetch.
- Displaying profile cards dynamically.
- Preventing HTML injection using textContent.
## Credits
Avatar images: VirtualWorks provided avatar_urls.txt file.
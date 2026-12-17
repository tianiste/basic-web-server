# basic-web-server

A small HTTP server written with Python's standard library (`http.server`). It serves files from the directory it is started in and picks a handler for each request from a list of cases:

- a file that exists is returned as-is
- a `.py` file is run as a CGI-style script and its stdout is returned
- a directory with an `index.html` serves that file
- a directory without one gets a generated listing
- anything else returns an error page (404)

## Run

Requires Python 3.7+.

```sh
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt  # no third-party packages; kept for convention
python main.py
```

The server listens on <http://localhost:8080> and serves files relative to the current directory, so start it from the repository root.

Try it:

- <http://localhost:8080/templates/> serves `templates/index.html`
- <http://localhost:8080/test.py> runs `test.py` and returns its output
- <http://localhost:8080/> lists the directory

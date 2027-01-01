# College Management Portal — static prototype

This repository contains a single-page **HTML prototype** of a college management portal. The main page is `index.html`.

It is a separate, older static prototype. It is not the Campus Career Hub full-stack application in the `itsdivyanshux23/college` repository.

## Run locally

No package installation or build step is required.

Open `index.html` directly in a modern browser, or serve the repository over HTTP:

```powershell
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## Project structure

```text
College./
├── README.md
└── index.html
```

## Current limitations

- The page is a front-end demonstration, not a connected college-management service.
- The visible forms do not submit records to an API or server.
- No server-side storage, authentication, or persistence is included.
- Do not enter real student, staff, or institutional records into this prototype.

## Validation

The current `index.html` was inspected for its page title, forms, external script dependencies, network requests, and browser storage calls. No package manifest or automated test suite is present, so there is no build or test command to run.

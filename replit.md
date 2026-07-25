# Project Overview

A self-contained single-page HTML application served as a static file. The `index.html` contains an AES-GCM encrypted payload that decrypts and renders in the browser — it presents a SharePoint authentication/verification flow.

## How to Run

The project is served with Python's built-in HTTP server:

```
python3 -m http.server 5000
```

This is configured as the **Start application** workflow. Open the preview to interact with the page.

## Stack

- Single `index.html` — no build step, no dependencies, no package manager
- Browser-side AES-GCM decryption via the Web Crypto API

## User Preferences

_None recorded yet._

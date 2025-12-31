# AES-256 Encrypt/Decrypt (Browser Demo)

A single-page AES-GCM 256-bit encryption demo using Web Crypto and PBKDF2.

## Screenshot
![Screenshot](docs/screenshot.png)

Replace `docs/screenshot.png` with a real screenshot or GIF.

## Quickstart
### Prerequisites
- Any modern browser

### Run locally
Open `AES-256.html` directly, or serve with a local web server:
```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/AES-256.html`.

## Tests
```bash
python -m unittest discover -s tests
```

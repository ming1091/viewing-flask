# Property viewing check (Linux Flask, Python)

Verifies a prospect before an unaccompanied viewing. Built for Linux Flask in Python.

The prospect verifies a selfie in the app, which unlocks the smart lock for the slot.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Build and run

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the recognition service on port 8092 and activate it with your key.
3. Run `REFERENCE_IMAGE=/path/to/ref.jpg python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

The Flask app is a thin proxy. Keep the reference photo on the server, not in the browser.

## Full pipeline

A fuller orchestrated version (doc scan, match, liveness) is at https://github.com/faceonlive/idv-agent.

This is example code, not production. Tune the thresholds before shipping.

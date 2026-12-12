# Remote onboarding check on Windows Python

Verifies a new user during a fully remote sign-up. Written in Python, targeting Windows Python.

The user uploads an ID, takes a selfie, and we match the two before the account is created.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Getting started

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the liveness service on port 8093.
3. Run `python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

The liveness service has no auth either. Bind it to localhost unless you have a gateway.

## See also

See https://github.com/faceonlive/idv-agent for a ready-made identity-verification agent when a single use case isn't enough.

Small PRs welcome. Nothing here is set in stone.

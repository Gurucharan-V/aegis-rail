# AegisRail

Light-themed, single-file prototype of an AML corridor attestation simulator.
No build step, no dependencies — open `index.html` or deploy as-is.

## Run locally
Just open `index.html` in a browser, or serve it:
```
npx serve .
# or: python -m http.server 8000
```

## Deploy on Vercel
1. Push this folder to a new GitHub repo as the repo root (index.html at root).
2. vercel.com → Add New Project → Import your repo.
3. Framework Preset: **Other**. Build Command: *(empty)*. Output Directory: `./`
4. Deploy. Every push to main auto-deploys.

## Features
- 5-hop corridor simulator (Mumbai → Dubai → London → Frankfurt → New York)
- Privacy toggle: Originating Bank (full data) vs Correspondent (PII masked)
- Tamper simulation → SIGNATURE_MISMATCH_BLOCKED at Node 4
- ISO 20022 validator (IBAN mod-97, purpose codes, thresholds)
- Fuzzy name screening with adjustable threshold
- Calibration sliders, ROI calculator, corridor network graph, audit JSON export

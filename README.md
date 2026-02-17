# ICU Decision Support Demo

Browser-based ICU decision support demo UI for:

- Fluid assessment (need, responsiveness, tolerance)
- CRRT proposal support (ultrafiltration, pressure alarm risk, start/stop support)
- Closed-loop workflow visualization

## Safety Statement

- Demo only, not for clinical use.
- Final decisions must be made by clinicians.
- Synthetic data only.

## Run Locally

```bash
python3 -m http.server 8000
```

Open:

```text
http://127.0.0.1:8000
```

## Security Checklist Before Publishing

- No patient data
- No API keys or credentials
- No internal IPs/endpoints
- Demo disclaimer visible in UI
- Repository treated as public

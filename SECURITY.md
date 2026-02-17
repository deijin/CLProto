# Security Notes (Demo Only)

This repository is for demonstration purposes only.

## Intended Use

- Clinical use is strictly prohibited.
- Use only synthetic or fully anonymized data.
- This project must not be connected to hospital production systems.

## Data Handling Rules

- Never commit patient data, credentials, API keys, or private endpoints.
- Never include VPN profiles, certificates, or secret files.
- Keep all demo scenarios synthetic.

## Publication Rules

- Treat all repository contents as public.
- Validate every commit before pushing.
- If sensitive information is accidentally committed, rotate affected secrets and rewrite history immediately.

## Runtime Security Limitations

- Static hosting cannot enforce strong access control by itself.
- Browser-side controls (CSP/meta tags) reduce risk but are not a substitute for server security.
- For internal hospital trials, deploy to a controlled private environment with authentication and audit logs.

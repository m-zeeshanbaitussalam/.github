# Security Policy

## Reporting a Vulnerability
If you discover a security vulnerability in any repository under `m-zeeshanbaitussalam`, **please do not open a public GitHub issue** with exploit details.

Instead, report it privately via **GitHub Private Vulnerability Reporting** (*Security → Advisories → Report a vulnerability*) on the affected repository, or reach out via LinkedIn (`https://www.linkedin.com/in/muhammad-zeeshan007/`) asking for a private channel.

Include:
- Affected repository and file/line or commit hash
- Clear reproduction steps or proof-of-concept
- Potential impact (e.g., local code execution, exposed secret, unsafe hardware actuation)

## Scope & Hardware Safety
- **Embedded / Robotics Firmware:** Treat RF links, motor control, CAN frames, and CNC G-code as safety-critical. Always bench-test with propellers removed and hardware E-stop wired.
- **No Committed Secrets:** API keys, TLS private keys, signing keystores, and credentials must never be committed.
- **Response Target:** Initial acknowledgement within `7` days on active repositories.

# Contributing

Thank you for your interest in contributing to **Muhammad Zeeshan**'s open-source robotics, embedded systems, CAD-as-Code, and AI repositories.

## How to Contribute
1. **Check open issues first** — avoid duplicating in-progress work.
2. **Fork & branch** from `main` using a descriptive branch name (e.g., `fix/uart-timeout` or `feat/dxf-export`).
3. **Keep changes focused** — one logical change per pull request.
4. **Run the test suite** before opening a PR:
   ```bash
   python -m unittest discover -s tests -v
   ```
5. **Hardware & Safety honesty** — clearly label whether results were verified in simulation, static checks, or on physical hardware. Never claim unverified hardware tests passed.
6. **Clean hygiene** — never commit credentials, `.env` secrets, compiled binaries (`.exe`/`.apk`), client invoices/NDAs, or third-party copyrighted assets.

## Code & Documentation Style
- Match the existing repository style and keep changes minimal and well-tested.
- Update `README.md` or inline comments if user-facing behavior, pinouts, or CLI flags change.

## Licensing
By contributing, you agree that your contributions will be licensed under the repository's license (typically MIT — see each repo's `LICENSE` file).

# Public apps repository — operating rules

This repository contains standalone browser applications intended for public GitHub Pages hosting. Treat every tracked file and every commit as publicly readable forever.

## Mandatory privacy review before every commit and push
- Never include personal information, account identifiers (except unavoidable repository metadata), private contact details, chat transcripts, user-specific settings, or personal file paths.
- Never commit credentials, tokens, passwords, cookies, API keys, secret configuration, private URLs, or sensitive data. Do not rely on .gitignore alone.
- Inspect the actual staged diff and filenames before committing; scan for secrets, personal information and unintended generated artifacts. Review code for network requests, analytics and data transmission. Stop when uncertain and ask for clarification.
- Commit only necessary, sanitized application source and generic documentation. Keep recordings, practice histories, debugging captures, local state, test artifacts, and environment files outside the repository.
- Prefer local browser processing; request any microphone or other device permission only in response to a deliberate user action. Do not transmit user data without explicit approval and clear disclosure.
- Keep app source portable and self-contained where practical. Maintain index.html as a simple launcher and link every new public app from it.
- Test changes before publication; verify the remote file or deployment. Use descriptive, non-personal commit messages.
- If sensitive data is detected, do not push it. If accidentally published, report the issue immediately; removing it from the latest version does not remove Git history.

## App versioning and release reporting
- Every app must display its current version prominently in its own UI, preferably directly below or beside the title, including on mobile screens.
- Use semantic versioning (MAJOR.MINOR.PATCH), starting at v1.0.0 for an initial usable release. Increment PATCH for fixes and minor adjustments, MINOR for backward-compatible features, and MAJOR for breaking changes.
- Increment the visible version whenever publishing changed app code, include the new version in the commit message, and verify that the deployed page shows the expected version when possible. Never report a version as deployed until verified; distinguish pushed code from a completed deployment.
- Report the new version and app URL to the user after each release so they can identify cached or stale pages and include the version in bug reports.

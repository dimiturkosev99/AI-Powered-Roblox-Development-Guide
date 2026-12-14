# Security Policy

This repository contains documentation only: Markdown files and short code examples. It has no server, application, or user accounts. Security concerns mainly involve **unsafe advice**, **leaked secrets**, or **malicious content**.

## What to Report

- Advice in a guide that could lead readers to expose accounts, passwords, or personal data.
- Code examples with security flaws (for example, trusting client input on the server).
- Links that point to malicious or deceptive sites.
- Accidentally committed secrets (API keys, tokens, passwords, personal information).

## How to Report

1. Go to the repository's **Security** tab.
2. Choose **Report a vulnerability** (private reporting) if it is available.
3. If it is not available, open a normal Issue **without** including any secret or sensitive detail, and ask for a private way to share more.

Do not post secrets or exploit details in public Issues.

## If You Accidentally Commit a Secret

Deleting the file is not enough, because Git keeps history. Immediately:

1. **Revoke or rotate** the secret at the service that issued it.
2. Tell the maintainers so the history can be cleaned up.

## Safe-Practice Reminders for Learners

- Never paste passwords, API keys, cookies (including `.ROBLOSECURITY`), or private data into an AI chat, a script, or this repository.
- Never run code or install plugins from sources you do not trust. Review plugin and model sources before use.
- On Roblox, validate everything the client sends to the server. See [Guide 10](docs/10-debugging-and-code-review.md).
- Keep your Roblox, GitHub, and email accounts protected with strong, unique passwords and two-step verification where offered.

## Supported Versions

Only the current content on the default branch is maintained.

## Response

Maintainers will review reports in good faith and fix or remove problem content as soon as they reasonably can. This is a volunteer project, so no fixed response time is guaranteed.

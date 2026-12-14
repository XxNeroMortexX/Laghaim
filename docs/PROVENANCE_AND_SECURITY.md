# Provenance and Security

## Publication policy

This local workspace contains a mixture of original engineering work, recovered legacy source, third-party code, proprietary game assets, runtime data, and operational material. File presence is not permission to redistribute. Until provenance and written redistribution rights are documented, the source trees and all client/server assets remain excluded from public Git.

The initial publication set is limited to repository guidance, build/setup documentation, AI role instructions, a localization workflow/template, `.gitignore`, and a sanitized configuration example. It does not include a software license granting rights to the underlying game or recovered source. Do not add one without the rights holder's authorization.

## Sensitive material

Never track live configuration, credentials, passwords, tokens, connection strings, private keys, local database dumps, account/user data, logs, crash dumps, memory captures, deployment packages, or machine-specific paths. Replace secrets in examples with obvious placeholders and use `localhost` for sample endpoints.

The ignore rules deny all files by default and allow only reviewed root documentation, `AGENTS.md`, the sanitized example, and `Localization/`. Review every new allow rule. `git check-ignore -v <path>` explains ignored paths; `git status --short` and `git diff --cached --name-only` are required before committing.

## Incident response

If a secret reaches Git, revoke or rotate it immediately. Removing the file in a later commit does not remove it from history. Treat logs and crash captures as potentially containing passwords, session tokens, private addresses, account identifiers, and memory contents.

## Provenance records

Before expanding the public allowlist, record each candidate's author, origin, license/permission, modifications, and redistribution terms. Keep third-party notices with the relevant authorized material. Do not publish recovered proprietary code or assets while rights remain uncertain.
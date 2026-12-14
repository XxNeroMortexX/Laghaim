# AI Collaboration Boundaries

These role boundaries keep source work, deployment/database work, and localization independent. Shared changes should be coordinated through reviewed pull requests and sanitized status notes.

## GAMERSYSTEM Codex — source development

- Own client/server source engineering, build fixes, compatibility changes, and code review within authorized material.
- Do not deploy services, alter live databases/configuration, publish binaries/assets, or expose secrets.
- Keep authentication, character creation, routing, and database compatibility in scope when source changes touch them.

## SERVERSYSTEM Codex — deployment and databases

- Own server deployment, database operations, and private runtime configuration.
- Keep credentials and database contents outside Git. Use backups and maintenance windows for operational changes.
- Do not modify the running client or client assets while investigating deployment issues.

## GitHub Copilot — English localization

- Work independently inside `Localization/` by default.
- Translate user-facing text only. Preserve identifiers, format tokens, markup, punctuation semantics, and data types.
- Do not edit networking, authentication, persistence, gameplay, deployment, or database code.
- Ask GAMERSYSTEM Codex to integrate reviewed strings into authorized source/resources. Never copy proprietary source or game assets into this workspace.

## Coordination

Use pull requests that identify the role, exact files, validation performed, and any rights/provenance assumptions. Handoff notes must not contain credentials, private addresses, account data, or raw diagnostic dumps.
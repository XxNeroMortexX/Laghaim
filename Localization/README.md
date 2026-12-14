# English Localization Workspace

This directory is the isolated work area for GitHub Copilot's English localization tasks. Keep translation drafts and review metadata here; do not copy proprietary source files, game resource archives, screenshots, or extracted tables into the public repository without confirmed redistribution rights.

## Workflow

1. Add only strings whose source text is authorized for public handling.
2. Preserve the stable key/identifier and placeholders exactly (`%s`, `%d`, `{name}`, markup tags, and escape sequences).
3. Fill in English text and add concise context for ambiguous UI strings.
4. Mark status as `draft`, `review`, or `approved`; only approved strings are candidates for integration.
5. Request GAMERSYSTEM Codex to integrate reviewed text into the authorized client resources. Keep behavior/code changes separate.

Use `strings-template.csv` for new original or rights-cleared string work.
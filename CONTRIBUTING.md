# Contribution Guidelines

## Scope and review

Keep pull requests focused on one project or workstream. Explain the behavior change, affected project, build or manual checks, and any runtime setup. Do not add server or database changes to client/localization pull requests.

## Publication and provenance

Before proposing a file, establish who authored it and whether public redistribution is authorized. Do not submit recovered game source, proprietary tables, client/server binaries, game assets, database exports, credentials, production configuration, or diagnostic captures. `.gitignore` is a safety net, not a licensing determination.

## Code and build conventions

Match the surrounding legacy C++ or C# style and project language version. Avoid unrelated reformatting. Build the affected Visual Studio solution/configuration where its toolchain is available, or describe the exact blocker. Never include generated output or machine-specific Visual Studio files.

## Security

Use placeholders in examples and `localhost` for sample endpoints. Keep credentials in local runtime configuration or a secret manager. Review the staged diff and run a secret scanner before every commit. If a credential was committed, revoke/rotate it; deleting it in a later commit does not remove it from Git history.

## Localization

Work only in `Localization/` for English text unless a separate code change is explicitly requested. Preserve identifiers, placeholders, markup, line endings, and formatting tokens. Add context for ambiguous strings and avoid changing gameplay logic.
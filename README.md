# Laghaim Compatibility and Localization Workspace

This workspace contains legacy Laghaim client, server, and companion-tool projects used for local compatibility engineering and English localization. It is not a ready-to-run game distribution. The public repository should contain only material whose authorship and redistribution rights have been confirmed.

## Repository safety

The client and server trees, recovered assets, database exports, deployment files, third-party dependencies, and operational captures are excluded from this initial publication baseline. Their presence in a local checkout does not establish permission to publish them. See [provenance and security](docs/PROVENANCE_AND_SECURITY.md).

## Start here

- [Build and setup notes](docs/BUILD_AND_SETUP.md)
- [AI collaboration roles](docs/AI_COLLABORATION.md)
- [Localization workspace](Localization/README.md)
- [Contribution guidelines](CONTRIBUTING.md)
- [Sanitized server configuration shape](config.example.json)

The example configuration contains the current server configuration keys and value types with placeholder values. Copy and adapt it only in a private runtime environment; never commit the resulting live configuration.

## Status

This first Git baseline is documentation-only. Source publication, release packaging, server database content, and game asset redistribution remain gated on an explicit provenance and licensing review. No GitHub push is part of this preparation.
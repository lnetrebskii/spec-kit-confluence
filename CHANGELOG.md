# Changelog

## [1.0.0] - 2026-03-11

### Added
- Initial release
- `/speckit.confluence.pull` — pull Confluence pages to spec-kit markdown
- `/speckit.confluence.push` — publish spec-kit artifacts to Confluence
- `/speckit.confluence.diff` — compare local files with Confluence pages
- `/speckit.confluence.freeze` — set read-only restrictions on managed pages
- Configuration template with space, page mapping, conversion, and freeze settings
- Checksum-based change detection for smart push (only changed files)
- Confluence mapping file (`confluence-mapping.json`) for sync tracking
- Support for extra pages beyond standard spec-kit artifacts
- Configurable footer injection for managed pages
- Unfreeze support (`--freeze --unfreeze`)
- Dry-run mode for push and freeze commands
- Environment variable overrides for CI/CD integration

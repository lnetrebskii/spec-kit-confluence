# spec-kit-confluence

Confluence integration extension for [GitHub Spec Kit](https://github.com/github/spec-kit).

Bidirectional sync between spec-kit specifications and Confluence wiki pages. Use spec-kit as your source of truth for requirements, publish to Confluence for stakeholders, and freeze pages to prevent external edits.

## Features

- **Pull** — Import existing Confluence pages into spec-kit markdown format
- **Push** — Publish spec-kit artifacts (spec, plan, tasks, data-model) to Confluence
- **Diff** — Compare local files with Confluence content to detect drift
- **Freeze** — Set page-level edit restrictions so only spec-kit can modify pages

## Installation

```bash
# From GitHub release
specify extension add confluence --from https://github.com/lnetrebskii/spec-kit-confluence/archive/refs/tags/v1.0.0.zip

# From local clone (development)
git clone https://github.com/lnetrebskii/spec-kit-confluence.git
specify extension add confluence --dev ./spec-kit-confluence
```

## Quick Start

### 1. Configure

```bash
cp .specify/extensions/confluence/confluence-config.template.yml \
   .specify/extensions/confluence/confluence-config.yml
```

Edit `confluence-config.yml` with your Confluence space key and page titles.

### 2. Pull existing content

```
/speckit.confluence.pull --search "My Feature"
```

### 3. Work in spec-kit

Edit `spec.md`, `plan.md`, `tasks.md` as usual.

### 4. Publish

```
/speckit.confluence.push
```

### 5. Freeze pages

```
/speckit.confluence.freeze
```

## Commands

| Command | Description |
|---------|-------------|
| `/speckit.confluence.pull` | Pull Confluence pages to spec-kit markdown |
| `/speckit.confluence.push` | Publish spec-kit artifacts to Confluence |
| `/speckit.confluence.diff` | Show diff between local and Confluence |
| `/speckit.confluence.freeze` | Set/remove page edit restrictions |

## Configuration

See [`confluence-config.template.yml`](confluence-config.template.yml) for all options.

Key settings:

```yaml
mcp_server: "atlassian"       # MCP server providing Confluence tools

space:
  key: "ENG"                   # Confluence space key
  root_page: "My Feature"  # Parent page for all spec pages

pages:
  spec:
    title_template: "{feature_name} - Specification"
    enabled: true

freeze:
  enabled: true
  allowed_users: ["svc-speckit"]
  label: "managed-by-speckit"
```

## Workflow

```
                     spec-kit (Git repo)
                     Source of Truth
                           |
            +--------------+--------------+
            |              |              |
         pull           push          freeze
            |              |              |
            v              v              v
        Confluence     Confluence     Confluence
        (import)       (publish)      (lock pages)
```

**Typical flow:**

1. Initial migration: `pull` existing Confluence docs
2. Restructure into spec-kit format (spec.md, plan.md, tasks.md)
3. `push` back to Confluence
4. `freeze` pages to prevent external edits
5. Ongoing: edit in spec-kit, `push` to update Confluence

## Requirements

- [Spec Kit](https://github.com/github/spec-kit) >= 0.2.0
- MCP server with Confluence tools (e.g., Atlassian MCP server)
- Confluence API token with read/write/admin permissions

## Examples

See [`docs/examples/`](docs/examples/) for project-specific configuration examples.

## License

MIT

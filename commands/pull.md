---
description: "Pull pages from Confluence and convert to spec-kit markdown"
tools:
  # Server name is configurable via mcp_server in confluence-config.yml (default: "atlassian")
  - '{mcp_server}/confluence_search'
  - '{mcp_server}/confluence_get_page'
  - '{mcp_server}/confluence_get_page_children'
---

# Pull Confluence Pages to Spec-Kit

This command pulls existing Confluence pages and converts them to spec-kit markdown format. Use this for initial migration or to sync external changes.

## Prerequisites

1. MCP server providing Confluence tools configured and running
2. Confluence configuration file exists: `.specify/extensions/confluence/confluence-config.yml`
3. A specification directory exists in `specs/<spec-name>/`

## User Input

$ARGUMENTS

Accepts optional arguments:
- `--spec <name>` — which specification to pull into
- `--page-id <id>` — pull a specific Confluence page by ID
- `--search <query>` — search Confluence and select pages to pull
- `--all` — pull all pages configured in confluence-config.yml

If no arguments, auto-detects the current spec directory.

## Steps

### 1. Load Configuration

Load Confluence configuration from `.specify/extensions/confluence/confluence-config.yml`.

Apply environment variable overrides:
- `SPECKIT_CONFLUENCE_MCP_SERVER` → `mcp_server`
- `SPECKIT_CONFLUENCE_SPACE_KEY` → `space.key`

Validate that `space.key` is configured. If not, ask the user.

### 2. Detect Specification Directory

Determine which specification to pull into (in order of priority):

1. `--spec <name>` argument
2. Git branch name (if matches a spec directory)
3. Current directory (if inside `specs/<name>/`)
4. Single spec (if only one exists)
5. Ask user to choose or create a new spec directory

### 3. Determine Pages to Pull

**If `--page-id <id>` provided:**
Fetch that single page.

**If `--search <query>` provided:**
```
Tool: {mcp_server}/confluence_search
Parameters:
  - query: "{search_query}"
  - spaceKey: "{space.key}"
  - limit: 20
```
Display results and let user select which pages to pull.

**If `--all` provided:**
Pull all pages that have `confluence_id` set in the config `pages` and `extra_pages` sections.

**If no arguments:**
Show the current page mapping from config and ask user what to pull:
- All mapped pages
- Specific page by title search
- A Confluence page tree (root + children)

### 4. Fetch Page Content

For each selected page, fetch its content:

```
Tool: {mcp_server}/confluence_get_page
Parameters:
  - pageId: "{confluence_id}"
```

Extract:
- **Title**: Page title
- **Body**: Page content in storage format (XHTML)
- **Version**: Current version number
- **Labels**: Page labels
- **Last modified**: Date and author

### 5. Fetch Child Pages (if configured)

If `pull.include_children` is true and pulling a root page:

```
Tool: {mcp_server}/confluence_get_page_children
Parameters:
  - parentPageId: "{root_page_id}"
```

Recursively fetch all child pages.

### 6. Convert Confluence Storage Format to Markdown

For each fetched page, convert XHTML storage format to clean markdown:

**Conversion rules:**
1. `<h1>` through `<h6>` → `#` through `######`
2. `<p>` → paragraph text with blank lines
3. `<ul>/<ol>` → markdown lists (`-` / `1.`)
4. `<table>` → markdown pipe tables with alignment
5. `<ac:structured-macro>` (code blocks) → fenced code blocks with language
6. `<ac:structured-macro>` (info/warning/note panels) → blockquotes with prefix
7. `<a href="...">` → markdown links `[text](url)`
8. `<ac:link>` (internal links) → `[page title](confluence-url)`
9. `<strong>` → `**bold**`, `<em>` → `*italic*`
10. `<ac:image>` → `![alt](attachment-url)` (note: image download is separate)
11. Confluence macros without markdown equivalent → HTML comment with original macro name
12. Strip empty paragraphs and excessive whitespace
13. Normalize line endings

**Table conversion detail:**
```
Input: <table><tr><th>Col1</th><th>Col2</th></tr><tr><td>A</td><td>B</td></tr></table>
Output:
| Col1 | Col2 |
|------|------|
| A    | B    |
```

**Panel conversion:**
```
Input: <ac:structured-macro ac:name="info"><ac:rich-text-body><p>Note text</p></ac:rich-text-body></ac:structured-macro>
Output:
> **Info:** Note text
```

### 7. Map Content to Spec-Kit Structure

Analyze the pulled content and suggest mapping to spec-kit artifacts:

**Auto-detection heuristics:**
- Page title contains "требовани" / "requirement" / "spec" → `spec.md`
- Page title contains "план" / "plan" / "architecture" → `plan.md`
- Page title contains "задач" / "task" → `tasks.md`
- Page title contains "БД" / "data" / "model" / "schema" → `data-model.md`
- Page title contains "исследован" / "research" / "API" → `research.md`
- No match → `_source/{sanitized_title}.md`

Present the mapping to the user for confirmation:

```
Pulled 5 pages from Confluence:

  1. "Бизнес-требования LB"     → spec.md (auto-detected: requirements)
  2. "Архитектура Engagement"    → plan.md (auto-detected: architecture)
  3. "Задачи для бэкенда"       → tasks.md (auto-detected: tasks)
  4. "Схема БД Engagement"      → data-model.md (auto-detected: schema)
  5. "Переписка с Flourish"     → _source/flourish-correspondence.md

Accept mapping? (y/n/edit)
```

### 8. Write Files

Write converted markdown to the appropriate locations in the spec directory.

**If file already exists and `pull.overwrite` is false:**
- Save to `_source/{original_filename}.md` instead
- Warn the user about the conflict
- Suggest running `/speckit.confluence.diff` to compare

**Add frontmatter to each pulled file:**

```markdown
---
confluence_id: "12345678"
confluence_title: "Бизнес-требования LB"
confluence_space: "ENG"
confluence_version: 42
pulled_at: "2026-03-11T14:00:00Z"
source: "confluence"
---

# Content starts here...
```

### 9. Update Configuration

Update `confluence-config.yml` with discovered page IDs:

For each pulled page, if it was mapped to a standard artifact (spec, plan, tasks, etc.), update the corresponding `confluence_id` field in the config.

### 10. Save Pull Mapping

Save a mapping file at `specs/<spec-name>/confluence-mapping.json`:

```json
{
  "pulled_at": "2026-03-11T14:00:00Z",
  "space": "ENG",
  "spec": "001-limit-booster",
  "pages": [
    {
      "source": "spec.md",
      "confluence_id": "12345678",
      "title": "Бизнес-требования LB",
      "url": "https://confluence.your-company.com/pages/viewpage.action?pageId=12345678",
      "version": 42,
      "checksum": "sha256:abc123...",
      "last_pulled": "2026-03-11T14:00:00Z"
    }
  ]
}
```

### 11. Display Summary

```
=====================================================
  Confluence Pull Complete
=====================================================

  Space: ENG
  Spec:  001-limit-booster

  Pages pulled: 5
    spec.md        ← "Бизнес-требования LB" (v42)
    plan.md        ← "Архитектура Engagement" (v18)
    tasks.md       ← "Задачи для бэкенда" (v31)
    data-model.md  ← "Схема БД Engagement" (v7)
    _source/flourish.md ← "Переписка с Flourish" (v3)

  Mapping saved: specs/001-limit-booster/confluence-mapping.json
  Config updated: confluence_id fields populated

  Next steps:
    - Review and edit pulled files in spec-kit format
    - Run /speckit.confluence.push to publish changes back
    - Run /speckit.confluence.freeze to lock pages
=====================================================
```

## Notes

- Pull is non-destructive: existing files are not overwritten unless `--force` or config allows
- Confluence macros without markdown equivalent are preserved as HTML comments
- Images and attachments are referenced by URL, not downloaded (unless `include_attachments` is true)
- The frontmatter in pulled files tracks the source for future diff/sync operations

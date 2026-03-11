---
description: "Publish spec-kit artifacts to Confluence pages"
tools:
  # Server name is configurable via mcp_server in confluence-config.yml (default: "atlassian")
  - '{mcp_server}/confluence_create_page'
  - '{mcp_server}/confluence_update_page'
  - '{mcp_server}/confluence_get_page'
  - '{mcp_server}/confluence_search'
  - '{mcp_server}/confluence_add_label'
---

# Push Spec-Kit Artifacts to Confluence

This command converts spec-kit markdown files to Confluence storage format and publishes them as Confluence pages. This is the primary command for keeping Confluence in sync with spec-kit.

## Prerequisites

1. MCP server providing Confluence tools configured and running
2. Confluence configuration file exists: `.specify/extensions/confluence/confluence-config.yml`
3. Specification directory with artifacts in `specs/<spec-name>/`

## User Input

$ARGUMENTS

Accepts optional arguments:
- `--spec <name>` — which specification to push
- `--file <path>` — push a single file (e.g., `spec.md`, `tasks.md`)
- `--all` — push all enabled artifacts
- `--dry-run` — show what would be published without actually pushing
- `--force` — push even if local checksum matches last push (skip "no changes" detection)
- `--mode speckit|legacy` — override `push_mode` from config for this run

If no arguments, pushes all enabled artifacts that have changed since last push.

## Steps

### 1. Load Configuration

Load Confluence configuration from `.specify/extensions/confluence/confluence-config.yml`.

Apply environment variable overrides. Validate `space.key` is set.

### 2. Detect Specification Directory

Same detection logic as pull command:
1. `--spec <name>` argument
2. Git branch name
3. Current directory
4. Single spec / ask user

Read all available spec-kit artifacts in the spec directory.

### 3. Determine Files to Push

**If `--file <path>` provided:**
Push only that file.

**If `--all` provided:**
Push all files that have `enabled: true` in the config `pages` section, plus all `extra_pages`.

**If no arguments (smart push):**
1. Load `confluence-mapping.json` if it exists
2. For each enabled artifact, compute current file checksum (SHA-256)
3. Compare with `checksum` in the mapping
4. Push only files where checksum differs (content changed)
5. If no mapping exists, push all enabled artifacts

Display plan before proceeding:

```
Files to push:

  spec.md        → "My Feature - Specification" (CHANGED)
  plan.md        → "My Feature - Technical Plan" (unchanged, skip)
  tasks.md       → "My Feature - Tasks" (CHANGED)
  data-model.md  → "My Feature - Data Model" (NEW - no confluence_id)

Proceed? (y/n)
```

### 4. Determine Push Mode

Read `push_mode` from config (or `--mode` CLI override). Two modes are supported:

#### Mode: `speckit` (default)

Content from spec-kit files is converted directly to Confluence format.
The page in Confluence will mirror the spec-kit structure exactly (User Stories, FR-001, Given/When/Then, etc.).

No extra transformation is applied — proceed directly to Step 5 (Markdown → Confluence conversion).

#### Mode: `legacy`

Content from spec-kit files is first transformed through a **template** before conversion to Confluence format.
This preserves the existing Confluence page layout that stakeholders are used to.

**Template resolution for each file:**

1. Check `legacy_templates.<artifact>` in config (e.g., `legacy_templates.spec: "business-requirements.md"`)
2. If set, load the template from `.specify/extensions/confluence/templates/<template_name>`
3. If not set, fall back to `speckit` mode for that specific page

**Template processing:**

1. Parse all spec-kit artifacts in the spec directory to build a placeholder context:
   - Read `spec.md` → extract `{{title}}`, `{{user_stories}}`, `{{user_story_1}}` ... `{{user_story_N}}`, `{{functional_requirements}}`, `{{success_criteria}}`, `{{edge_cases}}`, `{{key_entities}}`
   - Read `plan.md` → extract `{{technical_context}}`, `{{project_structure}}`
   - Read `tasks.md` → extract `{{tasks_all}}`, `{{tasks_phase_1}}` ... `{{tasks_phase_N}}`
   - Read `data-model.md` → extract `{{data_model}}`
   - Read `research.md` → extract `{{research}}`
   - For `{{raw:filename.md}}` → read the file as-is from spec directory
   - For `{{section:filename.md#Heading}}` → extract the section under that heading (up to next same-level heading)

2. Replace all `{{placeholders}}` in the template with extracted content.

3. If a placeholder has no matching content, replace with empty string (do not leave `{{...}}` in output).

4. The result is a markdown document in the legacy page structure — proceed to Step 5 for Confluence conversion.

**Example template** (`.specify/extensions/confluence/templates/business-requirements.md`):

```markdown
# {{title}}

## 1. General Concept
{{user_story_1}}

## 2. Process Details
### 2.1. Mode Switching
{{section:spec.md#User Story 2}}

### 2.2. Accumulation
{{section:spec.md#User Story 3}}

## 3. Redemption Mechanics
{{section:spec.md#User Story 4}}

## 4. Functional Requirements
{{functional_requirements}}

## 5. Availability & Eligibility
{{edge_cases}}

## Notes
{{section:spec.md#Key Entities}}
```

**Display mode in push plan:**

```
Files to push (mode: legacy):

  spec.md        → "Business Requirements"  (CHANGED, template: business-requirements.md)
  plan.md        → "Technical Plan"         (unchanged, skip)
  tasks.md       → "Tasks by Team"          (CHANGED, template: tasks-by-team.md)
  data-model.md  → "Database Schema"        (CHANGED, no template → speckit mode)

Proceed? (y/n)
```

### 5. Convert Markdown to Confluence Storage Format

For each file to push, convert markdown (either raw from speckit mode, or template output from legacy mode) to Confluence XHTML storage format.

**Conversion rules:**

1. **Headings**: `# H1` → `<h1>H1</h1>`, etc.
2. **Paragraphs**: Blank-line-separated text → `<p>text</p>`
3. **Bold/Italic**: `**bold**` → `<strong>bold</strong>`, `*italic*` → `<em>italic</em>`
4. **Lists**: `- item` → `<ul><li>item</li></ul>`, `1. item` → `<ol><li>item</li></ol>`
5. **Links**: `[text](url)` → `<a href="url">text</a>`
6. **Code blocks**:
   ````
   ```python
   code
   ```
   ````
   →
   ```xml
   <ac:structured-macro ac:name="code">
     <ac:parameter ac:name="language">python</ac:parameter>
     <ac:plain-text-body><![CDATA[code]]></ac:plain-text-body>
   </ac:structured-macro>
   ```

7. **Inline code**: `` `code` `` → `<code>code</code>`

8. **Tables**:
   ```
   | Col1 | Col2 |
   |------|------|
   | A    | B    |
   ```
   →
   ```xml
   <table>
     <thead><tr><th>Col1</th><th>Col2</th></tr></thead>
     <tbody><tr><td>A</td><td>B</td></tr></tbody>
   </table>
   ```

9. **Blockquotes**: `> text` → `<blockquote><p>text</p></blockquote>`

10. **Horizontal rules**: `---` → `<hr/>`

11. **Task lists**: `- [ ] item` → Confluence task list macro:
    ```xml
    <ac:task-list>
      <ac:task><ac:task-status>incomplete</ac:task-status><ac:task-body>item</ac:task-body></ac:task>
    </ac:task-list>
    ```

12. **Images**: `![alt](url)` → `<ac:image><ri:url ri:value="url"/></ac:image>`

13. **Frontmatter**: Strip YAML frontmatter (between `---` markers) before conversion

14. **HTML comments**: Strip `<!-- ... -->` if `strip_html_comments` is true in config

**Footer injection** (if `conversion.add_source_footer` is true):
Append to the end of converted content:
```xml
<ac:structured-macro ac:name="panel">
  <ac:parameter ac:name="borderColor">#ccc</ac:parameter>
  <ac:rich-text-body>
    <p><em>{footer_text}</em></p>
    <p><small>Last updated: {timestamp} | Source: specs/{spec_name}/{filename}</small></p>
  </ac:rich-text-body>
</ac:structured-macro>
```

### 5. Push to Confluence

For each file, determine whether to create or update.

**If `confluence_id` exists in config or mapping (UPDATE):**

First, fetch current page to get version number:
```
Tool: {mcp_server}/confluence_get_page
Parameters:
  - pageId: "{confluence_id}"
```

Then update:
```
Tool: {mcp_server}/confluence_update_page
Parameters:
  - pageId: "{confluence_id}"
  - title: "{resolved_title}"
  - body: "{converted_xhtml}"
  - version: {current_version + 1}
```

**If no `confluence_id` (CREATE):**

First, find the parent page ID (root_page):
```
Tool: {mcp_server}/confluence_search
Parameters:
  - query: "title = \"{root_page}\" AND space = \"{space.key}\""
```

Then create:
```
Tool: {mcp_server}/confluence_create_page
Parameters:
  - spaceKey: "{space.key}"
  - title: "{resolved_title}"
  - body: "{converted_xhtml}"
  - parentPageId: "{root_page_id}"
```

Store the returned page ID.

### 6. Apply Labels

Add the managed label to each pushed page:

```
Tool: {mcp_server}/confluence_add_label
Parameters:
  - pageId: "{page_id}"
  - label: "{freeze.label}"
```

### 7. Update Mapping and Config

**Update `confluence-mapping.json`:**

```json
{
  "last_sync": "2026-03-11T15:00:00Z",
  "direction": "push",
  "push_mode": "legacy",
  "space": "ENG",
  "spec": "001-my-feature",
  "pages": [
    {
      "source": "spec.md",
      "confluence_id": "12345678",
      "title": "My Feature - Specification",
      "url": "https://confluence.your-company.com/pages/viewpage.action?pageId=12345678",
      "version": 43,
      "checksum": "sha256:def456...",
      "last_pushed": "2026-03-11T15:00:00Z",
      "mode": "legacy",
      "template": "business-requirements.md"
    }
  ]
}
```

**Update `confluence-config.yml`:**
For any newly created pages, write back the `confluence_id` into the config file so subsequent pushes know to update rather than create.

### 8. Display Summary

```
=====================================================
  Confluence Push Complete
=====================================================

  Space: ENG
  Spec:  001-my-feature
  Mode:  legacy (template-based)

  Pages pushed: 3

    UPDATED  spec.md → "My Feature - Specification"
             https://confluence.your-company.com/pages/viewpage.action?pageId=12345678
             (v42 → v43)

    UPDATED  tasks.md → "My Feature - Tasks"
             https://confluence.your-company.com/pages/viewpage.action?pageId=12345679
             (v31 → v32)

    CREATED  data-model.md → "My Feature - Data Model"
             https://confluence.your-company.com/pages/viewpage.action?pageId=12345680
             (new page)

  Skipped: 1 (unchanged)
    plan.md — no changes since last push

  Mapping saved: specs/001-my-feature/confluence-mapping.json

  Next steps:
    - Verify pages in Confluence
    - Run /speckit.confluence.freeze to lock pages (if not yet frozen)
=====================================================
```

### 9. Dry Run Mode

If `--dry-run` is specified, perform all steps except actual API calls. Instead, display:
- Which files would be pushed
- Whether each would be CREATE or UPDATE
- The converted XHTML (first 50 lines) for review
- Estimated number of API calls

## Title Resolution

The `title_template` in config supports these variables:
- `{feature_name}` — extracted from spec.md H1 heading or spec directory name
- `{spec_name}` — the spec directory name (e.g., "001-my-feature")
- `{date}` — current date in YYYY-MM-DD format

Example: `"{feature_name} - Specification"` → `"My Feature - Specification"`

## Error Handling

- **Page not found (404)**: If `confluence_id` exists but page is deleted, treat as CREATE and warn user
- **Permission denied (403)**: Report which user/token lacks access and suggest checking Confluence permissions
- **Conflict (409)**: Page was modified in Confluence since last sync. Show diff and ask user whether to overwrite or pull first
- **Rate limiting (429)**: Wait and retry with exponential backoff (max 3 retries)

## Notes

- Push is idempotent: running it twice with no local changes results in no Confluence updates
- The checksum-based change detection avoids unnecessary API calls
- Frontmatter is always stripped before conversion (never published to Confluence)
- The footer helps Confluence readers understand the page is managed externally

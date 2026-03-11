---
description: "Set read-only restrictions on managed Confluence pages"
tools:
  # Server name is configurable via mcp_server in confluence-config.yml (default: "atlassian")
  - '{mcp_server}/confluence_get_page'
  - '{mcp_server}/confluence_update_page'
  - '{mcp_server}/confluence_add_label'
  - '{mcp_server}/confluence_search'
---

# Freeze Confluence Pages

This command sets page-level editing restrictions on all Confluence pages managed by spec-kit. After freezing, only specified users/groups can edit the pages. Everyone else has read-only access.

Use this after initial push to prevent external edits and ensure spec-kit remains the single source of truth.

## Prerequisites

1. MCP server providing Confluence tools configured and running
2. Confluence configuration with page mappings (pages must have `confluence_id`)
3. The MCP server user must have **space admin** or **page restriction** permissions

## User Input

$ARGUMENTS

Accepts optional arguments:
- `--spec <name>` — which specification's pages to freeze
- `--unfreeze` — remove restrictions instead of adding them
- `--dry-run` — show what would be frozen without making changes
- `--status` — show current freeze status of all managed pages

If no arguments, freezes all mapped pages for the detected spec.

## Steps

### 1. Load Configuration

Load `confluence-config.yml` and validate:
- `freeze.enabled` should be true (warn if false and user didn't explicitly run this command)
- `freeze.allowed_users` and/or `freeze.allowed_groups` should be configured
- At least one page must have `confluence_id`

If `allowed_users` is empty, warn:

```
WARNING: No allowed_users configured in confluence-config.yml.
         Freezing pages will make them uneditable by everyone (including spec-kit).
         Configure freeze.allowed_users first, or proceed with --force.
```

### 2. Collect Pages to Freeze

Gather all pages with `confluence_id` from:
- Standard pages in `pages` section (spec, plan, tasks, data-model, research)
- Extra pages in `extra_pages` section
- Any additional pages found in `confluence-mapping.json`

### 3. Check Current Restrictions (--status mode)

If `--status` is specified, for each page fetch current state and display:

```
Freeze Status (001-limit-booster)

  Page                                    Confluence ID   Frozen   Label
  "Limit Booster - Specification"         12345678        YES      managed-by-speckit
  "Limit Booster - Technical Plan"        12345679        YES      managed-by-speckit
  "Limit Booster - Tasks"                 12345680        NO       (missing)
  "Limit Booster - Data Model"            12345681        NO       (missing)

Frozen: 2/4
```

Exit after displaying status.

### 4. Apply Page Restrictions

For each page, set editing restrictions.

**Confluence page restrictions are set via the REST API:**

The MCP server should support setting restrictions. If the available tools don't directly support restrictions, use the page update mechanism to set them.

**For each page:**

1. Fetch current page to confirm it exists:
```
Tool: {mcp_server}/confluence_get_page
Parameters:
  - pageId: "{confluence_id}"
```

2. Apply restrictions by updating page properties.

The restriction model in Confluence:
- **Read restrictions**: Who can view (we leave this open — everyone can read)
- **Edit restrictions**: Who can edit (we restrict this)

For edit restrictions, allow only:
- Users listed in `freeze.allowed_users`
- Groups listed in `freeze.allowed_groups`

If the MCP server provides a direct restriction tool, use it. Otherwise, use the Confluence REST API pattern through available tools:

```
Restriction payload:
{
  "operation": "update",
  "restrictions": {
    "user": [{"type": "known", "username": "svc-speckit"}],
    "group": [{"type": "group", "name": "spec-kit-editors"}]
  }
}
```

3. Add the managed label:
```
Tool: {mcp_server}/confluence_add_label
Parameters:
  - pageId: "{page_id}"
  - label: "{freeze.label}"
```

4. Optionally, add a notice banner to the page content. Prepend to the page body:
```xml
<ac:structured-macro ac:name="note">
  <ac:rich-text-body>
    <p><strong>This page is managed by spec-kit.</strong> {freeze.lock_message}</p>
  </ac:rich-text-body>
</ac:structured-macro>
```

This requires fetching current content and updating with the banner prepended (only if not already present).

### 5. Unfreeze (--unfreeze mode)

If `--unfreeze` is specified, reverse the process:

1. Remove edit restrictions (set to "no restrictions" — anyone in space can edit)
2. Remove the `managed-by-speckit` label
3. Remove the notice banner from page content (if it was added)

Display:

```
Unfreezing pages for 001-limit-booster...

  UNFROZEN  "Limit Booster - Specification"    (restrictions removed, label removed)
  UNFROZEN  "Limit Booster - Technical Plan"   (restrictions removed, label removed)
  UNFROZEN  "Limit Booster - Tasks"            (was not frozen, skipped)

Pages unfrozen: 2 | Skipped: 1
```

### 6. Update Configuration

After freezing, update `confluence-config.yml`:
```yaml
freeze:
  enabled: true  # Set to true after successful freeze
```

### 7. Display Summary

**Freeze summary:**

```
=====================================================
  Confluence Pages Frozen
=====================================================

  Spec: 001-limit-booster

  Frozen pages: 4

    FROZEN  "Limit Booster - Specification"     (12345678)
    FROZEN  "Limit Booster - Technical Plan"     (12345679)
    FROZEN  "Limit Booster - Tasks"              (12345680)
    FROZEN  "Limit Booster - Data Model"         (12345681)

  Restrictions:
    Edit allowed for:
      Users:  svc-speckit
      Groups: spec-kit-editors
    Read: unrestricted (everyone can view)

  Label: "managed-by-speckit" applied to all pages

  Next steps:
    - Verify restrictions in Confluence (Space Admin > Page Restrictions)
    - Use /speckit.confluence.push to update content (allowed user required)
    - Use /speckit.confluence.freeze --status to check freeze status
    - Use /speckit.confluence.freeze --unfreeze to remove restrictions
=====================================================
```

## Notes

- Freeze only affects edit permissions; read access is never restricted
- The service account used by MCP must be in `allowed_users` to allow future pushes
- Freezing is idempotent: running it twice produces the same result
- Child pages are NOT automatically frozen; add them to `extra_pages` if needed
- Space admins can always override page restrictions in Confluence UI

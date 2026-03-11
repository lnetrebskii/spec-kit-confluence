---
description: "Show differences between local spec-kit files and Confluence pages"
tools:
  # Server name is configurable via mcp_server in confluence-config.yml (default: "atlassian")
  - '{mcp_server}/confluence_get_page'
---

# Diff Spec-Kit vs Confluence

This command compares local spec-kit markdown files with their corresponding Confluence pages. Use this to detect drift between spec-kit (source of truth) and Confluence.

## Prerequisites

1. MCP server providing Confluence tools configured and running
2. Confluence configuration with page mappings
3. At least one page must have `confluence_id` set (via previous push or pull)

## User Input

$ARGUMENTS

Accepts optional arguments:
- `--spec <name>` — which specification to diff
- `--file <path>` — diff a single file (e.g., `spec.md`)
- `--all` — diff all mapped artifacts
- `--summary` — show only changed/unchanged status, no content diff

If no arguments, diffs all mapped artifacts for the detected spec.

## Steps

### 1. Load Configuration and Detect Spec

Load `confluence-config.yml` and determine spec directory (same logic as push/pull commands).

Load `confluence-mapping.json` if it exists for checksum data.

### 2. Determine Files to Diff

Collect all mapped artifacts that have a `confluence_id` (either in config or mapping).

Skip artifacts without `confluence_id` — they have never been synced and cannot be diffed.

### 3. Fetch Current Confluence Content

For each mapped artifact, fetch the current page:

```
Tool: {mcp_server}/confluence_get_page
Parameters:
  - pageId: "{confluence_id}"
```

### 4. Convert Confluence to Markdown

Convert the fetched Confluence storage format (XHTML) back to markdown using the same conversion rules as the pull command. This produces a "Confluence-side markdown" for comparison.

### 5. Normalize Both Sides

Before comparing, normalize both local and Confluence-side markdown:
- Trim trailing whitespace from each line
- Normalize line endings to LF
- Remove frontmatter from local file (between `---` markers)
- Remove the spec-kit footer from Confluence-side (if `add_source_footer` was used)
- Collapse multiple blank lines to a single blank line

### 6. Compute and Display Diff

For each artifact, compare normalized local vs normalized Confluence content.

**If `--summary` mode:**

```
Confluence Diff Summary (001-limit-booster)

  spec.md        CHANGED   (local: 142 lines, confluence: 138 lines, +12 -8)
  plan.md        IN SYNC
  tasks.md       CHANGED   (local: 89 lines, confluence: 75 lines, +20 -6)
  data-model.md  LOCAL ONLY (no confluence_id — never pushed)

Changed: 2 | In sync: 1 | Local only: 1
```

**If full diff mode (default):**

For each changed file, display a unified diff:

```
=== spec.md vs Confluence "Limit Booster - Specification" ===

--- Confluence (v43, updated 2026-03-10)
+++ Local (spec.md, modified 2026-03-11)

@@ -15,7 +15,9 @@
 ### User Story 1 - Mode Switching (Priority: P1)

-Client can switch between Classic and Limit Booster modes.
+Client can switch between Classic and Limit Booster modes
+via the mobile app loyalty screen (Bonos tab).
+Switching takes effect immediately after client confirmation.

 **Acceptance Scenarios**:
@@ -42,6 +44,12 @@
+### Edge Cases
+
+- What happens when client switches mode during active payout period?
+- How does system handle switch if there is pending cashback calculation?
```

### 7. Detect Confluence-Side Changes

If `confluence-mapping.json` exists with a previous `checksum`, also check if Confluence was modified since last push:

1. Compute checksum of fetched Confluence content
2. Compare with stored checksum from last push
3. If different: Confluence was edited externally (despite freeze)

Flag this prominently:

```
  WARNING: tasks.md — Confluence page was modified externally!
           Last pushed: 2026-03-10T14:00:00Z
           Confluence modified: 2026-03-11T09:30:00Z by user@company.com
           Consider pulling changes or re-pushing to overwrite.
```

### 8. Display Summary

```
=====================================================
  Confluence Diff Complete
=====================================================

  Spec: 001-limit-booster

  Results:
    CHANGED     spec.md        (+12 -8 lines)
    IN SYNC     plan.md
    CHANGED     tasks.md       (+20 -6 lines)
    LOCAL ONLY  data-model.md

  Warnings:
    tasks.md was modified in Confluence since last push!

  Next steps:
    - Run /speckit.confluence.push to update Confluence
    - Run /speckit.confluence.pull --file tasks.md to pull Confluence changes
=====================================================
```

## Notes

- Diff is read-only: it never modifies local files or Confluence pages
- The conversion from Confluence storage format back to markdown may not be perfectly round-trip (formatting differences are expected); focus on content changes, not whitespace
- For large pages, diff output may be truncated; use `--file` to see full diff for a specific artifact

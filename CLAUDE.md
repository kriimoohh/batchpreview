# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Moodle local plugin (`local_batchpreview`) that enables batch preview and modification of Collaborate or BigBlueButton room names based on course categories. The plugin allows administrators to preview changes, edit the generated names, and either generate SQL for manual execution or apply the changes directly to the database via an AJAX endpoint.

See `README.md` for full end-user and architecture documentation (in French).

## Architecture

### Core Components

**Entry Points:**
- `index.php` - Main form interface for category selection and configuration
- `preview.php` - Preview page showing affected rooms and generated SQL
- `apply.php` - AJAX (JSON) endpoint that directly applies edited room names to the database inside a transaction
- `lib.php` - Plugin navigation integration

**Form System:**
- `classes/form/category_form.php` - Moodle form for user input with validation
- Handles category ID, system type (Collaborate/BigBlueButton), prefix/suffix customization, and display options

**Output System (currently unused by the active flow):**
- `classes/output/preview_renderer.php` - Template-based rendering system
- Contains `preview_table` and `sql_generator` classes for data presentation
- Templates in `templates/` directory (mustache format)
- `preview.php` currently renders the table and SQL block directly via `html_writer`/`html_table` instead of these classes; kept as legacy/reusable code, not wired into the active flow.

**Frontend:**
- `js/preview_direct.js` - Vanilla JS (no jQuery), loaded by `preview.php` via `$PAGE->requires->js()`. Handles "Apply changes" AJAX call to `apply.php`, plus copy/download SQL.
- `amd/src/preview.js` - AMD module (jQuery) with similar logic; currently NOT loaded (the `js_call_amd` call is commented out in `index.php`). Kept as legacy/alternative.
- `styles/styles.css` - Custom styling

**Internationalization:**
- `lang/en/local_batchpreview.php` - English language strings
- `lang/fr/local_batchpreview.php` - French language strings

### Data Flow

1. User selects category ID, system type (Collaborate/BigBlueButton), and naming options in form (`category_form.php`)
2. Form validation checks category existence and table existence against database
3. `index.php` redirects to `preview.php` with the validated parameters as a query string
4. Preview page (`preview.php`) queries rooms in the category hierarchy via `get_preview_data()` and computes the new name for each room
5. Results are rendered directly via `html_writer`/`html_table` (one editable text input per new name)
6. SQL generation (`generate_sql_code()`) creates both verification SELECT and UPDATE queries (MySQL, with CONCAT for name formatting)
7. `js/preview_direct.js` handles client-side copy/download of the SQL, and the "Apply changes" button
8. "Apply changes" sends the (possibly edited) room names to `apply.php` via AJAX, which validates and applies them in a single Moodle transaction (all-or-nothing)

### Database Queries

The plugin uses SQL to find rooms (Collaborate or BigBlueButton) in category hierarchies:
- Searches by category path patterns (`%/categoryid/%`, `%/categoryid`, or `cat.id = categoryid`)
- Joins `mdl_collaborate` or `mdl_bigbluebuttonbn`, `mdl_course`, and `mdl_course_categories` tables
- Generates UPDATE statements with CONCAT for name formatting

### Security Model

- Requires `moodle/site:config` capability (site admin) on every entry point, enforced via `require_login()` + `require_capability()`
- `system_type` validated against a whitelist (`collaborate`, `bigbluebuttonbn`) on `index.php`, `preview.php`, and `apply.php`
- Form/URL validation prevents invalid category IDs; prefix/suffix are truncated to 100 chars and apostrophe-escaped before SQL generation
- SQL generation includes safety warnings and verification queries, for manual DBA execution
- `apply.php` additionally: enforces `require_sesskey()` (CSRF, accepts `X-Sesskey` header for AJAX), runs inside a delegated transaction with full rollback on any error, re-validates each room belongs to the target category (anti-IDOR), and limits new names to 255 chars

## Plugin Structure

```
local_batchpreview/
├── classes/
│   ├── form/category_form.php          # Main input form
│   └── output/preview_renderer.php     # Template rendering (unused by active flow)
├── amd/src/preview.js                  # Legacy AMD frontend (not loaded)
├── js/preview_direct.js                # Active frontend (vanilla JS)
├── lang/[en|fr]/local_batchpreview.php # Localization
├── styles/styles.css                   # Custom CSS
├── templates/                          # Mustache templates (unused by active flow)
├── index.php                          # Main entry point
├── preview.php                        # Preview/results page + SQL generation
├── apply.php                          # AJAX endpoint to apply changes directly
├── lib.php                            # Navigation integration
└── version.php                        # Plugin metadata
```

## Development Commands

Since this is a Moodle plugin, standard Moodle development practices apply:

**Plugin Installation/Upgrade:**
```bash
# Navigate to Moodle root and run upgrade
php admin/cli/upgrade.php
```

**Cache Clearing:**
```bash
# Clear Moodle caches after code changes
php admin/cli/purge_caches.php
```

**Language String Debugging:**
- Enable developer mode in Moodle admin settings
- Language debugging shows missing/unused strings

## Key Functions

**`get_preview_data()` in preview.php**
- Core data retrieval function
- Builds category hierarchy queries (Collaborate or BigBlueButton)
- Formats new names based on prefix/suffix and display options

**`get_system_table_info()` in preview.php (duplicated in apply.php)**
- Maps `system_type` (`collaborate`/`bigbluebuttonbn`) to its table name and display name
- Acts as the whitelist for supported systems

**`generate_sql_code()` in preview.php**
- Generates executable MySQL SQL with safety checks
- Creates both verification SELECT and UPDATE queries
- Includes metadata comments and warnings

**`apply.php` main handler**
- Validates JSON payload (`categoryid`, `system_type`, `changes[]`)
- Re-validates each change against the target category and applies it via `$DB->set_field()` inside a delegated transaction

## Security Considerations

- Plugin requires administrator privileges (`moodle/site:config`) on every entry point
- Generated SQL includes extensive safety warnings, for manual DBA execution
- `apply.php` also allows direct application of changes, protected by sesskey, transaction rollback on error, and per-record category re-validation
- Validation prevents injection via category ID, system type, and name length/content parameters
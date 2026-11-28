# Required Submission Files for OJS 3.3

A generic plugin for [Open Journal Systems (OJS)](https://pkp.sfu.ca/software/ojs/) that allows journal editors to enforce mandatory file uploads during article submission.

**[Türkçe](README_TR.md)**

## Why This Plugin?

OJS lets authors skip the file upload step (Step 2) entirely or upload only some of the expected documents. This can lead to incomplete submissions that editors must chase down later, slowing the review process.

**Required Submission Files** solves this by letting editors define which article component types (e.g., Manuscript, Cover Letter, Copyright Form) must be uploaded before a submission can proceed. Authors see a clear panel showing exactly which files are needed and which have been uploaded.

## Features

- **Per-journal configuration** — Editors select required file types from existing article components via the plugin settings.
- **Dedicated upload panel** — A required files section appears above the standard OJS file list on Step 2, with per-genre upload slots.
- **Real-time status badges** — Each required file type shows a clear "Uploaded" or "Not uploaded" status badge.
- **Auto-upload** — Files begin uploading immediately upon selection, matching standard OJS behavior.
- **Persistent error banner** — When required files are missing, a non-dismissible error banner lists exactly which file types are needed.
- **Info banner** — An always-visible banner lists all required file types, turning green when all are satisfied.
- **Bidirectional sync** — Files uploaded via the required panel appear in the standard OJS file list below, and vice versa. Deletions from either section stay in sync.
- **Validation bypass protection** — The plugin resets submission progress when required files are missing, preventing authors from bypassing validation through page refresh or direct URL access.
- **English language fallback** — When the interface language has no translation file, texts appear in English instead of raw `##key##` markers.
- **No external dependencies** — Uses only OJS built-in APIs and standard browser APIs.
- **Multilingual** — Ships with English and Turkish translations.

## Requirements

- OJS 3.3.0 or later
- PHP 7.4 or later

## Installation

### Via Upload (Recommended)

1. Download the latest `.tar.gz` release from the [Releases](../../releases) page.
2. In OJS, go to **Settings > Website > Plugins > Upload A New Plugin**.
3. Upload the `.tar.gz` file and confirm the installation.
4. Enable the plugin under **Generic Plugins**.

### Manual Installation

1. Extract the plugin files to `plugins/generic/requiredFiles/` within your OJS installation.
2. Navigate to **Settings > Website > Plugins**.
3. Find "Required Submission Files" under Generic Plugins and enable it.

## Configuration

1. After enabling the plugin, click **Settings** next to the plugin name.
2. Select the article component types that should be required during submission.
3. Click **Save**.

> **Note:** The component types listed in the settings are managed under **Workflow > Submission > Components**. Use that section to add or modify component types before configuring this plugin.

## Screenshots

**Plugin Settings:**

![Plugin Settings](screenshots/required_files_settings.png)

**Missing Required Files:**

![Missing Files Validation](screenshots/missing_required_files.png)

**OJS Components:**

![OJS Components](screenshots/ojs_components.png)

## Troubleshooting

**New or updated texts still show old values or `##key##` after upgrading:**
Clear the OJS cache (**Administration > Clear Template Cache**) or delete the compiled locale files in `cache/fc-locale-*.php`. The plugin includes automatic cache refresh, but in rare cases (e.g., downgrade then re-install of the same version) a manual clear may be needed.

## License

This plugin is licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE) for details.

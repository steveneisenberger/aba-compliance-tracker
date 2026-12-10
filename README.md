# ACQ Compliance Tracker

Shared tracker for the 129 recurring ACQ requirements (sections 1–9).

| Page | URL | Password |
|---|---|---|
| Team (assignees) | `https://steveneisenberger.github.io/aba-compliance-tracker/` | Team password (shared by everyone) |
| Admin | `https://steveneisenberger.github.io/aba-compliance-tracker/admin/` | Admin password |

- **Admins** set each task's frequency (Monthly, Every 2 months, Quarterly, Every 6 months, Annually, Every 2 years, As needed, Not applicable), owner and next due date, one row at a time or many at once (**Select tasks**). They manage the list of assignees (**People**: add, rename across all tasks, remove) and edit, add or delete tasks.
- **Team members** see every task, filter to their own name, and log completions with a date, their name and an optional note. Next due moves forward one cycle automatically. A completion can be undone for 15 minutes.
- Data lives in a Google Sheet (tabs **Tasks**, **People** and **Log**). The website is only the front end; the Sheet's Apps Script checks passwords, so they never appear in this public repo.
- Do not enter patient names or other PHI in notes.

## One-time setup (about 10 minutes)

Create the Sheet while signed in **only** to the Google account that should own the data (Apps Script picks the wrong account when several are signed in). Or let Claude Code do most of it: see `CLAUDE_CODE_SETUP.md`.

### 1. Google Sheet + Apps Script
1. Create a new Google Sheet named **ACQ Compliance Tracker**.
2. **Extensions › Apps Script.** Delete the starter code, paste all of [`apps-script/Code.gs`](apps-script/Code.gs), click **Save**.
3. Back in the Sheet, reload the page. A **Compliance Tracker** menu appears.
4. **Compliance Tracker › 1. Set up sheet.** Approve the Google permission prompt (it is your own script). 129 tasks load.
5. **Compliance Tracker › 2. Set passwords.** Admin password 10+ characters; team password 8+; they must differ.

### 2. Publish the script as a web app
1. In Apps Script: **Deploy › New deployment › gear icon › Web app**.
2. **Execute as: Me**. **Who has access: Anyone**. Click **Deploy** and copy the **Web app URL** (ends in `/exec`).
3. Paste it into [`config.js`](config.js) in place of `PASTE_WEB_APP_URL_HERE` and commit.

"Anyone" only means the URL is reachable; every request still needs a correct password.

### 3. Turn on GitHub Pages
Repo **Settings › Pages › Build and deployment**: Source **Deploy from a branch**, branch **main**, folder **/ (root)**, **Save**. The site is live in 1–2 minutes.

## Changing things later
- **Change passwords:** run **Compliance Tracker › 2. Set passwords** again. Everyone signed in is asked to sign in again.
- **Edit `Code.gs`:** after pasting new code, use **Deploy › Manage deployments › edit (pencil) › Version: New version › Deploy** so the same URL keeps working. With clasp: `clasp push` then `clasp deploy -i <deploymentId>`.
- **Bulk edits:** you can edit the **Tasks** tab directly (keep the `id` column unchanged). Frequency codes: `M` monthly, `B` every 2 months, `Q` quarterly, `S` every 6 months, `A` annually, `T` every 2 years, `N` as needed, `X` not applicable. Dates are `yyyy-mm-dd`.
- **Audit trail:** the **Log** tab keeps every completion, with an `undone` flag when one was reversed.

## Limits to know
- One shared team password means "Completed by" is self-reported, not verified.
- The code in this repo is public. Data in the Sheet is not.

# Deploy with Claude Code

Paste the prompt below into Claude Code, run from the folder that holds this file.

---

Deploy this ACQ compliance tracker. The code is finished and tested; do not redesign it. Work step by step, show me each command's output, and stop when a step needs me.

1. **GitHub.** Using my logged-in `gh`, create a public repo `steveneisenberger/aba-compliance-tracker` from this folder and push `main` (`gh repo create steveneisenberger/aba-compliance-tracker --public --source . --push`). Turn on GitHub Pages from `main`, root folder (`gh api -X POST repos/steveneisenberger/aba-compliance-tracker/pages -f "source[branch]=main" -f "source[path]=/"`).
2. **clasp.** Install Google's Apps Script CLI (`npm i -g @google/clasp`) and check `clasp --help`, because command names differ between versions. Then stop and tell me to:
   - sign in to my **Woptimize** Google account only (separate Chrome profile or incognito),
   - turn on "Google Apps Script API" at https://script.google.com/home/usersettings,
   - run `clasp login` and pick the Woptimize account.
3. **Create the Sheet and script.** In `apps-script/`, create a new Sheets-bound project titled "ACQ Compliance Tracker" with `apps-script/` as the root. If creating it changed `appsscript.json`, restore it from git (it must keep `"webapp": {"executeAs": "USER_DEPLOYING", "access": "ANYONE_ANONYMOUS"}`). Push `Code.gs` and `appsscript.json`. Print the Sheet's URL.
4. **Stop for me.** I open the Sheet, reload it, run **Compliance Tracker › 1. Set up sheet**, approve the Google permission prompt, then run **2. Set passwords**. Wait until I say done.
5. **Deploy.** Create a web app deployment. Save the deployment ID in `apps-script/DEPLOYMENT.txt`. The URL is `https://script.google.com/macros/s/<deploymentId>/exec`.
6. **Connect the site.** Put that URL in `config.js` (replace `PASTE_WEB_APP_URL_HERE`), commit and push.
7. **Check.**
   - `curl -sL <url>` returns `{"ok":true,"service":"acq-tracker"}`.
   - `curl -sL -H "Content-Type: text/plain" -d '{"action":"list","pw":"wrong"}' <url>` returns `bad_password`.
   - `https://steveneisenberger.github.io/aba-compliance-tracker/` and `/admin/` load (Pages can take 1–2 minutes).
   If the first curl returns a Google sign-in page or "Unable to open file", the Workspace blocks anonymous web apps: tell me to check Admin console › Apps › Google Workspace › Drive and Docs › Sharing settings.
8. Give me the two URLs.

For later code changes: `clasp push`, then redeploy to the **same** deployment ID (`clasp deploy -i <id>` or the update-deployment command in newer clasp) so the URL never changes. Never put passwords in this repo; they live in the script's properties.

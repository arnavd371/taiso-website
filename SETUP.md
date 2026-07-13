# Wiring the signup form to a Google Sheet

1. Create a new Google Sheet (e.g. "TAISO Pilot Signups").
2. In the Sheet, go to Extensions > Apps Script.
3. Delete any starter code and paste in the contents of `apps-script.gs`.
4. Click Deploy > New deployment.
   - Type: Web app
   - Execute as: Me
   - Who has access: Anyone
5. Click Deploy, authorize the script when prompted, and copy the Web app URL it gives you.
6. Open `index.html`, find the line near the bottom:
   `const SCRIPT_URL = "REPLACE_WITH_YOUR_APPS_SCRIPT_URL";`
   and replace the placeholder with the URL you copied.
7. Save, reload the page, and submit the form once to test. A row should appear in your Sheet.

If you ever need to change the sheet it writes to, just make sure the script is bound to the Sheet you want (Extensions > Apps Script is always tied to whichever Sheet you opened it from).

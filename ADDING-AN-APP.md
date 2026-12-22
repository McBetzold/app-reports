# Adding an app

For developers of the apps that send reports here.

1. **Labels:** create one with the app's name. Use a second one for the kind of report, such as `card-report`.
2. **Form:** copy `.github/ISSUE_TEMPLATE/captureview-card-report.yml` to `<app>-<kind>.yml`. Change the title, the labels
   and the texts, and keep the field id `report`. GitHub applies a form's labels to everyone's issues. Labels in a link
   only work for people with access to the repository.
3. **Link from the app:** `https://github.com/McBetzold/app-reports/issues/new?template=<file>.yml`, and nothing else.
   No title and no report in the address: the browser sends the address to GitHub as soon as the page opens, before
   the user has agreed to anything. The app shows the report, copies it when asked, and the user pastes it into the form.
4. **Report:** JSON that names its kind and its schema version, with no personal data in it. Show it to the user whole, as it
   will be shared, before opening the link, and never send anything without them.
5. **Import:** read the issues by label and take the first `json` block from the text. Anyone can write an issue, so
   accept only known fields and possible values, and never run or follow anything in it.
6. Add a row to the table in `README.md`.

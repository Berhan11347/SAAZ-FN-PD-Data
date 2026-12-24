# SAAZ FN P&D Task Web App

## Setup (once)
1. At console.firebase.google.com create a project. Add a **Web app** and copy its config into `index.html`.
2. Authentication → Sign-in method → enable **Email/Password**.
3. Firestore Database → Create (production mode). Paste `firestore.rules` into the Rules tab, **put your email in `owner()`**, Publish.
4. On GitHub create a repository, upload these files, then Settings → Pages → Deploy from branch → `main` / root.
5. Firebase → Authentication → Settings → Authorized domains → add `YOURNAME.github.io`.
6. Open the site, register with your owner email, verify it, reload. Open **Import** and choose your Excel file.

## Users
Colleagues register, verify their email and wait. In **Users** set them to viewer (read), editor (add/edit) or admin.

## How the report counts
- Weekly is Monday to Sunday. Completed tasks count by completion date; open tasks count if requested on or before the period end.
- A completed task with no completion date shows only under "all".
- Tasks with the same category, name and NE are counted once.
- Tick or untick "Count in report" on each sheet to control what is included.

## Notes
- Never upload the Excel file to GitHub. Data lives in Firestore behind the rules.
- Excel formulas are imported as their values and do not recalculate in the app.
- Hidden sheets and staff, leave, attendance and payment sheets are not imported.

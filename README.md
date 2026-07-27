# Internal reports

Internal Cluck University / Customer Education reports not meant for public distribution. Each report has a client-side password gate — a casual-access deterrent only, not real security (the password is visible in page source).

## Reports

| Report | Link |
|---|---|
| ProServe onboarding — LMS & certification analysis | [Open](https://cluckuniversity.github.io/internal-reports/reports/proserve_onboarding_analysis.html) |

## Adding a new report

1. Drop the HTML file into `/reports/`.
2. Add a password gate (copy the `#gate-overlay` / `#gate-content` pattern from an existing report).
3. Add a row to the table above (pattern: `https://cluckuniversity.github.io/internal-reports/reports/FILENAME.html`).
4. Commit and push. GitHub Pages picks up the change automatically.

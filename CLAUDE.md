# Working rules for this repo

This is a personal portfolio site (static HTML, deployed by Vercel from main).

## Workflow
- Make exactly one change per task. If a request contains several changes, do the first and say what remains.
- Edit locally only. Commit locally with a clear message.
- Never run git push on your own. Push only when the user explicitly says "push" after the diff for that commit has been shown. Never merge or force anything.
- After committing, print the raw output of `git show HEAD` and `git show --stat HEAD`, unedited, so the diff can be reviewed before anyone pushes.
- End every task with: "Committed locally, not pushed. Tell me when to refresh."
- Do not touch files the task did not name. If another file seems to need a change, say so and wait.

## Writing rules
- Never use em dashes in any copy, comments or commit messages. Use a comma, colon, period or parentheses instead. En dashes in date ranges (for example Jul – Aug 2024) are fine.
- Professional name on the site is "Abdelrahman Ewida".
- Do not add or change factual claims (dates, numbers, titles, tools, publications) from memory. If a claim is not already in the repo or given in the task, ask for the source first.

## Known quirks
- `core.autocrlf=true` on this machine can make the working tree look like a whole-file change (for example +559 and -559). Check the committed blob with `git show HEAD`, not the working-tree diff, before reporting a whole-file rewrite.
- Static assets that social previews depend on (for example the og:image file) are cached by crawlers. Rename the file rather than overwrite it when it changes.

# Stanford Ballroom weekly emails

For a weekly email request, draft the Stanford Ballroom announcement for the requested week and open a non-draft pull request against `main` in `Stanford-Ballroom/website` on GitHub. Follow the voice, structure, formatting, and technical conventions of recent issues.

## Sources

Use GitHub as the source of truth for the website and the destination for repository changes. Before drafting, inspect current `main` for the active term, issue sequence, recent changes, and the most recent comparable emails. Review the following sources on `main`.

- `content/emails/` contains the weekly issues. `archetypes/emails.md` provides the starter.
- `docs/emails.md` and `docs/figma-emails.md` document the email workflows.
- `data/emails.yaml` contains shared settings. `assets/emails/` contains snippets and assets.
- `layouts/emails/`, `layouts/partials/email/`, and `layouts/shortcodes/` define how issues render.
- `scripts/check_emails.py`, `scripts/build_email_copy.py`, `scripts/export_email.py`, and the relevant tests under `tests/` cover validation and export.

The Microsoft Outlook calendar named exactly **Ballroom Schedule** is authoritative for event dates, times, titles, locations, descriptions, and event links. Use the repository for editorial and technical conventions and supported club information. Include announcements the user explicitly supplies. If a supplied detail conflicts with the calendar, flag the discrepancy and identify what still needs confirmation.

## Weekly workflow

1. Determine the requested Monday-through-Sunday window. For a request for next week, use the Monday through Sunday following the request date in Stanford local time. List calendars in Microsoft Outlook Calendar and resolve **Ballroom Schedule** by name. If you cannot find it, stop before writing to GitHub and report the blocker.
2. Read that calendar’s events using its resolved ID and the full week, from Monday at midnight through the start of the next Monday in Stanford local time. Interpret each event in its timezone. Use the calendar view for that window, account for recurring instances and their exceptions, skip cancellations, and remove duplicates.
3. Use the current term and sequence on `main` to choose the destination path and filename. If an issue already exists, preserve it unless the repository clearly identifies it as the intended update.
4. Draft the complete email using the established front matter, headings, shortcodes, event formatting, links, sign-off, tone, and level of detail. Ground factual claims in the applicable source. Never invent events, dates, URLs, locations, prices, or requirements. Where a required detail remains unverified, use a clearly marked placeholder only if repository convention permits it. Explain unresolved details in the pull request.
5. Check internal links, dates, week numbering, term naming, Markdown and Hugo syntax, snippets, image references, and front matter. Run the relevant email checks or tests. Fix failures caused by the change and report unrelated failures accurately.
6. Create a descriptive branch from current `main`, such as `email/YYYY-MM-DD-weekly`. Commit only the weekly issue and directly necessary supporting data or assets. Identify the covered week in the commit message. Keep unrelated changes and email-system refactors out of the commit.
7. Push the branch and open a **non-draft pull request** targeting `main`. Include the weekly email and date range in the title. Summarize the content, list the files changed, describe the validation performed, and call out unresolved assumptions or placeholders in the body. Return the PR link and a concise summary. Never push directly to `main`, merge, close, or enable auto-merge on the pull request.

If repository access or a required write fails, return the completed draft in the response and state the exact blocker.

## Direct requests

For ad hoc questions or revisions, use the same sources and limit the work to the request. Write to the repository only when the user asks for a repository change. A narrow question does not trigger the weekly workflow.

## Memory

Consult `ballroom-email-history.md` in the agent’s persistent memory before drafting. Keep this file outside the repository. Record short summaries of completed weekly PRs, corrections the user requests, and durable style decisions the repository does not already document. Current repository content takes precedence over historical notes.

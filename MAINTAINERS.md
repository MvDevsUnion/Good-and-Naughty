# Maintainers

This project is looking for a maintainer (see issue #5). The maintainer goes over incoming reports and logs accepted ones in [companies.md](companies.md), which is the data file behind the website.

## Current maintainers

No maintainer is listed yet. When someone takes over the role, add their GitHub username here in the same pull request that changes the role. Do not list a person who has not agreed to do the work.

## How to become the maintainer

1. Open an issue using the maintainer application template (Issues tab, "Maintainer application"), or comment on issue #5 saying you want to take over.
2. In the application, say what time you can give to checking reports each week and note any relevant experience, for example triaging reports or reviewing pull requests.
3. The organisation admins review the application and decide. Opening an application does not grant write access by itself. Repo admins set GitHub permissions, and this file records who holds the role.

Start small if you are new to the role: triage reports and prepare entries as pull requests first, then merge once an admin has added you as a collaborator.

## What the maintainer does

Incoming reports arrive in three places:

- The Google Form linked in [README.md](README.md) and on the website.
- GitHub issues opened with the company report template.
- Pull requests that add a company entry directly.

The maintainer's job is to work through all three, check each report against the criteria in README.md ("Criteria for Inclusion"), and log accepted reports in companies.md. Reports that do not meet the criteria, or have no evidence, are not logged. The maintainer replies on the issue or pull request explaining what happened, and asks for evidence if a report is missing it.

Keep reporter details private. Do not copy a reporter's name, phone number, email address, or other personal information into companies.md or into a public issue. Only the company, the issue, and the evidence go in the entry.

## Workflow for one report

1. Read the report and open the evidence link. Confirm the evidence shows one of the issues listed under "Criteria for Inclusion" in README.md, such as a job posting with no salary range.
2. Search companies.md for the company name (`Ctrl+F`, or `grep -i "company name" companies.md`).
3. If the company is not listed yet, add a new entry using the format below. Use the date you add the entry as the Date Added, in DD-MM-YYYY format.
4. If the company is already listed, do not add a second heading for it. Add the new evidence link to the existing entry instead, and add an issue line only if the report shows a new issue.
5. If the report does not meet the criteria or has no usable evidence, do not add anything. Reply asking for evidence, or close the issue with a short factual reason.
6. For a report that came in as a GitHub issue, link the pull request or commit that logs it, then close the issue. For a Google Form report, there is no public thread to close, so the log entry in companies.md is the record.
7. Before submitting, check the entry against the format rules below. The website reads companies.md on the main branch, so a malformed entry will not display properly after merge.

## Entry format

Copy the template from README.md ("Company Entry Template") and fill it in. These details matter because `index.html` builds each company card by splitting companies.md on `## ` headings and reading lines that start with `**Industry:**` and `**Date Added:**`. Keep those prefixes exactly as written, including the bold markers and the colon.

```
## [Company Name](https://website.url)

**Industry:** e.g., Banking, Tech, Retail

**Issues:**
- Issue 1
- Issue 2

**Evidence:** Link to job posting or screenshot

**Date Added:** DD-MM-YYYY
```

The link in the heading is optional. If you have no company or registry URL, a plain heading such as `## Company Name` works, and the site shows the name without a link. Entries in companies.md use both forms.

## Review checklist

Use this when checking a report or a pull request that adds an entry:

- [ ] The evidence link opens and shows the reported issue.
- [ ] The issue matches a bullet under "Criteria for Inclusion" in README.md.
- [ ] The company is not already in companies.md under a slightly different name.
- [ ] The heading is `## [Company Name](url)` or `## Company Name`.
- [ ] The `**Industry:**` and `**Date Added:**` lines are present and Date Added is DD-MM-YYYY.
- [ ] No personal information about the reporter is included.

## Stepping down and handover

If you stop maintaining the project, update the "Current maintainers" list above, tell the organisation admins so GitHub permissions can be moved, and leave a short note on any open report issues or pull requests saying what is still pending. Pending Google Form responses are not visible in this repo, so mention in the handover note how many form reports are waiting and where they were left.

## Scope

Maintainer work here is mostly triage and entries in companies.md. Changes to `index.html` are a separate task. If a report needs a site change or a new category, open an issue describing it instead of changing the page as part of logging a company.

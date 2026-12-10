---
name: jira-ticket-create
description: Create Jira tickets (bug, story, task, epic) through whatever Jira access the session has, an MCP server, acli or the REST API. Use when the user asks to create, file or draft a Jira ticket, or another skill publishes to a Jira issue tracker.
---
# Create a Jira ticket

## 1. Find the channel

Use the first one that works in this session:

1. A Jira MCP server: its create-issue tool.
2. `acli`: `acli jira auth status` succeeds.
3. The REST API: a site URL plus credentials already in the environment.

When none works, write the draft (step 3) and hand it to the user to file.

## 2. Gather the fields

- **Project key and conventions**: from the repo's `docs/agents/issue-tracker.md` when it exists, else ask.
- **Issue type, required fields, labels and components**: read them from the project through the channel (create metadata, or the type list); they differ per project.
- **Duplicates**: search open tickets for the same summary first; link or comment instead of creating a second one.
- **Parent**: an epic or parent key when the user names one.

Done when every required field of the chosen issue type has a value.

## 3. Write the ticket

**Summary**: under 80 characters, specific and action-oriented ("Add email notification when order ships", not "Email feature").

For every issue type, use the project's fields and the template below to capture each of these once:

- **Problem.** Describe what happens today and why it needs to change.
- **Who is affected.** Name the user, team or stakeholder and how the problem affects them.
- **Acceptance criteria.** State observable outcomes someone can check to decide whether the work is complete.
- **Assumptions.** Record decisions that affect scope or expected behavior. Ask about material unknowns and keep unanswered questions explicit. If none remain, say so.

A ticket may be filed for planning with open questions. Before treating it as ready for In Progress, check that all four details are present and that material questions have answers.

Use file paths when they help the implementer. Omit empty optional sections.

- **Bug**: Summary · Environment (browser/OS, environment, version) · Steps to reproduce (numbered) · Expected · Actual · Logs or screenshots.
- **Story**: As a / I want / So that · Context · Acceptance criteria (Given / When / Then) · Out of scope · Technical notes · Design link.
- **Task**: Objective · Background · Requirements · Approach · Files to change · Testing · Done when (a bulleted list of conditions).
- **Epic**: Overview · Goals · Success metrics (metric, target, baseline) · In scope / Out of scope · Dependencies (ticket keys) · Stories (linked as they are created).

Show the user the summary, fields and description, and wait for a yes before creating.

## 4. Render the description for the channel

Each channel takes one rich-text format. Markdown or wiki markup sent as plain text shows up as literal `##` or `h2.` in the ticket.

| Channel | Format |
|---|---|
| acli | ADF (Atlassian Document Format) JSON in a file, passed with `--description-file` |
| REST API v3 (`/rest/api/3/`) | ADF object in `fields.description` |
| REST API v2, Jira Server / Data Center | wiki markup string |
| MCP server | what the create tool's input schema says |

## 5. Create and report

Create the ticket, then open it once through the channel to confirm the description rendered, and give the user its key and URL.

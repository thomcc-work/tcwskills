---
name: ticgit
disable-model-invocation: true
description: >-
  Inspect or edit tickets in a local TicGit store the user selects. When asked to track a
  task there, keep its tickets current across repositories through verification.
---

# Track work locally with TicGit

Use TicGit only when the user selects it and identifies one existing local store.
Use that store for the whole task, even when the code spans several repositories.
If the user requests TicGit without specifying a store, ask which one to use.
Don't infer a choice from the current directory, an installed tool or existing tickets.

- **Inspection.** Selecting a store or asking about its tickets gives no permission to edit them.
- **Specific edits.** Make only the requested changes.
  Filing a ticket or adding a comment does not start ongoing tracking.
- **Ongoing tracking.** When the user asks to track this task in the selected store, keep its
  tickets current through verification without asking about each update.
  Respect narrower limits, including a request to update only a particular ticket.
  Tracking grants no permission to implement the task or start tracking another one.

Respect read-only requests. Leave tickets unchanged for questions, standalone reviews, proposals
and handoffs unless the user also requests ticket updates.

**Keep tickets local.** Skip sync entirely unless the user explicitly requests it.
`ti sync` pulls and pushes ticket metadata through Git. It does not update GitHub Issues
or Azure DevOps work items. Permission to push code does not authorize `ti sync`.
`ti agent`, `ti --help` and ticket output suggest commands for other workflows.
Skip their checkout, claim and sync steps during routine work, even when collaborating.

## Find the existing store

If the user hasn't selected a store, ask which one to use before running `ti`.
Verify the repository that owns it and run the check and ticket commands from that checkout.
Even `ti list` can create an empty store.
Other tools can use the same database, so check for the TicGit schema and ticket titles first.

```sh
common=$(git rev-parse --git-common-dir) &&
    test -f "$common/git-meta.sqlite" &&
    sqlite3 -readonly "$common/git-meta.sqlite" \
        "SELECT CASE WHEN EXISTS (
             SELECT 1 FROM metadata
             WHERE target_type='project' AND key GLOB 'ticgit:tickets:*:title'
         ) THEN 'tickets' ELSE 'empty' END
         FROM metadata WHERE target_type='project' AND key='ticgit:schema-version';"
```

- `tickets` means the store contains tickets. Closed tickets count even if the open list is empty.
- `empty` means the store exists but has no tickets. A request to track the task or file a ticket
  in this store permits creating the first ticket.
- If the file is absent or the query succeeds with no output, there is no TicGit store.
  Don't create one automatically, even for a requested issue graph.

If `sqlite3` is unavailable, use another read-only SQLite reader.
Even a read-only connection can need permission to create SQLite's `-wal` and `-shm` files.
If the check fails, treat the store as unconfirmed. Don't try `ti` to find out.

Linked worktrees share the common directory. If you're unsure whether your `ti` build supports
that layout, run ticket commands from the main checkout to avoid creating a second store.

If you can't verify or use the store, say what remains unrecorded or unchecked
and continue other requested work using the current plan. Don't automatically install TicGit,
initialize a store or change Git configuration. Never fall back to a remote tracker.

## Keep the task's tickets current

Use these steps only for ongoing tracking.
For example, suppose an import fix spans a parser and a client in separate repositories.
If the user says "track the fix in the parser's TicGit store", keep the ticket there
when you switch to working on the client.

1. **Find the work.** On starting or resuming, use `ti list --open --subissues` and read the
   relevant tickets with `ti show <id> --json`. Check the requirements, comments, dependencies
   and current code before acting. A stale ticket does not override the user's request.
2. **Reuse or create a ticket.** Use the ticket the user named.
   If it's missing or doesn't match, clarify the target instead of substituting another.
   If none was specified, search open and closed work and reuse a matching open ticket.
   If a closed ticket looks relevant, check whether the task is already complete before filing.
   Create a ticket if the work remains untracked.
   Use one ticket for the outcome, affected repositories and how to verify the combined result
   unless the work already spans several tickets or the user asks to split it.
   Use [goal-to-issue-graph](../goal-to-issue-graph/SKILL.md) only on request.
   Tracking a task or drafting a graph does not authorize filing the graph.
3. **Record progress.** Mark the ticket in progress when work starts.
   Comment when a decision, finding or verified step changes what someone should do next.
   If blocked, record what's missing, mark the ticket blocked and link any existing prerequisite.
   Update the state when work resumes.
4. **Record findings that affect the outcome.** Add relevant evidence to the task's ticket.
   Report separate problems in the response unless the user asks to file them.
5. **Close with evidence.** Record the result and the check that established it, including the
   relevant revision when available. Resolve only when all acceptance criteria hold. Leave the
   ticket open if a check is still pending. If the parser tests pass but the client still
   needs an integration test, record both facts. Check a parent's outcome separately and
   close it only if it belongs to the tracked task.

When resuming, delegating or handing off this task, preserve the selected store, ticket IDs,
descriptive titles and the limits of the tracking request.
Agree who will update each ticket when delegating.

## Common commands

Pass an ID or unique prefix on every operation that targets an existing ticket or writeup.
Avoid interactive commands and current-ticket defaults. Check `ti help COMMAND` for the installed
version's flags.
Read back each change to verify the intended ticket or writeup, content and state.
A failed or interrupted write may have succeeded. Inspect the result before deciding whether to retry.

### Find and inspect tickets

```sh
ti list --open --subissues
ti list --all --subissues --search 'import'
ti list --all --subissues --json
ti show <id> --json
ti show <id> --filter .comments
```

Plain `ti list` can truncate results and hides child tickets.
Use `--open` or `--all` to avoid truncation and `--subissues` to include children, even with
`--json` or `--markdown`. JSON includes full IDs, parent links and dependencies.
`ti list` saves the last filters in local session state. If the user prohibits all writes,
avoid it even in an existing store.

Only choose work when authorized. To filter by assignment, use
`ti list --open --assigned <email> --subissues`.
Check blockers and ownership yourself. `ti next` skips children and saves the selected ticket
as current, even with `--json`.
Avoid it and `ti checkout`. A selection or assignment doesn't reserve work for an agent.
An in-progress ticket can be idle. Before reporting a result as accepted, check the supporting
evidence and link to it. A `resolved` state alone doesn't establish that the result works.

### Create and edit tickets

Use [holistic-writing](../holistic-writing/SKILL.md) for new or substantially rewritten titles
and descriptions. Routine progress comments and field changes need no editorial pass.
Use a temporary UTF-8 file with the title on the first line and the description below it.
Pass its path to `-F`. Support for reading stdin with `-F -` varies by version.
`edit` replaces both fields. Include the existing description when changing only the title.

```sh
ti new -F ticket.md --id-only
ti new -F child.md --subissue <parent-id> --id-only
ti edit <id> -F ticket.md
```

Use the ID returned by `new`. Create child tickets only if the user asked for them.
Add a dependency only when one result requires another.

### Record progress and dependencies

```sh
ti state in-progress -t <id>
ti comment -t <id> -- "Truncated input leaves the original intact. Full disk still untested."
ti depends <blocker-id> -t <id>
ti state blocked -t <id>
```

Remove an incorrect dependency with `ti depends <blocker-id> -t <id> --remove`.
Check that each prerequisite delivered what the dependent ticket needs.
A closed ticket might be a duplicate or a rejected proposal.

### Change state or assignment

```text
open: new, assigned, in-progress, blocked, review
closed: resolved, wontfix, duplicate, invalid
```

Use `ti state review -t <id>` when ready for review. Once verified, `ti close <id>` resolves the
ticket and records the configured author as `closed_by`.

Use `ti claim -t <id>` only when asked to assign a ticket to the configured author and set
its state to `assigned`. It can reopen a closed ticket or overwrite an in-progress or blocked state.

### Planning fields

Set priority, tags, estimates or milestones only within the requested scope.

```sh
ti priority -t <id> 2
ti tag -t <id> bug parser
ti points -t <id> 3
ti milestone -t <id> v1.0
```

Use the ticket's `spec` field when it is the chosen home for requirements or implementation notes.
Link to a maintained specification instead of duplicating it.

```sh
ti spec -t <id> -F spec.md
ti show <id> --filter .spec
```

### Writeups

Use a writeup when the user requests a versioned draft in TicGit.
An ordinary draft belongs in the response. A request for a draft does not authorize promoting it.
When asked to file actionable work, create a ticket directly.

```sh
ti writeup new --title "Parser cleanup" -F writeup-body.md
ti writeup list
ti writeup show <writeup-id>
ti writeup edit <writeup-id> -F revised-writeup.md
```

For `writeup new`, the file contains only the body. For `writeup edit -F`, the first line is the
updated title and the rest supplies a new body version when present. Use `--body` to replace
just the body. Both `show` and promotion use the latest version by default.
Use `ti writeup show <writeup-id> --all` to inspect earlier versions.

Use `ti writeup link <writeup-id> <ticket-id>` to link a draft to existing work.
Use `ti writeup promote <writeup-id>` to create a new ticket and close the writeup.
Use the returned ticket ID for subsequent work.

## Administration and transfers

Get explicit user direction for initialization, user-map administration and tool or schema upgrades.
Do not run self-update commands.
Imports, metadata transfers and remote issue changes each require an explicit request.
Verify the intended source, destination, audience and scope first.
For remote changes, check the tracker, project or repository, affected items and requested actions.
A Git remote alone doesn't identify the issue tracker.
Keep proprietary details out of external searches, drafts and transfers.
Reading remote issues as context grants no permission to import or publish them.

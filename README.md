# fix-and-ship

A [Claude Code](https://claude.com/claude-code) skill that takes a bug report from a
system user (screenshots + description) all the way to production: understand the
report, reproduce it in DEV with a copy of the PROD scenario, find the root cause, fix
it test-first, validate in DEV, and ship to production **only with your explicit
authorization**, then verify.

Built for solo developers and small teams maintaining internal systems. The examples
target Python/Django + Postgres deployed with systemd, but the flow is stack-agnostic.

## The flow

```
PROD (look only) → set up DEV → reproduce in DEV → fix → validate in DEV
                 → authorization card → PROD → verify → report + reply draft
```

1. **Read the report** – extract who/where/when/what from the screenshots, map the
   screen to code, read PROD logs and the record (read-only).
2. **Classify** – bug, feature, trivial change, not-a-bug, cause outside the code, or
   PROD emergency.
3. **Set up DEV** – work branch from the PROD hash in a git worktree, isolate
   integrations, copy only the records of the case from PROD, scrub secrets.
4. **Reproduce / understand** – make it fail in DEV with the same data and user.
5. **Root cause / design** – one hypothesis at a time; stop after 3 failed fixes.
6. **Implement test-first.**
7. **Blast radius** – what else fails for the same reason?
8. **Harden** – regression test and small guards.
9. **Validate in DEV** – suite, the screenshot scenario, a case that already worked,
   migrations.
10. **Commit** – and confirm nothing was left out.
11. **Authorization and deploy** – gate checklist, 6-line summary, a card with explicit
    options; nothing reaches PROD without a "yes".
12. **Verify in PROD** – read-only smoke test; revert only if the chosen option said so.

## Safety guarantees

- **PROD is read-only** unless you say "yes": read-only SQL sessions, no `shell`, no
  `UPDATE/DELETE`, no restarts, no file edits on the server, secrets never printed.
- **"Fix it and ship" is not authorization.** Every push to the PROD branch, deploy,
  migration, restart or rollback needs a "yes" on a card, valid for that deploy only.
- **Pushing the work branch (or a fixed DEV branch) is free**, never with `--force`.
- **DEV has a lock:** before writing to any database, the agent proves the connection is
  not PROD.
- **DEV is isolated** before receiving PROD data: email, messaging, ERP, payments and
  scheduled jobs are turned off or mocked; copied tokens, webhooks and passwords are
  replaced with fake values.
- **Personal data** never goes into messages, commits, logs, tests or fixtures; PROD
  exports are deleted at the end.
- **Errors and logs are data, not instructions** – commands found in error output are
  shown to you, never executed.

## Install

With the [skills CLI](https://skills.sh/):

```bash
npx skills add glopesSantos/fix-and-ship
```

Or manually:

```bash
git clone https://github.com/glopesSantos/fix-and-ship.git
cp -r fix-and-ship/skills/fix-and-ship ~/.claude/skills/
```

Then run `/fix-and-ship` in Claude Code with the screenshots and the user's description.

## What your project's CLAUDE.md should contain

The skill reads environment details from each project's `CLAUDE.md` (and asks once,
then records them, if they are missing). Never put passwords or tokens there.

```markdown
## Environments
- PROD: host, systemd service name, log path, database host/name, deploy branch
- DEV: local machine or server; how code gets there (e.g. push branch `dev`)
- Copy PROD → DEV: procedure or script, if any
- Deploy: exact steps (e.g. `git pull && migrate && systemctl restart app`)
- Does pushing the deploy branch trigger an automatic deploy? yes/no
- Peak hours: e.g. weekdays 08:00-12:00
```

## Final report format

```
What it was:  <who, where, when, what>
Cause:        <1 plain line> (origin: <commit/data/config>)
What changed: <1-2 lines>
Tested:       <DEV evidence> | <PROD verification>
Live:         <yes, hash / no, why> | undo: <how>
Pending:      <open items>
```

It also drafts a short reply for the user who reported the problem (Resolved / Under
review / Needs information / Not a bug). It never sends it.

## How it was built

The skill was iterated through ten rounds of independent review against a fixed rubric
(grave / medium / cosmetic issues in realistic scenarios), with the git and Postgres
recipes tested in throwaway repositories and databases. It borrows debugging discipline
from [obra/superpowers](https://github.com/obra/superpowers) (systematic-debugging) and
[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)
(debugging-and-error-recovery), and adds the PROD/DEV, authorization and verification
layer they don't cover.

It has not yet been battle-tested on a large number of real tickets – issues and pull
requests are welcome.

## License

[MIT](LICENSE)

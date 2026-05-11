# Git Workflow

This is a solo-maintainer fork of [SamurAIGPT/Vibe-Workflow](https://github.com/SamurAIGPT/Vibe-Workflow), licensed under MIT. We track upstream, layer our own features on top, and never push back to upstream. This document is the playbook — read it before doing anything in git.

> **For Claude Code sessions:** the entire workflow lives here. If something below is unclear or contradicts what the user is asking for, ask before acting. Do not improvise on git topology, branch names, tag formats, push targets, or merge strategies.

---

## Why this topology

The fork at `CRYOMEN/Vibe-Workflow` (`origin`) is **a full backup, not just a publishing point.** Together with the local working clone and the original `upstream`, we have triple redundancy:

| Copy            | What it holds                                                       |
|-----------------|---------------------------------------------------------------------|
| Local clone     | Full history + reflog (~30 days of "undo" for anything you push)   |
| `origin` (fork) | Mirror of every branch and tag we push — including upstream's tags |
| `upstream`      | Public source-of-truth for upstream commits and tags                |

Any one copy lost can be reconstructed from the other two. This is why:
- We **don't** need GitHub-side branch protection rules (beyond a single deletion-block — see Branch protection below).
- We **keep** upstream's tags inside our fork (they're part of the backup).
- We can be relaxed about local force-pushes — reflog covers honest mistakes.

Treat this as the security model when reading the rest of this document.

---

## Repo layout

### Remotes

| Remote     | URL                                                          | Push       |
|------------|--------------------------------------------------------------|------------|
| `origin`   | `https://github.com/CRYOMEN/Vibe-Workflow.git`               | ✅ allowed |
| `upstream` | `https://github.com/SamurAIGPT/Vibe-Workflow.git`            | ❌ blocked |

`upstream` push URL is set to `DISABLED-no-pushes-to-upstream` so accidental `git push upstream <branch>` fails fast. **Never re-enable it.** We are not contributing back.

Verify any time:
```bash
git remote -v
```

### Branches

| Branch       | Role                                                              | Tracks                  |
|--------------|-------------------------------------------------------------------|-------------------------|
| `main`       | Mirror of `upstream/main`. **Never commit here.**                 | `upstream/main`         |
| `main-mod`   | Integration line. Our features merged on top of `main`.           | `origin/main-mod`       |
| `feat/*`     | Per-feature work branches. Branched from `main-mod`.              | `origin/feat/*`         |
| `fix/*`      | Bugfix branches for our own additions. Branched from `main-mod`.  | `origin/fix/*`          |
| `hotfix/*`   | Emergency fixes against the last deployed tag.                    | `origin/hotfix/*`       |

Rule of thumb: **`main` is read-only.** It exists to receive `git pull --ff-only upstream/main`, nothing else.

### Tags

`deploy/YYYY-MM-DD-HHMM` — annotated tags marking snapshots that were deployed to production. Time is in the tag name (24h UTC, no separator) so multiple same-day deploys don't collide. Examples:
- `deploy/2026-05-05-1430` — first deploy of the day
- `deploy/2026-05-05-1715` — same-day redeploy after a fix

Tags are **only** created when an actual deploy happens. They are not housekeeping markers — never tag "just because we merged something" or "as a checkpoint." Wait for the deploy.

**Upstream tags coexist with ours.** `git fetch upstream` brings in upstream's release tags and we keep them — they identify upstream releases inside our backup. They don't collide with `deploy/*` (different prefix). To list only our deploys: `git tag -l 'deploy/*'`. Never run `git push origin --tags` without thinking — it would mirror upstream's tag set onto the fork (which is fine, just be intentional about it).

### Branch protection (minimum only)

In GitHub Settings → Branches, only one rule should be set on `main` and `main-mod`:
- **Block deletion of the branch.**

Force-push, direct push, deletion of *other* branches, and tag operations are all unrestricted. The triple redundancy (local reflog + fork + upstream) covers actual recovery; the deletion-block exists purely as a safety net against an accidental "delete branch" click in the GitHub UI. If a collaborator is ever invited to the project, revisit the whole question.

---

## Daily workflows

### 1. Sync upstream into `main`

Run this whenever you want to pull the latest upstream changes. Safe to run anytime — `main` only fast-forwards.

```bash
git fetch upstream
git checkout main
git merge --ff-only upstream/main
git push origin main          # mirror to fork (optional but cheap)
```

If `--ff-only` fails, **stop**. It means someone (or some past mistake) committed directly to `main`. Investigate before doing anything else; do not `--no-ff` your way around it.

### 2. Bring upstream changes into `main-mod`

After syncing `main`, fold upstream into our integration line:

```bash
git checkout main-mod
git merge main
# resolve any conflicts (rerere usually replays prior resolutions automatically)
git push origin main-mod
```

If conflicts feel large or risky, branch off first: `git checkout -b chore/sync-upstream-YYYY-MM-DD main-mod`, do the merge there, verify build/tests, then merge back into `main-mod`.

### 3. Start a feature

```bash
git checkout main-mod
git pull --ff-only origin main-mod
git checkout -b feat/<short-kebab-name>
```

Work in small, themed commits. Push early so the fork has a backup:
```bash
git push -u origin feat/<short-kebab-name>
```

### 4. Finish a feature (land into `main-mod`)

```bash
git checkout main-mod
git pull --ff-only origin main-mod
git merge --no-ff feat/<name> -m "Merge feat/<name> into main-mod

<bullet summary of what landed>"
git push origin main-mod
```

`--no-ff` is mandatory — it preserves the feature branch as a visible bubble in `git log --graph`, making it easy to revert one feature without disturbing others (see "Surgical revert" in §6).

After merging, **keep the feature branch alive on `origin` until the next `deploy/*` tag** — this is the quick-revert path if the feature turns out bad in production. Once a deploy without that feature is live and stable, the feature branch can be deleted (`git branch -d feat/<name>` locally + `git push origin --delete feat/<name>` remotely). Or just leave it; branches are cheap.

### 5. Tag a deploy

**Only when an actual deploy is going out.** Generate the timestamp at deploy time, not earlier:

```bash
TS=$(date -u +%Y-%m-%d-%H%M)        # UTC, e.g. 2026-05-05-1430
git checkout main-mod
git pull --ff-only origin main-mod
git tag -a "deploy/$TS" -m "Deploy $TS

<what's in this deploy: features, fixes, upstream sync range>"
git push origin "deploy/$TS"
```

Annotated tags (`-a`) carry the message; lightweight tags do not. Always annotated.

### 6. Rollback to a previous deploy

If a deploy is bad, redeploy the last good tag — do **not** revert commits in a panic.

```bash
git checkout deploy/2026-05-05-1430   # detached HEAD on the known-good snapshot
# rebuild & redeploy from this commit
```

The commit history of `main-mod` doesn't change — only what's deployed does. Now decide: surgical revert, or fix forward.

#### Surgical revert of a deployed feature

When the bad deploy was caused by **one specific feature** and we want to remove it cleanly (rather than fix it in place), `--no-ff` lets us extract the whole feature in one move:

```bash
git log --merges --oneline -10            # find the merge commit of the bad feature
git checkout main-mod && git pull --ff-only origin main-mod
git revert -m 1 <merge-sha>               # one revert commit that undoes the whole feature bubble
git push origin main-mod
```

Then tag a new deploy `deploy/YYYY-MM-DD-HHMM` and ship.

The `-m 1` flag tells git "the first parent of this merge is the line we're staying on" — i.e., revert what came IN from the feature, keep `main-mod`'s other commits untouched.

This works precisely because we always merge with `--no-ff`. Squash-merging or rebase-merging would break it, which is why §4 forbids them.

#### Fix forward (the feature is wanted, just buggy)

See §7. Branch off the last good `deploy/*` tag, fix, deploy from the hotfix branch, then back-merge into `main-mod`.

### 7. Hotfix against the deployed snapshot

```bash
git checkout -b hotfix/<short-name> deploy/<last-good-tag>
# fix
git push -u origin hotfix/<short-name>

# deploy from the hotfix branch directly, then tag
TS=$(date -u +%Y-%m-%d-%H%M)
git tag -a "deploy/$TS" -m "Hotfix deploy: <summary>"
git push origin "deploy/$TS"

# fold the fix back into main-mod so future deploys carry it
git checkout main-mod
git pull --ff-only origin main-mod
git merge --no-ff hotfix/<short-name>
git push origin main-mod
```

Notice: the deploy happens **before** the merge into `main-mod`. In an emergency, fixing prod is the priority; the back-merge is administrative cleanup that follows.

---

## Conflict resolution

`rerere` (reuse recorded resolution) is enabled in this clone:
```bash
git config rerere.enabled true
git config rerere.autoUpdate true
```

This means: the first time you resolve a conflict between two given hunks, git remembers it. Next time the same conflict appears (e.g. re-merging upstream after another change), it auto-resolves. Just run `git status` after a merge — files may already be marked clean.

Verify rerere is on:
```bash
git config --get rerere.enabled
```

Always inspect the auto-resolved hunks before committing — rerere replays your old resolution byte-for-byte, which is wrong if the surrounding code semantics changed.

---

## Recovery: undoing local mistakes

The triple redundancy from "Why this topology" gives a real safety net. Common screwups and fixes:

**Accidental force-push to `main-mod` / `feat/*`.** Local reflog still has the old HEAD:
```bash
git reflog show main-mod                           # find the old SHA
git push --force-with-lease origin <old-sha>:main-mod
```
Reflog keeps unreachable commits for ~30 days by default. After that, recover from any `feat/*` branches that fed into the lost history (each `feat/*` push captured its tip — this is one reason §4 says keep feat branches around until the next deploy), or from the most recent `deploy/*` tag.

**Accidental branch deletion on `origin`.** Local branch is intact; just re-push:
```bash
git push -u origin <branch>
```
The deletion-block in branch protection only covers `main` and `main-mod`; other branches can still be deleted, accidentally or otherwise.

**Accidental commit on `main`.** `main` is supposed to fast-forward `upstream/main` only. If you committed there, throw the local commits away and resync:
```bash
git checkout main
git reset --hard upstream/main
git push --force-with-lease origin main          # only OK because main is a mirror
```

**Wiped `origin/main-mod` history (worst realistic case).** Local clone still has it. `git push --force-with-lease origin main-mod` from a clean local checkout. If both local and origin lost history, reconstruct from `feat/*` branches + the latest `deploy/*` tag.

The "never force-push to `main-mod`" rule below still stands — these recovery paths are for accidents, not for normal workflow.

---

## Things to NEVER do

- **Never `git push upstream <anything>`.** The push URL is disabled, but don't even try.
- **Never commit to `main`.** It is a one-way mirror of upstream.
- **Never force-push to `main-mod` or any deploy tag.** Recovery is possible via reflog (see above), but it's still the wrong move — fix forward with a new commit instead. Force-push only on private `feat/*` branches that no one else has pulled (in solo work, this is essentially "any feat branch").
- **Never delete a `deploy/*` tag.** Tags are the only durable record of what was actually shipped. If a tag is wrong, add a new one with a corrected message; don't rewrite.
- **Never use `git rebase` on `main` or `main-mod`.** Rebasing branches that have been pushed creates confusion when you switch machines or re-clone. `--no-ff` merges keep the topology readable AND keep surgical-revert possible.
- **Never tag a deploy as a planning step.** Tags follow real deploys, not intent.
- **Never skip hooks (`--no-verify`) or signing flags.** If a hook is failing, fix the underlying issue.
- **Never use date-only deploy tags** (`deploy/2026-05-05`). Always include `HHMM` so a same-day redeploy doesn't collide.
- **Never squash-merge or rebase-merge feature branches into `main-mod`.** Always `--no-ff` merge commits — surgical revert (§6) depends on this.

---

## Things we deliberately don't use (and why)

If a future session is tempted to "harden" the setup, read this first — these were considered and rejected for this project's needs:

- **No GitHub branch protection beyond the deletion-block.** The triple redundancy (local reflog + fork + upstream) already covers every realistic accident. Force-push protection, PR mandates, approval requirements all add friction (slower hotfixes, GitHub-UI dependencies) without catching anything that isn't already recoverable. The single deletion-block is kept because it's a zero-friction safety net against an accidental UI click. If a collaborator is ever invited, revisit the whole question.
- **No Pull Requests for daily work.** This is a solo-maintainer project. PR-based merging adds review friction (and bureaucracy of writing PR descriptions for yourself) without catching anything that local self-review doesn't already catch. Just `git merge --no-ff feat/<name>` directly into `main-mod`. If a collaborator is ever invited, revisit.
- **No Conventional Commits convention.** Free-form commit messages are fine; the discipline of consistent prefixes (`feat:`, `fix:`, etc.) pays off mainly when generating changelogs across many contributors. For solo work it's overhead. Write meaningful messages, but don't chase a format.
- **No `remote.upstream.tagopt = --no-tags`.** Upstream's release tags are part of the backup the fork provides. They don't collide with `deploy/*` (different prefix) and `git tag -l 'deploy/*'` filters them out of any view.
- **No CI/CD on this fork (yet).** To be added when the project actually needs it (e.g., to enforce build-passes before deploy, run linters, or trigger automatic deploys). Until then, deploys happen out-of-band and `deploy/*` tags record what shipped after the fact.
- **Default branch on `origin` is whatever GitHub set initially** (probably `main`). Switching it to `main-mod` is purely cosmetic — it changes what visitors see and what `git clone` checks out, but doesn't affect any local workflow. Leave it alone unless there's a specific reason to switch.

---

## Quick command reference

```bash
# state of the world
git remote -v
git branch -vv
git log --graph --oneline --decorate -20

# sync upstream into main
git fetch upstream && git checkout main && git merge --ff-only upstream/main

# start feature
git checkout -b feat/<name> main-mod && git push -u origin feat/<name>

# land feature (no PR, direct merge)
git checkout main-mod && git merge --no-ff feat/<name> && git push origin main-mod

# deploy tag (UTC timestamp generated at deploy time)
TS=$(date -u +%Y-%m-%d-%H%M)
git tag -a "deploy/$TS" -m "..." && git push origin "deploy/$TS"

# list deploys (newest first)
git tag --sort=-creatordate -l 'deploy/*'

# surgical revert of a deployed feature
git log --merges --oneline -10                     # find the merge commit
git revert -m 1 <merge-sha>
git push origin main-mod

# enable rerere (run once per clone)
git config rerere.enabled true && git config rerere.autoUpdate true
```

---

## When this document is wrong

This is a living contract. If something here doesn't match reality, or if a workflow we're hitting often isn't documented, **update this file** as part of the same commit that introduces the change. Out-of-date workflow docs are worse than no docs.
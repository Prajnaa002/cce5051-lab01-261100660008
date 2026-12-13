# Lab 01 · Git in practice: summary

<!--
How to fill this in
- Replace every TODO. `./scripts/check.sh summary` lists the ones you missed.
- Paste REAL output from your terminal inside the ```text blocks. Trim long output, but don't edit it.
- "In your own words" answers: 2 to 4 sentences that explain why, not only what.
- Commit this file as you go, with a message such as: docs(summary): add step 2
-->

- **Name:** Prajna
- **ID:** 261100660008
- **Repository:** https://github.com/Prajnaa002/cce5051-lab01-261100660008  <!-- https://github.com/<your-username>/cce5051-lab01-<your-id> -->
- **Git version:** git version 2.54.0 (Apple Git-157)  <!-- output of: git --version -->

---

## Step 1 · Commits that tell a story

**`git log --oneline` after step 1:**

```text
prajna@PRAJNAs-MacBook-Air cce5051-lab01-261100660008 % git log --oneline
80d6dd7 (HEAD -> main, origin/main, origin/HEAD) chore: ignore env files
1399324 feat(events): add the open source sprint
32c79f0 fix(events): correct the hackathon title
68a1bf1 Initial commit
```

**`git diff` and `git diff --staged` both showed something different. In your own words, what does each one compare?**
- `git diff`: Shows changes made in my working directory that have not yet been staged.
- `git diff --staged`: Shows changes that I have staged using `git add` and that are ready to be committed.

## Step 2 · A commit hook the whole team shares

**What the hook did with each message** (write *accepted* or *refused*, and the reason it printed):

| Message | Result |
|---|---|
| `added new event` | Refused - commit-msg: "added new event" does not follow our commit rules. Subject: starts with a lower-case letter, no full stop at the end |
| `Feat: add an event` | Refused - commit-msg: "Feat: add an event" does not follow our commit rules. Subject: starts with a lower-case letter, no full stop at the end|
| `feat(events): add a long list of every single event that the cloud club is planning for this term` | Refused - commit-msg: the first line has 97 characters. Keep it to 72 or fewer. |
| `fix(events): sort events by day` | Accepted - follows the required format |

**`git ls-files -s .githooks`:**

```text
100755 e1e99d3ea25f3f8434216868d116e6870f97dfbc 0       .githooks/commit-msg
100755 a579e755fe43c7d890ba6e888ed643473e7fe1bd 0       .githooks/pre-commit
```

**In your own words: why does a teammate who clones your repository not get your hooks automatically, and what one command do they need to run?**
Git does not automatically share hooks stored in the default `.git/hooks` directory because this directory is not tracked by Git. We stored the hooks in the `.githooks` directory, which is committed to the repository. After cloning,they need to run:
`git config core.hooksPath .githooks`

This tells Git to use the shared hooks from the repository.

## Step 3 · A teammate pushes first

**The error `git push` printed when it was rejected:**

```text
To https://github.com/Prajnaa002/cce5051-lab01-261100660008.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/Prajnaa002/cce5051-lab01-261100660008.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. This is usually caused by another repository pushing to
hint: the same ref. If you want to integrate the remote changes, use
hint: 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

**The conflict as Git left it in `events.py` (with the marker lines):**

```text
EVENTS = [
    ("Mon", "Cloud club meetup"),
    <<<<<<< HEAD
    ("Thu", "Placement talk"),
    =======
    ("Wed", "Placement talk, 10 am, Room 101"),
    >>>>>>> c9edd9fa2c38930256d13440891add609877edf5
    ("Fri", "Hackathon kick-off"),
    ("Sat", "Open source sprint"),
]
```

**`git log --oneline --graph -5` after you pushed the merge:**

```text
*   d2608c7 (HEAD -> main, origin/main, origin/HEAD) Merge branch 'main' of https://github.com/Prajnaa002/cce5051-lab01-261100660008
|\  
| * c9edd9f feat(events): add time and room for the placement talk
* | 0af41e6 fix(events): move the placement talk to thursday
|/  
* 1db68c0 docs(summary): add step 2
* 319f2f2 build: share git hooks with the team
```

**In your own words: why was your push rejected, and why did `git pull` stop with a conflict instead of merging on its own?**
Git rejected my push because my teammate had already pushed a new commit to GitHub that was missing in my local repository. Used git pull to download and merge the teammate's changes. Since both of us modified the same line, Git reported a merge conflict. Resolved it manually by keeping both changes and then committed and pushed the merge.

## Step 4 · A pull request

**Link to your merged pull request:** https://github.com/Prajnaa002/cce5051-lab01-261100660008/pull/1

**Who reviewed it, and what did they ask for?** Worked alone and added a docstring explaining what count returns.

**`git log --oneline --graph -5` on main after `git pull`:**

```text
*   4fb8a2c (HEAD -> main, origin/main, origin/HEAD) Merge pull request #1 from Prajnaa002/feature/count
|\  
| * 91e0571 docs(events): explain what count returns
| * 3d179ad feat(events): show how many events there are
|/  
* 4b28027 docs(summary): add step 3
*   d2608c7 Merge branch 'main' of https://github.com/Prajnaa002/cce5051-lab01-261100660008
|\ 
```

## Step 5 · A release, and which workflow you used

**`git show v1.0.0 --stat` (first 12 lines are enough):**

```text
tag v1.0.0
Tagger: Prajna <prajnaa02@gmail.com>
Date:   Sat Dec 12 21:19:19 2026 +0530

Release 1.0.0

commit 56ad0a949bb762b38d413621b3ea8b17b0ca7db4 (HEAD -> main, tag: v1.0.0, origin/main, origin/HEAD)
Author: Prajna <prajnaa02@gmail.com>
Date:   Fri Dec 11 22:48:04 2026 +0530

    docs(summary): add step 4

 LAB01-SUMMARY.md | 13 ++++++++++---
 1 file changed, 10 insertions(+), 3 deletions(-)
```

**Which workflow did this repository follow today: trunk-based development, GitHub flow or GitFlow? Give two facts from your history that show it.**
Followed trunk-based development using GitHub Flow.
Created a short-lived feature/count branch and merged it into main through Pull Request #1.
Created the v1.0.0 release tag directly on the main branch instead of creating a separate release branch.

**A team ships a desktop app once every three months, and shops keep using old versions for a year. Which workflow would you choose for them, and why?**
I would choose GitFlow because the desktop app has scheduled releases every three months, and older versions need to be supported for a year. GitFlow allows separate release branches to stabilize and maintain different versions while new features continue to be developed on the develop branch. This makes it easier to fix bugs and provide updates for older versions without affecting ongoing development.

## Step 6 · Self-check

**Output of `./scripts/check.sh all`:**

```text
== Setup
  [PASS] this folder is a Git repository with a GitHub remote named origin
  [PASS] user.name and user.email are set
  [PASS] git pull is set to merge (pull.rebase false)
== Step 1 · Commits that tell a story
  [PASS] the typo is fixed: events.py says Hackathon kick-off
  [PASS] a fix commit and a feat commit exist
  [PASS] .gitignore lists .env
  [PASS] .env was never committed
== Step 2 · A commit hook the whole team shares
  [PASS] core.hooksPath is .githooks
  [PASS] .githooks/commit-msg is committed as executable (100755)
  [PASS] .githooks/pre-commit is committed as executable (100755)
  [PASS] .gitattributes forces LF line endings for the hooks
  [PASS] README.md tells teammates to run git config core.hooksPath .githooks
  [PASS] commit-msg refuses: added new event
  [PASS] commit-msg refuses a subject longer than 72 characters
  [PASS] commit-msg accepts: fix(events): sort events by day
  [PASS] commit-msg accepts Git's own merge messages
  [PASS] pre-commit refuses a staged .env file
== Step 3 · A teammate pushes first
  [PASS] main has a merge commit that joined two changes to events.py
  [PASS] events.py has no conflict markers left
  [PASS] the resolved line keeps both changes: Thu and Room 101
  [PASS] python3 events.py still runs
== Step 4 · A pull request
  [PASS] main has the merge commit from your pull request
  [PASS] a pull request had at least two commits (your change and the review fix)
  [PASS] events.py has a count function with a docstring
  [PASS] main is the only local branch left
  [PASS] no deleted GitHub branches are still listed (git fetch --prune)
== Step 5 · A release
  [PASS] the tag v1.0.0 exists and is annotated
  [PASS] v1.0.0 is on a commit of main
  [PASS] v1.0.0 is pushed to GitHub
== Whole history
  [PASS] every commit message follows the rules (Git's own Merge/Revert messages are allowed)
  [PASS] nothing left uncommitted
  [PASS] main on GitHub is the same as your main (everything pushed)
== LAB01-SUMMARY.md
  [PASS] no TODO left

33 passed, 0 failed
```

---

## Use of AI tools

<!-- Say which tool you used and for what, or write "None". -->
Used ChatGPT to understand Git concepts, troubleshoot terminal errors and get guidance while completing the lab exercises.
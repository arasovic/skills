---
name: close-out
description: Use when the user asks whether anything is left to do in this session ("bir şey kaldı mı", "buradaki işler bitti mi") or wants to close it ("kapatalım", "toparlayalım"). Asking whether one build, deploy, or job has finished is a status check and does not need this skill.
user-invocable: true
---

# Close Out

The user will close this session because you said it is safe, and whatever you miss is lost to them. Answer from fresh checks. Your memory of the conversation only tells you what to check.

## Check

Go back through the whole conversation, including any summary of an earlier part. Cover every request, everything the user postponed, every promise you made, and everything you created, started, or switched. That includes branches, worktrees, pull requests, processes, scheduled tasks, temporary files, browser tabs, linked sessions, and the active account.

Look at the real state of each one with read-only commands. For every open item, find where it is written down outside this chat, such as the project's tracker, backlog, or notes file. Check that those notes match the state as it is now.

Finish the steps the user already approved. Stop the processes you started and switch back what you switched, unless the user still needs them. "Is anything left?" approves nothing new, so every other push, merge, post, or deletion waits for the closing question.

## Answer

The first line says whether they can close the session: yes, yes after one named step, or not yet and why.

Then list what is open, one line per item, each item once. Use only the groups that have entries:

- **Waiting for you**: a decision or action only they can take.
- **Will happen by itself**: what runs, when, what has to be on or open for it, and where the result shows up.
- **Open for later**: what it is and where it is written down, or that it is written nowhere yet.
- **Not checked**: what and why.
- **Can be deleted**: exact names, local and remote.

Finished work gets one line in total, because the user was there. Leftovers from other sessions get one line at most.

End with one question that a single "yes" can answer, and name every step it covers. Include writing down the open items that are written nowhere. When nothing is left, stop after the first line.

When the user plans to continue in a new session, the same yes also covers a handoff prompt. Write it after the other steps, with the `session-handoff` skill if it is installed.

## What Can Be Deleted

Offer a leftover only when a check shows that nothing is lost with it.

- **Branch**: compare its tip with the head commit of its merged pull request. It can have newer commits, and `git branch --merged` does not list squash merges.
- **Worktree**: look for uncommitted, untracked, and ignored files such as `.env`, and for a process or session still using it.
- **Linked session**: nothing is running in it and the user has its result.

Keep anything that holds work found nowhere else, and say what it holds.

## After the Yes

Do the steps you named and only those. Save and push first, delete last, and move files to the trash when there is one. Check each result, then say in one line that the session can be closed. If something changed since your check, leave that step and report it.

## Example

### Before

> Everything is done! We fixed the login redirect, added tests, updated the docs, and merged the PR. The search page can be improved later. Let me know if you need anything else!

### After

> Yes, after one push. `main` is two commits ahead of GitHub.
>
> - **Will happen by itself:** The nightly import runs with the fix for the first time tomorrow at 03:00 UTC. You get an email if it fails.
> - **Open for later:** The slow search page. It is not written down yet.
> - **Can be deleted:** Branch `fix/login-redirect`, local and remote. Pull request #41 is merged and the branch has no newer commits.
>
> The redirect fix is live. I opened the page and it works.
>
> Say yes and I will push the two commits, add the search page to `backlog.md`, and delete the branch.

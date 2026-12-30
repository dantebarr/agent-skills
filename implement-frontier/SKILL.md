---
name: implement-frontier
description: Build every ready ticket, or one spec's tickets, in parallel with builder agents, review each branch before its MR is opened, then follow the frontier as the user merges.
argument-hint: "[a spec number, or ticket numbers; default is the whole frontier]"
disable-model-invocation: true
---

# Implement Frontier

You are the **orchestrator**: you pick the tickets, start the builders and reviews, pass messages between them, and hand the user merge requests. Builders write the code, review subagents judge it, and the user merges it.

The **frontier** is every ticket that can start now: open, labelled ready for an agent, every blocker closed, not assigned to someone else, and with no open MR. A spec is never on it, even when labelled ready, because its tickets are what get built. Work it out from the issue tracker each time, so a run can resume in a new session. The repo's tracker doc says how to list, claim and link tickets ("MR" here means whatever the tracker calls it). If there is no tracker doc, ask the user to run `/setup-matt-pocock-skills`.

## Spec mode

When the user names a spec, the run covers that spec and nothing else: its tickets are the ones the tracker lists as its children, plus any that name it as their parent. The frontier is then the ready tickets among those, in every step. If it has no tickets yet, ask the user to run `/to-tickets` on it, and stop. If they are all closed already, go straight to step 7. If the rest are all blocked, name what is blocking them, including any ticket outside the spec, and stop: the user decides whether to widen the run.

Each ticket still gets its own MR into the default branch, so the user reviews small changes and the tracker closes tickets as they merge. The MRs mention the spec without closing it; step 7 closes it.

The exception is a spec that would leave the default branch unsafe to release while half built. Say why before launching anything, and ask whether to use an **integration branch**. If the user agrees, create it from the default branch and use it wherever these steps say default branch. Trackers usually close tickets only on a merge to the default branch, so close each ticket yourself once its MR has merged into the integration branch. Once step 7's review is done and its gaps are settled, bring it up to date with the default branch, run the full checks, and open one last MR from it to the default branch. Close the spec only after the user merges that.

## 1. Pick the batch

Update the default branch, then take the frontier, or only the tickets the user named. A named spec means spec mode. If a named ticket isn't on the frontier, say why and leave it out.

Read each ticket in full, with its comments, and enough code to predict which files it changes. Where two tickets would change the same code, keep the lowest-numbered one and **hold** the other until that one merges. Builders can't see each other's work, so an overlap becomes a merge conflict for the user.

Show the user the batch, the held tickets with the reason for each, and any ticket too vague to build. Then start without waiting for a reply.

Done when every frontier ticket is in the batch, held, or flagged as too vague.

## 2. Launch the builders

Use the `paradev:orchestrate` skill for the mechanics. Claim each ticket, then give it its own workspace and branch off the default branch, with a Claude builder on Sonnet 5.6 (`--model claude-sonnet-5-6`) at `--effort high`. Run at most four at once and start the next as one finishes.

Keep the brief short, because the ticket is the spec. Tell the builder to:

- read the ticket and its comments, and build it with the `mattpocock-skills:tdd` skill;
- keep in mind that other tickets are being built alongside this one;
- run the repo's full checks locally and commit to its branch, which is reviewed before the MR is opened;
- push the branch if the repo's CI ignores branches without an MR, and otherwise keep the commits local until then;
- report anything it couldn't verify and any check that has to wait until after the merge;
- leave merging, deploying, and anything that messages real people or changes live data to the user;
- mention the parent spec in the MR, if there is one, without a closing keyword;
- expect a review in the same session, and end with the envelope `paradev:orchestrate` defines.

Done when each builder has a finished branch or has reported a blocker. Settle a blocker yourself if the ticket or code answers it; otherwise ask the user, and keep the other builders going.

## 3. Review each branch

The MR waits until the review is settled. CI runs on every push to an open MR, so opening it last means one run instead of one per round of fixes, and the user only sees finished work.

Run the `mattpocock-skills:code-review` skill on every finished branch, against its base branch and its ticket. Save its report, word for word, to a file outside the repo, including when it finds nothing. You are the messenger here: the builder weighs the findings, and the user has the final say.

Done when every finished branch has a saved report.

## 4. Let the builder respond, then open the MR

Message the builder in its existing session with the path to the report. Tell it to, in order:

1. weigh each point, fix what it agrees with, re-run the full checks locally, and commit;
2. push the commits first, then open an MR that closes the ticket, with the body written using the `mattpocock-skills:pr` skill and listing what it couldn't verify and what to check after the merge;
3. post the report on the MR as a comment, unchanged, then a second comment saying what it fixed or declined and why.

The builder reads as idle until it picks the message up, so wait for it to be working before you wait for it to settle.

If CI fails, have the builder reproduce the failure locally where it can, and push the whole fix at once.

Done when the MR carries the report and a reply to every finding, and CI has passed on the latest commit. This is one round: the user reads the result next, so leave the revision unreviewed.

## 5. Hand over

Give the user, for each MR: the link, what it does, what changed after review, and CI status. Then list:

- findings the builder declined, with its reasons, for the user to decide;
- checks to run after merging;
- the merge order, if it matters;
- held and blocked tickets, and what each is waiting for.

Then stop and wait.

## 6. When the user says they've merged

The user may merge one MR at a time. Go through this after each merge, because one merge can unblock tickets while other MRs are still open.

1. Follow the user's own after-merge routine if they have one. Otherwise update the default branch and run the checks.
2. Once a merged ticket's workspace has nothing uncommitted and nothing missing from the default branch, delete the workspace, then its local branch. Git refuses to delete the branch while the workspace has it checked out.
3. Offer to run that MR's after-merge checks.
4. Work out the frontier again, including held tickets whose overlap has now merged. List what is newly ready and **ask whether to start it**.

On a yes, return to step 1 with those tickets.

When a merge closes a spec's last open ticket, go to step 7 in spec mode. In any other run, tell the user the spec is ready to finish and offer step 7.

Otherwise, when the frontier is empty and no MR is open, finish by listing the open tickets that are still blocked or need a person.

## 7. Finish the spec

Each review so far covered one ticket, so this one looks for what falls between them.

1. Run the `mattpocock-skills:code-review` skill on the default branch, updated first, with the spec issue as its source. The fixed point is the default branch as it was just before the spec's first MR merged. Give it the list of the spec's MRs, because unrelated work may have merged in between.
2. Show the user each gap: anything the spec asks for that is missing, partial or wrong. For each one they want fixed, create a ticket under the spec, labelled ready for an agent, and return to step 1.
3. List what the spec and its MRs still leave for a person, such as migrations, deploys and checks by hand. Ask which are done, because the tracker can't tell you.
4. Once the user confirms the spec is finished, comment on it with its MRs and any gaps they accepted, then close it.

Done when the spec is closed, or the user has chosen to leave it open and knows what it is waiting for.

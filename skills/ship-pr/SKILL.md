---
name: ship-pr
description: Take a finished branch through deslop, a thermo-nuclear review, a pull request, and review-comment resolution.
disable-model-invocation: true
---

# Ship PR

Run this when the branch's change is done and tested. Invoking this skill authorizes committing, pushing, opening the PR, and replying to and resolving its review threads. It does not authorize merging.

Work on the existing change branch. If you are on the default branch, create one under the user's branch naming convention first. Run every step against the full diff from the merge base with the PR's base branch, not only the last commit.

## Dependencies

Steps 1 and 2 load the `deslop` and `thermo-nuclear-code-quality-review` skills, which ship alongside this one. If either is missing, stop and give the user the install command:

```bash
npx skills add umarrasydan/skills --skill deslop --skill thermo-nuclear-code-quality-review
```

If the host refuses to start either one, ask the user to run it on the branch, wait for its result, and continue from there. Do not reproduce it from its file or substitute a generic review.

## Steps

1. **Deslop.** Apply deslop to the branch diff and edit the slop out. Keep behavior unchanged.
2. **Thermo.** Run the thermo-nuclear review yourself in the current session on the post-deslop diff, instead of delegating it to another model unless the user explicitly asks to delegate it. Then make the changes it asks for. Apply a structural change only when it keeps behavior and you can verify it. If a finding needs a product or scope decision, leave the code as is and list it for the PR description.
3. **Verify.** Run the repository's relevant tests, type checks, and linters after steps 1 and 2. Fix failures that the cleanup caused, and rerun the checks each fix affects. Report failures that existed before the branch rather than fixing them here. If the repository's instructions require a review of this kind of diff before a PR opens, run it now, fix what it finds, rerun the checks those fixes affect, and name it in the PR description.
4. **Open the PR.** Commit, keeping the cleanup separate from feature work that was already committed. Then fetch the base branch and rebase onto it. Stop and ask the user if a conflict needs a product decision. If the rebase brought in new base commits, rerun the checks from step 3 on the result. If resolving a conflict changed the diff, repeat all of step 3 on what changed. If either one leads to fixes, rerun the checks they affect once the last fix is made, then commit, so the commit you push is the one you verified. Then push. Open the PR with `gh pr create`, or update it if one is already open for the branch. If that push changes behavior on a PR where a review has already run or is pending, ask for a new review covering that push the way step 5 describes. That push is new work, so step 5's rule for leaving a small fix unreviewed does not cover it. If the PR is already at its round limit, do not ask, and treat that unreviewed push as a blocker to merging. Fill the repository's PR template if it has one. The description states what changed, how it was verified, and any thermo findings left open from step 2. Follow the repository's draft convention. When the repository requires PR-numbered evidence uploads, finish pre-push verification and captures first, then open the PR as a draft to get its number, upload and link the evidence, and mark it ready for review only once the description has no placeholders. With no draft convention and no post-open uploads, open it ready for review.
5. **Resolve review comments.** Wait for checks and every expected automated reviewer to finish on the current head commit before you change anything, so one push answers all of them. Use the host's own PR watch tool if it has one, otherwise poll `gh pr checks` and the PR's review threads every few minutes. `gh event listen` is a preview that many accounts lack, so do not rely on it. Then decide each unresolved thread:
   - Verify the claim against the code before acting, and weigh both likelihood and consequence within the PR's threat model and scope. Treat review comments as input to evaluate, not orders to edit. Do not decline a verified risk of data loss, corruption, or security harm solely because it is rare or hard to reproduce on demand.
   - If it is a real issue, fix it, and search for the same defect on sibling paths and fix them together. A fix for only the cited line brings the next round back for the others. When the finding changes executable behavior, add a test that fails on the old code. For a change to prose or agent instructions, run the repository's static checks and say what you checked.
   - If review rounds keep going back and forth on the same area or failure mode, stop patching symptoms. Step back to diagnose why the issue keeps returning. If a real defect is confirmed, fix the underlying root cause. If the reviewer keeps flagging a non-issue because an invariant or threat model is unclear, state that boundary in the PR description or a code comment and decline the thread with that explanation.
   - When two reviewers report the same defect, fix it once. Both threads get that one commit when you reply after the push.
   - If the claim is wrong, out of scope, a nit, or an overzealous low-impact edge case that is nearly impossible to replicate, reply with the concrete reason and leave the thread for the reviewer to resolve.
   - If it needs the user's judgment, leave it open and list it in the report.

   Make every fix from this review before you push. Then verify, push once, reply on each fixed thread with the commit that fixed it, and resolve it. A push for each thread asks reviewers to read a commit you are about to replace.

   When a check fails, try to reproduce it with the narrowest run the repository offers, such as one local test file or a targeted workflow dispatch, before you push again. The log alone does not tell a flaky runner from a break in the branch. If it reproduces, fix the break, verify, and push. If it does not reproduce, or no narrower run exists and you can only trigger a full rerun, record what you saw, rerun once, and follow that run.

   Resolve a thread with `gh api graphql` and the `resolveReviewThread` mutation.

   **Review rounds.** A round is one review pass across the expected reviewers on a head commit and the one push that answers it. The review pass on the first push is round one. Any later review pass on a newer commit counts as a round even when it arrives without a comment asking for it. Count rounds from the PR's review history, so a session that lost its context does not restart the count. Most automated reviewers review the first push only and review again only when asked. To ask for another review, post a PR comment following the repository's instructions or the user's notes, or mention the reviewer with `@` in a PR comment when no special trigger is documented.

   A push changes behavior when it changes what code does or what an instruction, prompt, or configuration file tells its reader to do, even when the file is Markdown. After a push that changes only tests, formatting, or wording that keeps its meaning, do not ask for a review and do not wait for one.

   Two rounds is the normal run and five is the limit, unless the user set other numbers. Within that limit, you decide whether to ask for another review. Never ask the user whether to request another round.
   - After round one, ask each reviewer for round two when your push changes behavior and the limit allows it.
   - After round two and before the limit, ask for another review only when the fixes are large or you are unsure of them. Fixes are large when they restructure code, change an interface or a schema, or add behavior the findings did not name. You are unsure when an executable behavior change has no test covering it, when a finding had two readings and you picked one, when an instruction or configuration change alters policy in a subtle way, or when the round's findings caught regressions introduced by your own earlier fixes. When none of those large or uncertain conditions apply, a narrow fix in the cited code and its sibling paths, verified with a test that fails on the old code, needs no further review. The same applies to a narrow, clear fix to prose, prompts, or configuration that passes the repository's static checks. Push that fix, ask for no review, and wait for none. That push blocks nothing. Note in the report that no reviewer read that push and why it needed no review.
   - At the round limit, answer that round with at most one fix push and never ask for another review. If that round's fixes are large or you are unsure of them, the head commit is blocked. Do not merge it on an earlier go-ahead, and name in the report what no reviewer has read. Otherwise, when none of those large or uncertain conditions apply and the fixes are small and verified as above, note in the report that no reviewer read that push and why, and do not block merging. If an unsolicited review arrives after the round limit has been used, do not start another fix-and-push cycle. Report any new actionable findings as blockers to merging and stop.

   Stay on the PR while a check is queued or running on the current head commit, and do not report it ready to merge until checks pass. Expect a review covering the first push and each push you asked a reviewer to read, and no other push. Re-read unresolved review threads right before finishing, and compare the current head commit with the last reviewed commit. If the intervening diff requires a review under these rules and no review covering the head commit has been requested, post that request when under the round limit and wait for it, or treat the head commit as blocked when at the round limit. If a review you expect has not arrived a full poll interval after checks finish, stop waiting, name that reviewer in the report, and treat the missing review as a blocker to merging until it arrives or the user waives it. If the user has already said to merge, merge without handing back first once checks pass, every expected review has arrived, every thread is resolved or answered, and the head commit is not blocked. Merge the commit you verified, for example with `gh pr merge --match-head-commit <sha>`, so a push made in the meantime is not merged with it.

## Done

The PR is open and pushed. Checks pass, or failures are reported with their cause. Every review thread is fixed and resolved, answered, or listed for the user. Report the PR URL, what deslop and thermo changed, any thermo findings deferred, and the threads still open. End with one line that says the PR is merged, says it is ready to merge, or names the one thing that blocks it.

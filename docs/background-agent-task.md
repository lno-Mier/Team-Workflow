# Background-agent task for Issue #2 (hypothetical)

This task was designed, not run. No background agent was used in this practice.

## Task prompt

> Add one regression test for a 121-minute request to the Smart Campus Room Availability Checker (Issue #2).
> The test must check the decision, the reason code and the exact message, with 0 and 120 minutes as boundaries,
> and must check that bookings are unchanged. Use fictional data only. Work on the branch
> `agent/issue-2-regression-test`. Return a diff, the full test output and a pull request description.
> Do not merge or deploy. If a test fails or the task needs any other file, stop and report it.

## Boundaries

| Area | Allowed | Forbidden |
|---|---|---|
| Files | Read the repository. Edit `code-based/rules.test.js` only. | Edit any other file, including `rules.js`, booking data and `.github/`. |
| Commands | `git status`, `git diff`, `git switch -c`, `git add`, `git commit`, `npm test`, push to its own branch | `git push` to `main`, force push, merge, package installation, deployment |
| Runtime | Node.js 22, 10 minutes at most, 3 test attempts at most | Background services and scheduled jobs |
| Sandbox | A fresh, isolated container with a clone of this repository | Access to the host computer or other repositories |
| Network | GitHub, for this repository only | Every other address |
| Credentials | A short-lived token that can push one branch and open a PR | Secrets, personal tokens, production access |

## Required output

1. A branch with one focused commit that references Issue #2.
2. The diff.
3. The full `npm test` log, including failures.
4. A pull request into `main` with the problem, changed files, test evidence and risks.

## Human approval

1. A teammate reads the diff and confirms that only `rules.test.js` changed.
2. The teammate runs `npm test` locally and compares the output with the agent's log.
3. The teammate checks that the new test fails on the baseline code.
4. The teammate approves or requests changes. The agent cannot approve or merge.

## Rollback

- **Before merge:** close the pull request and delete the agent branch. `main` is not affected.
- **After merge:** run `git revert -m 1 <merge commit>` on a new branch, open a pull request, run the tests and merge after approval.
- **If the token may have leaked:** revoke it and check the repository's recent activity.

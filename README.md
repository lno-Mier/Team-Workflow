# Smart Campus Room Availability Checker - Team Workflow

**AI-Driven Software Engineering, Practice #13 - Set up Git, issue tracking, and code review**

The app answers one question: is the fictional Room B-204 free for the requested interval?
It is the final code-based project from Practice #12, imported here as the baseline for a full
team cycle: issue -> branch -> commit -> pull request -> review -> merge.

| Student | Role |
|---|---|
| Murat Mansur Nurbolatovich | Author of the change |
| Turugeldiyev Alikhan Serikuly | Independent reviewer |

## Setup

Requirements: Git, a browser, and Node.js 22 or newer (tests only). There is nothing to install or build.

```
git clone https://github.com/lno-Mier/Team-Workflow.git
cd Team-Workflow
```

Open `code-based/index.html` in a browser. The fictional bookings are on 2026-12-01, so add
`?now=2026-11-26T15:00` to the address to fix the clock and repeat the tests after that date.

## Test

```
npm test
```

The tests use a fixed clock and the built-in Node.js test runner, so results are the same on every run.
GitHub Actions runs the same command on every pull request into `main`.

## Acceptance criteria

| ID | Criterion |
|---|---|
| AC1 | Start time is in the future. |
| AC2 | Duration is greater than 0 and at most 120 minutes. |
| AC3 | Overlapping bookings are unavailable. |
| AC4 | A blocked room is unavailable. |
| AC5 | The result is clear; bookings remain unchanged. |
| AC6 | Invalid inputs show understandable feedback. |

Full contract: [docs/requirements.md](docs/requirements.md).

## Team rules

1. Open an issue with acceptance criteria before changing code.
2. Work on a branch; never push a change directly to `main` after the baseline.
3. Open a pull request that links the issue and shows test evidence.
4. Merge only when tests pass and a teammate (not the author) has approved.
5. Use fictional data only. Never commit credentials.

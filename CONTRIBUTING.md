# Contributing (Runtime Rebels workflow)

## Branching strategy (GitHub Flow)

- `main` always passes the Jenkins build. Nobody pushes to it directly.
- Each backlog item gets its own branch, named after its type and issue number:
  - `feature/12-web-dashboard`
  - `fix/18-ipv6-timeout`
  - `test/21-webex-tests`
  - `docs/25-readme`
- Open a pull request into `main` when the work is done.

## Pull requests and code review

1. Run `flake8` and `python -m pytest` locally before pushing.
2. Open a PR that links its issue (`Closes #12`) and says how you tested it.
3. QA (Richard Almonte) reviews every PR and checks the Jenkins result.
   The Developer (Jzranil Ykoev Navarro) reviews test-only PRs written by QA.
4. Merge with "Squash and merge" only after an approval and a green build.

## Merge conflicts

1. `git checkout main && git pull`
2. `git checkout <your-branch> && git merge main`
3. Fix the files Git marks, keeping both sides' intended changes.
4. Run the tests again, then commit and push. Ask the author of the other
   change if you are unsure which version is correct.

## Commit messages

Use the imperative mood and the issue number: `Add IPv6 fallback note (#18)`.

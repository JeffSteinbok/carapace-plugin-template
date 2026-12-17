# Agent instructions

- Submit every change through a pull request. Never push directly to `main` or force-push to it.
- Never bypass branch protection or rulesets, or ask anyone to bypass them. Never use an admin merge or `--admin`.
- Wait for all required checks to pass before merging. Never enable auto-merge to skip the wait.
- Never commit secrets or tokens.

## Local checks

Use Node.js 24 and run these commands in order.

```sh
npm install --no-package-lock
npm run build
npm test
```

## Releases

Change the version in `package.json` only through a normal pull request.
After it merges, run **Release** from `main` to run CI and draft a GitHub
release. Review the notes before publishing the draft. This template
repository skips npm publishing.

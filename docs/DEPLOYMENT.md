# Deployment and ownership

Primary URL (GitHub Pages): https://jameslovecs.github.io/tally-personal-archive/

Sites mirror: https://tally-personal-archive.jamesbonds520.chatgpt.site

Public source: https://github.com/Jameslovecs/tally-personal-archive

The published application is static. No paid service, backend, account provider, AI API, database server, or secret is required. The repository owner controls the public source. `.openai/hosting.json` identifies the Sites deployment; it contains no credentials.

## Sites

The mirror is hosted with Sites. It serves `dist/`, with public audience enabled. Publishing uses a temporary repository credential held outside source and a built archive containing the hosting manifest and static files. Never put the temporary credential in Git or documentation.

For changes via the Sites workflow: open the existing Site with its source credential, edit, run the checks, package the exact source commit with `dist/`, save that version, and deploy it to the existing public audience. An ordinary push to the GitHub mirror alone does not update the Sites deployment.

## Free primary hosting: GitHub Pages

GitHub Pages is enabled, and the initial deployment succeeded. Every push to `main` automatically tests and republishes `dist/`. This is directly controlled by the Jameslovecs repository owner. No paid plan was enabled.

To reproduce the setup in a fork:

1. In the public repository, open Settings → Pages and set Source to GitHub Actions.
2. Run the `Deploy static site` workflow manually, or push a commit to `main` after Pages is configured.
3. GitHub returns the Pages URL (normally `https://jameslovecs.github.io/tally-personal-archive/`).

The workflow runs unit tests and uploads only `dist/`. It needs no secret or token configured by the user; the platform-issued `GITHUB_TOKEN` is scoped in the workflow. Because assets use relative paths, subdirectory deployment works without rewriting URLs.

You can also upload the contents of `dist/` to any HTTPS static host. Do not enable paid plans without the account owner's approval.

## Verification

`npm run check` verifies JavaScript syntax. `npm test` tests normalization, refunds, deduplication, invalid rows, currency separation, CSV export, backups, and sample determinism. `npm run test:e2e` covers real browser imports, editing, refresh persistence, duplicate detection, backup/restore, source deletion, mobile navigation, Chinese localization, and rendering of untrusted titles as text.

For a deployment smoke test, run with `TALLY_URL=https://your-site.example` and an installed Playwright browser. Browser tests run in isolated browser contexts and use fictional fixture data only.

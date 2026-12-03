# InBoxta build progress

Public status page for the InBoxta build plan: **https://gauripbizzfly.github.io/inboxta-tracker/**

Anyone with the link can open it; no login is needed. Search engines are asked not to index it.

This repository holds only the page (`index.html`, a React page with no build step) and a copy of the tracker data (`steps.json`). No product code.

## How it stays current
- In the private InBoxta repository, the `build-tracker` Action updates `tracker/steps.json` when a step's branch is pushed, its pull request opened or merged.
- On Gauri's machine, a Claude Code job checks every minute and pushes the new `steps.json` here when it changed. `.github/workflows/deploy.yml` then republishes the page. Open pages reload the data every minute.
- The job runs only while that Claude Code session is open. When it is not, the page keeps its last copy.
- Do not edit `steps.json` here: the next sync overwrites it.

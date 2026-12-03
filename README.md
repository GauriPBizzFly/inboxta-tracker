# InBoxta build progress

Public status page for the InBoxta build plan: **https://gauripbizzfly.github.io/inboxta-tracker/**

This repository holds only the page (`index.html`) and a copy of the tracker data (`steps.json`). No product code.

## How it stays current
- In the private InBoxta repository, the `build-tracker` Action updates `tracker/steps.json` when a step's branch is pushed, its pull request opened or merged.
- Here, `.github/workflows/sync.yml` copies that file every 15 minutes and republishes the page when it changed. Open pages reload the data every 5 minutes.
- Do not edit `steps.json` here: the next sync overwrites it.

## Setup (once)
The sync needs read access to the private repository:
1. **Rahul** (owner of `rahul1xl/MailAgent`): GitHub → Settings → Developer settings → Fine-grained tokens → Generate new token.
   Resource owner `rahul1xl`, Only select repositories: `MailAgent`, Repository permissions: **Contents: Read-only**, an expiry date (e.g. 1 year).
2. Pass the token to Gauri privately (not in chat or email).
3. **Gauri** runs `gh secret set MAILAGENT_READ_TOKEN -R GauriPBizzFly/inboxta-tracker` and pastes it at the prompt
   (or Settings → Secrets and variables → Actions → New repository secret).
4. Actions → sync-and-deploy → Run workflow, to sync at once.

When the token expires, the Action fails with an HTTP error: create a new one the same way.

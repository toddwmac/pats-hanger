# Pat's Hanger

Pat's Hanger is a static GitHub Pages project containing a hub and four standalone, browser-based Hanger Management apps. The apps are written in HTML, CSS, and JavaScript; they do not require a server-side application or build step. Personal app data is stored in the user's browser and is separate from the files published in this repository.

## Project contents

| Project | Main page | Help |
| --- | --- | --- |
| Hub | [`index.html`](index.html) | [`hub-help.html`](hub-help.html) |
| Agent | [`apps/agent/index.html`](apps/agent/index.html) | [`apps/agent/help.html`](apps/agent/help.html) |
| Hydrogen | [`apps/hydrogen/index.html`](apps/hydrogen/index.html) | [`apps/hydrogen/help.html`](apps/hydrogen/help.html) |
| Luna | [`apps/luna/index.html`](apps/luna/index.html) | [`apps/luna/help.html`](apps/luna/help.html) |
| Sonnet | [`apps/sonnet/index.html`](apps/sonnet/index.html) | [`apps/sonnet/help.html`](apps/sonnet/help.html) |
| Resource Review | [`resource-review.html`](resource-review.html) | — |

The Hub links to each app. Each app links to its own help page. Resource Review is a separate, local report for reviewing resource and reference links.

## Data and privacy

The apps save workspace data in browser storage on the device where they are used. That browser data is not automatically committed to this repository or uploaded by the Pages workflow. Full and personal-data exports are created by the apps and are separate files.

The repository and published site are **public**. App source includes built-in sample content. Do not commit personal aircraft records, private exports, credentials, or other sensitive data to the repository.

Hydrogen and Luna load Tailwind from a CDN; Hydrogen and Sonnet load Google Fonts from Google. The apps can be served by GitHub Pages without a build step, but those external assets require an internet connection and may be unavailable if the services are blocked.

## Updating the site

1. Edit the existing HTML file for the page you want to change. Update an app's help page in the same app folder. Keep the apps standalone; there is no package install or compilation step.
2. Preserve relative URLs so pages work beneath the project-site prefix `/pats-hanger/`. For example, the Hub links to `apps/agent/index.html`, and an app links to its help page with `help.html`. Avoid root-absolute paths such as `/apps/agent/index.html`; those resolve at the domain root, not this repository's project path.
3. Match file and folder capitalization exactly. GitHub Pages runs on a case-sensitive system, so `Help.html` and `help.html` are different paths.
4. Review the changes locally: open the updated page, follow its local links, and check that forms or navigation still behave as intended. For JavaScript changes, check the browser console and run an appropriate syntax check.
5. Inspect and commit only the files you intended to change:

   ```sh
   git status --short
   git diff --check
   git diff
   git add path/to/changed-file.html
   git commit -m "Describe the content update"
   git push origin main
   ```

   Use explicit paths with `git add`; do not include browser exports or personal records.

## How GitHub Pages deployment works

The workflow in [`.github/workflows/pages.yml`](.github/workflows/pages.yml) deploys the repository root as a static Pages artifact whenever a commit is pushed to `main`. It also supports manual runs with `workflow_dispatch`. There is no separate build command.

After pushing:

1. Open the repository's **Actions** tab, or list runs with GitHub CLI:

   ```sh
   gh run list --repo toddwmac/pats-hanger --workflow pages.yml --branch main --limit 5
   ```

2. Wait for the run for your commit to finish with **success**. To follow a run from the CLI, use its run ID:

   ```sh
   gh run watch RUN_ID --repo toddwmac/pats-hanger --exit-status
   ```

3. Open the affected page on the published site and confirm its content and local links. The project site is:

   `https://toddwmac.github.io/pats-hanger/`

   App pages are under `apps/<app>/index.html`; help pages are under `apps/<app>/help.html`. A successful Actions run confirms deployment completed, while opening the actual page confirms that the expected content is being served.

4. If the workflow fails, open its run in Actions and inspect the failed step's log before retrying. If Pages settings need to be restored, open **Settings → Pages** and select **GitHub Actions** as the build and deployment source.

## Live pages

- [Hub](https://toddwmac.github.io/pats-hanger/)
- [Agent](https://toddwmac.github.io/pats-hanger/apps/agent/index.html) · [Help](https://toddwmac.github.io/pats-hanger/apps/agent/help.html)
- [Hydrogen](https://toddwmac.github.io/pats-hanger/apps/hydrogen/index.html) · [Help](https://toddwmac.github.io/pats-hanger/apps/hydrogen/help.html)
- [Luna](https://toddwmac.github.io/pats-hanger/apps/luna/index.html) · [Help](https://toddwmac.github.io/pats-hanger/apps/luna/help.html)
- [Sonnet](https://toddwmac.github.io/pats-hanger/apps/sonnet/index.html) · [Help](https://toddwmac.github.io/pats-hanger/apps/sonnet/help.html)
- [Resource Review](https://toddwmac.github.io/pats-hanger/resource-review.html)

# ZeroS Workshop Updates 2.0 — automatic release discovery

One lightweight, self-hostless Discord release notifier. The GitHub Actions workflow
polls all repositories publicly owned by Zer0Synapse approximately every 10 minutes.
Future public projects are picked up automatically; no workflow or secret goes into
an individual application repository.

Only new, published releases (including published prereleases) are announced.
Unpublished drafts, the control repo itself, private or unverified repositories, and
releases predating the initial baseline are excluded. No commits or pull requests
are posted. Discord messages use branded purple embeds with project, version,
summary and official GitHub release link. Mentions are disabled.

## One-time install
1. Create the **public** repository `Zer0Synapse/ZeroS-Workshop-Updates`.
   Use the standard GitHub-hosted runner (free for public repositories);
   do not use a paid runner or change the visibility of your existing projects.
2. In Discord's ZeroS Workshop → #releases → Edit Channel → Integrations,
   create or use the scoped **ZeroS Workshop • Updates** webhook. Copy its URL
   directly to GitHub, without exposing it in chat, source, logs, or screenshots.
3. In the control repository's Settings → Secrets and variables → Actions →
   New repository secret, create `DISCORD_RELEASE_WEBHOOK` with the webhook URL.
   The workflow's automatic GitHub token is limited to contents in the control repo,
   and is used for its public, non-secret release ledger.
4. Commit `.github/workflows/central-releases.yml` at the same path on the
   default branch. No other source file needs to be deployed.
5. Actions → ZeroS Workshop - Automatic release discovery → Run workflow.
   Run `preview` first; no posts or write occur. Run `test` once and verify
   the clearly labeled test appears in #releases. Run `scan` to create the
   baseline if not already initialized. The schedule then handles future releases.

## Safety and operations
- A durable ledger claims release IDs before sending; subsequent runs skip
  claimed, sent and review-required releases to prevent duplicate notifications.
  If a network error occurs after claiming, inspect Discord and the ledger before
  manually recovering the individual release. No unconditional retry.
- Up to ten new releases per run; queued items are picked up on later runs.
- The initial baseline intentionally suppresses historical release messages.
- GitHub scheduled workflows can be delayed and may be disabled after prolonged
  inactivity on public repos; a schedule is not a delivery SLA. Check Actions
  if notifications stop. No purchase or external paid hosting is needed.
- To disable, turn off the workflow in Actions or remove the webhook secret.
  Delete or rotate the Discord webhook if it has been exposed.
- The central repository contents and ledger are public, but they contain only
  code and public release identifiers. The webhook URL remains an encrypted secret.
- Development tests use PyYAML; production has no external Python dependency.
  Run `python3 -m unittest -v`. The generated workflow is standalone.

Offline tests passed: new-project discovery, exclusion of private repos, historical
suppression, duplicate suppression, baseline creation, preclaim delivery path,
dry run, and execution of the embedded entrypoint. No live credential was used.

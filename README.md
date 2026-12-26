# ZeroS Workshop Updates 2.0 — automatic release discovery

One lightweight, self-hostless Discord release notifier. The GitHub Actions workflow
requests a scan of all repositories publicly owned by Zer0Synapse every 10 minutes.
GitHub can delay scheduled jobs. Future public projects are picked up automatically
by the scheduled fallback, without requiring any project-level setup. Optional
release-event triggers start a central scan sooner for configured projects.

Only new, published releases (including published prereleases) are announced.
Unpublished drafts, the control repo itself, private or unverified repositories, and
releases predating the initial baseline are excluded. No commits or pull requests
are posted. Discord messages use branded purple embeds with project, version,
summary, release changelog and official GitHub release link. Mentions are disabled.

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

## Faster announcements for individual projects

Spotify Overlay and Zero Equalizer have an optional release-event trigger on
their default branch. A published GitHub Release (not just a commit or tag)
requests a central scan. The scheduled discovery remains active as a fallback.
GitHub runner availability determines actual notification timing.

To connect a new public project to this faster path:

1. Copy the tested `.github/workflows/workshop-release.yml` from
   [Spotify Overlay](https://github.com/Zer0Synapse/Spotify-Overlay/blob/main/.github/workflows/workshop-release.yml)
   or [Zero Equalizer](https://github.com/Zer0Synapse/Zero-Equalizer/blob/main/.github/workflows/workshop-release.yml).
   Update the exact repository name in both the job condition and
   `EXPECTED_REPO`, and set `EXPECTED_ID` to the new repository's numeric GitHub
   ID. Keep the owner, public/non-fork checks, central dispatch destination and
   event restrictions intact. For a default branch other than main, adjust the
   manual preview guard to match it.
2. Use a fine-grained GitHub token with **Actions: Read and write** and required
   **Metadata: Read-only** access to **only** `ZeroS-Workshop-Updates`.
   Save the token directly as the project's encrypted Actions repository secret
   `WORKSHOP_DISPATCH_TOKEN`; never commit or print the value. The same restricted
   token can be used for authorized project repositories, and needs rotation
   before expiry.
3. Open the project's Actions → ZeroS Workshop - Release trigger → Run workflow.
   A manual run requests only the central `preview` mode; it must report a
   successful central dispatch and the central run must report no post or ledger
   change. Do not use a fake public release as a connection test.
4. Publish the next genuine release normally. Check the project's release event
   run, the central scan, and the ledger entry. Exactly one notification should
   be recorded for that release ID. A manual preview verifies connectivity,
   not the timing of a real release-to-Discord delivery.

Releases published by another GitHub Actions workflow using its built-in
`GITHUB_TOKEN` may not emit a workflow-triggering event; the scheduled fallback
still finds them. See
[GitHub's workflow trigger documentation](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow#triggering-a-workflow-from-a-workflow).

Before making a previously private repository public, review its visible release
notes. Releases published after the central ledger's global baseline can become
eligible during the next scan, even if they existed before the visibility change.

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

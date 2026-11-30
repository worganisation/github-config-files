# Manual releases

Release creation across `worganisation` requires `workflow_dispatch` on `main`.
Merging or pushing commits does not publish a release. The manual dispatch is
the authorization step; GitHub environment approval gates are not required.
All repositories use one shared release job declaring `environment: production`.
The declaration does not require environment-scoped credentials. Private
repositories on GitHub Free use repository-level `DEPLOY_KEY` and
`WORGARSIDE_DEV_TOKEN` secrets; public repositories can retain their existing
environment secrets. Configure private-repository deployment secrets and
variables at repository level too. No separate private-repository job is needed.

Semantic Release calculates the next version from conventional commits when
`force-deployment` is `auto`. This choice controls version calculation, not the
workflow trigger. Patch, minor and major force options remain available.
Reusable publishing jobs also check the original event and ref, preventing an
automatic caller from publishing through the shared runner. Callers pinned to
older GCF releases need their own manual-only trigger and guard as well.

Organization repositories use Semantic Release, including those with legacy
label-based release pipelines. Their separate PR validation stays automatic. Source templates and repository
specific release files preserve this rule during sync. GCF's own release is
manual; its resulting published release can still trigger file sync.

Repositories without a release workflow do not need a placeholder. Infrastructure preserves its owner/controller authorization across the release
event. Application deployments consume published releases or release tags; merges and
branch pushes never deploy. Re-run a deployment for its original release to retry.

## Python Semantic Release defaults

Every `worganisation` repository using Python Semantic Release keeps these defaults in its own `pyproject.toml`, including new repositories:

```toml
[tool.semantic_release]
major_on_zero = true

[tool.semantic_release.changelog.default_templates]
mask_initial_release = false
```

Breaking commits can advance a zero-major version to 1.0.0, and the initial release includes detailed changelog entries. Keep each repository's `allow_zero_version` value and other release settings intact. These defaults do not authorize a release or a major-version publication; inspect the calculated version before dispatch and obtain the owner's explicit approval for a major release.

The shared workflow reads the caller's `pyproject.toml`; workflow sync does not own or overwrite project metadata. Use the configuration above when setting up a repository with the shared caller. Apply equivalent supported behavior when using another semantic-release implementation; Python-specific keys belong only in Python Semantic Release configuration.

## Shared release runtime

All generic callers use the shared CC self-hosted runner and the single Python
Semantic Release pin in `__semantic-release.yml`. Renovate tracks that pin via
GCF's PyPI regex manager and proposes stable updates; callers cannot override
the runner or tool version. The existing GitPython compatibility pin is retained.
The generic template offers only auto, patch, minor and major releases.

Backplane uses `gha_sync/workflows/template/semantic-release.template.yml`, with
Python 3.14 selected in its sync mapping. No repository-specific release source
is needed. Its application deployment workflow remains Backplane-owned.
The template initially pins the shared implementation commit; the normal release
pin updater advances it to a published GCF version. Review/merge GCF before the
Backplane caller. Neither PR publishes a release.

Backplane's project configuration must set
`tool.semantic_release.remote.ignore_token_for_push = true`; its repository
needs `DEPLOY_KEY` and an explicitly approved DeployKey ruleset bypass.
The API token still creates the published release.

## Slack release threads

The release-notifications workflow is synced to the repositories listed in `gha_sync/config.yml`. It posts published release notes in the personal Slack releases channel. Each material job posts a threaded result when its workflow completes. The wg-scripts deployment reply names the Pis that received the release and reports a reason for each failed deployment. The repository sync reply lists the downstream pull requests created or updated by that sync. Builds and image or package publication inside deployment jobs also get separate replies, so a deployment failure preserves a successful build result. The Home Assistant and AppDaemon checkout callbacks report a skip, failure or exact commit independently of CI. A checkout confirms the Git revision on disk. Separate replies identify HA startup, HA automation reloads and AppDaemon’s observed active and inactive app counts.

Install a Slack bot with `chat:write` in the personal workspace, invite it to the releases channel, and verify that channel’s ID there. Configure `SLACK_RELEASE_BOT_TOKEN` as an Actions secret and `SLACK_RELEASE_CHANNEL_ID` as an Actions variable for enrolled callers. Private Free-organization repositories require repository-level configuration. Enable notifications after the workflow and script are present on the default branch.

Set the optional repository Actions variable `SLACK_PRODUCT_NAME` to choose the product name in the announcement and `RELEASE_MESSAGE_TITLE_EMOJI` to prefix it with a Slack emoji shortcode or Unicode emoji. With `SLACK_PRODUCT_NAME=Backplane` and `RELEASE_MESSAGE_TITLE_EMOJI=📚`, the fallback heading reads “📚 Backplane v1.2.3 is here!”

The shared runner supplies `RELEASE_NOTES_OLLAMA_URL`. The bot asks `qwen3:4b-instruct` for a short headline in a separate request using the same source text as the highlights. The heading includes the product and version even when headline generation fails. It also asks the model for one to three plain-English highlights, displayed as a bulleted list above the notes, and formats the published headings, bullets and links in a full-width, collapsed **Detailed release notes** section. The model input omits generated commit references and uses a neutral heading for bug fixes. Routine shared-workflow pins stay in the detailed notes and contribute a single maintenance entry when they are the only listed changes. The runner requests highlights first, then the headline, with a ten-second deadline for each. Unavailable highlights leave the notes expanded. Slack shows an explicitly labelled excerpt when the body exceeds the container limit. Every announcement links to the complete notes on GitHub.

Each mutable GitHub release stores small `slack-*.json` assets with its Slack channel and message timestamps. The first publication or deployment callback creates the announcement. Later callbacks reuse its thread and update their own recorded replies. Rerun the published-release notification in Actions to refresh the parent announcement, including after Ollama recovers. For a new release-triggered workflow, add its display name to the notification workflow’s trigger list.

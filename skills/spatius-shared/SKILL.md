---
name: spatius-shared
description: Checks Spatius credit balances, subscriptions, and plan entitlements. Sets up CLI authentication, manages Studio apps and API keys, generates session tokens, and inspects command schemas. Use when asked how many credits remain, what plan or scheduled changes apply, or how to configure or troubleshoot Spatius CLI credentials.
license: MIT
metadata:
  version: '0.1.0-beta.0'
---

# Spatius setup and shared behavior

Use the installed `spatius` executable. If installation is needed, the prerelease
package is `@spatius/cli@beta` (`npm install -g @spatius/cli@beta`); stable releases
use `@spatius/cli`. The executable name remains `spatius`.
App environment credentials, `credits get`, and `subscription get` currently
require the beta; if `spatius schema` does not list a command, check the installed version.
For human onboarding, `npx @spatius/cli@beta install` opens an interactive
installer for the global CLI, optional shell completions, all three bundled skills, and optional Studio
login/setup. It requires a local terminal outside CI and does not support
`--json`. Agent scripts should use the individual commands below; do not run
the installer expecting structured output or unattended prompts. The skills
installer owns agent and scope selection. A completed handoff is not proof
that skills were installed; check its results.

Read `spatius --version` and `spatius schema` to discover the installed contract.
The CLI requires Node.js 22+. The npm package includes matching skills under
`skills/`; prefer those over default-branch skills when versions differ.

Each skill's `metadata.version` identifies its matching CLI release. To update
an existing installation without prompts, use:

```sh
spatius update
spatius update --channel beta
```

The command updates the global CLI, then runs `skills update` for the three
Spatius skills. The default follows the installed release track and never
downgrades. Skills retain upstream source/scope behavior: local bundles may be
skipped and GitHub sources may differ from npm. Inspect per-skill version status;
`UPDATE_SKILLS_INCOMPLETE` retains the CLI update and requires resolving the
skill mismatch. An absent skill is reported without installing it. Do not
interpret a successful skills subprocess as proof that versions match.

For Console operations, first check whether the user intends App automation
with `SPATIUS_APP_ID` and `SPATIUS_API_KEY`. Have a
secret manager inject both; do not request their values in chat or read credential
files. A complete non-empty pair selects App identity without login/setup and
sends only `X-App-ID` and `X-API-Key` to Console. Partial, empty, or malformed
values fail before requests; invalid pairs and service failures never fall back
to Studio, saved setup keys, or another endpoint. The CLI never saves these values.
This covers credits, subscription, and public/custom-avatar queries, URL-based avatar/video creation,
avatar details, job lists/details/waits, creation resume, and download-link lookup.
Session-token issuance also uses the environment key without Studio, but sends
only `X-API-Key` as required by its existing Console endpoint. Backend permissions
still apply. App/key management retains Studio authentication.
Local uploads are CLI infrastructure and still use Studio login, without setup
in App mode; only the resulting signed URL reaches the App render request.
Upload resumes remain bound to their original Studio user. App creation records
are separate from Studio records and require the original App, service environment,
and authentication mode; a rotated key for the same App is allowed.

When neither variable is set, retain the existing Studio login/setup flow:

```sh
spatius auth status
spatius auth login
spatius setup
```

The production browser approval origin is `https://app.spatius.ai`; the Studio
API is `https://api.studio.spatius.ai`. For an explicitly configured development
environment, `SPATIUS_STUDIO_WEB_URL` selects the approved browser origin and
`SPATIUS_STUDIO_URL` selects the API. Do not change these to bypass an
`UNSAFE_AUTH_URL` error; check the intended environment first.

Run login only when needed. It opens a local browser approval page and waits up
to five minutes. Hand the approval URL to the user; keep the process alive until
approval or timeout. Spatius-hosted approval links include `utm_source=spatius-cli`,
for example `https://app.spatius.ai/cli/auth/<request-id>?utm_source=spatius-cli`.
Pass along the complete URL printed by the CLI, including its query parameters.
The browser must reach the CLI's localhost callback. A
remote agent without that connection needs the user to run login on the machine
where subsequent CLI commands run. Do not request tokens or passwords in chat.

Setup reuses an owned `Spatius CLI` app and key. If selection is required, use
`spatius apps list` and `spatius setup --app-id <id>`. Never read credential files
to obtain keys. Video API access is available by default with the App ID and
API key, subject to plan, balance, and account restrictions. Avatar creation
requires separate enrollment. For HTTP 403, check the permissions for the
failed operation in [recovery](references/recovery.md) before retrying.

App/key management uses Studio login and does not require `setup` or Open API
enablement. Read [Studio management](references/studio-management.md) for
creation, key selection, deletion, and uncertain-creation recovery. App creation
and key creation are separate commands; neither changes the CLI's selected app.

```sh
spatius apps list
spatius apps get app_example
spatius apps create --name "My app"
spatius apps keys list --app-id app_example
```

Replace `app_example` with an owned app ID. Key listings return a non-secret
`keyId` fingerprint by default. Keep raw keys out of chat and diagnostics;
use `--show-secrets` only when explicitly needed for private credential delivery.

For a frontend-style 24-hour session token, use
`spatius apps session-tokens create --app-id <id>`. This command intentionally
returns a secret `sessionToken` on stdout; send it only to the intended private
destination. With App environment credentials, omit `--app-id` or use the matching
App ID; otherwise it retrieves an existing key through Studio. It generates the
token at the configured Console origin. Read [Studio management](references/studio-management.md)
for key selection, region configuration, and lost-response recovery.

For the App owner's remaining credits, query the balance directly, not the subscription:

```sh
spatius credits get
```

If `data.balance.isUnlimited` is true, report unlimited credits; there is no amount.
Skip low-balance alerts, but retain connection and session-duration limits. Otherwise,
keep `data.balance.availableCredits` as a signed integer string, even for large or
negative balances. The server truncates toward zero like Studio, so `"0"` can mean
a fraction of a credit remains. This is separate from Avatar Creations.

For the App owner's plan and monthly allocation, use:

```sh
spatius subscription get
```

Both reads use the environment pair above, or the App ID and API key selected by
`spatius setup` when neither variable is set. All Apps owned by one account share
the same subscription and credit balance; Avatar creation enrollment is not required.
The result's `subscription` contains the current plan, status, entitlements,
optional billing-period dates, and an optional `scheduledChange`. Keep
`monthlyCredits` as a decimal string, since it can exceed JavaScript's safe
integer range. It is the monthly allocation, not a remaining balance;
connection and session-duration limits apply to realtime sessions, not Video jobs.
A pending cancellation or downgrade leaves current entitlements unchanged until
`scheduledChange.effectiveAt`; `cancelRequestedAt` is only the request date.
Free subscriptions omit billing dates and scheduled changes. Manage purchases
and subscription changes in Studio. See [recovery](references/recovery.md)
for failed queries or an endpoint not yet deployed in the intended environment.

For terminal completion setup, read [shell completions](references/completions.md).
`spatius completion <shell>` emits shell code and rejects `--json`; do not parse
it as a workflow result or modify shell startup files unless requested.

Except for the human-only `install` command and shell script output from
`completion`, success is one JSON object on stdout with `schemaVersion`, `ok`, and `data`.
Progress and structured failures go to stderr. Inspect the exit code and error
`code`, `retryable`, and `recovery`; avoid parsing decorative human text. Exit 3
means a wait deadline, and does not cancel the remote job.

Success and error envelopes may include optional top-level `updateAvailable`
metadata with `currentVersion`, `latestVersion`, `message`, and `command`.
Surface that notice to the user without treating it as a workflow failure or
restarting an operation. Run its `spatius update` command when updating is
requested. Registry checks happen in the background; cached notices normally
appear on a later invocation. `SPATIUS_NO_UPDATE_NOTIFIER=1` disables checks and
notices. Install, update, and dry-run commands do not start automatic checks;
help/version output can show a cached notice on stderr.

Save returned operation and job IDs. After interrupted creation, use the saved
operation's resume command; after admission, poll its job. An error marked
retryable is not authorization to create another paid job indefinitely.

For ambiguous setup, rotating-token failures, or source-link privacy, read
[recovery](references/recovery.md). Do not use `setup --retry-uncertain` until the
uncertain creation has been reconciled and another creation is intended.

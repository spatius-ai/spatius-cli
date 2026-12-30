---
name: spatius-avatar
description: Lists public and completed Spatius avatars, creates avatars from portrait images, and polls avatar creation jobs with Spatius CLI. Use for avatar discovery through Studio or App environment credentials, creation, and recovery, including preparing local image inputs.
license: MIT
metadata:
  version: '0.1.0-beta.0'
---

# Create a Spatius avatar

Use `avatars list` for completed account avatars, `--type public` for the public
catalogue, and `avatars jobs list` for creation status. The avatar list does not
accept `--type custom` or `--status`. It returns no pending applications or status counts.

```sh
spatius avatars list --page-size 20
spatius avatars list --type public --page-size 20
spatius avatars jobs list --status queued,processing,failed
```

With `SPATIUS_APP_ID` and `SPATIUS_API_KEY` injected by a secret manager, both
collections use Console without Studio login or setup. Never ask for secrets in chat.
Without either variable, completed avatars require saved App credentials from setup;
public avatars require Studio login only. Pass `pagination.nextPageToken` unchanged
with `--page-token` and keep the same page size. Restart from page one when switching
collections, filters, or authentication modes. Keep job and avatar tokens separate.
An empty page is valid; follow its next token when present. App mode rejects
partial/empty credentials before requests and never falls back on failure.
On App 401, verify the environment pair and Console region; do not log in or run
setup to repair it. On 404, verify `SPATIUS_CONSOLE_URL` and that its Console provides the endpoint.
On Studio 401, log in; on 403, check permission rather than repeatedly retrying.
Never create another avatar automatically after a failed job. Use a listed avatar's
`id` or a successful job's `avatarId` for rendering, never the job ID. Listing does
not grant render permission.
`avatars get`, avatar creation/jobs, and video workflows use Open APIs and require
service access. With the App environment pair, they need no Studio login/setup
for URL inputs, details, jobs, waits, or resume. Local files still require Studio
login for the CLI's temporary upload; App credentials authenticate the subsequent
creation. Without either variable, retain the existing Studio/setup flow.

Check `spatius auth status` only when a Studio operation or local upload needs it.
Use the shared setup skill when Studio login/setup is intended. Read
`spatius schema avatars create` for installed command details.

Use an existing local portrait or the user's public URL. The image must be JPEG
or PNG, at most 5 MiB, with its shorter side at least 340 pixels. PNG must be
opaque; the portrait must contain one clearly visible face. These requirements
are finally checked by the service. Do not assume an accepted job has passed them.

```sh
spatius avatars create --image ./portrait.png --name Presenter --dry-run
spatius avatars create --image ./portrait.png --name Presenter
```

Use the actual input path. Local files upload automatically; URL inputs are
passed to the service. Avatar creation consumes the user's existing Avatar
Creations allowance. Return promptly after acceptance, retaining `operationId`
and `jobId`, then wait or inspect:

```sh
spatius avatars jobs wait 00000000-0000-4000-8000-000000000001 --timeout 600
```

Replace the example UUID with the returned job ID. On success use `job.avatarId`
for a video request. A wait timeout preserves the job; run wait/get again.

On a preparation interruption, resume with
`spatius avatars create --resume <operation-id>`. An uncertain submission cannot
be repeated safely: this API has no creation retry key. If the CLI returns
`SUBMISSION_UNCERTAIN`, inspect recent jobs or ask the user to reconcile the
operation. Never automatically submit another avatar because the response was lost.

Fix a failed image or permission issue before proposing a replacement creation.
Do not retry terminal jobs in a loop, even when `job.error.retryable` is true.

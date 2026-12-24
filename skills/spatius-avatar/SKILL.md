---
name: spatius-avatar
description: List public and custom Spatius avatars, create avatars from portrait images, and poll avatar creation jobs with Spatius CLI. Use for avatar discovery through Studio or App environment credentials, creation, and recovery, including preparing local image inputs.
license: MIT
metadata:
  version: '0.1.0-beta.0'
---

# Create a Spatius avatar

For public/custom discovery, a complete `SPATIUS_APP_ID` + `SPATIUS_API_KEY` environment
pair calls Console's `/v1/open/public-avatars` or `/v1/open/custom-avatars` without Studio login or setup.
Have a secret manager inject the pair; never ask for its values in chat. Without
either variable, both collections retain Studio login. Choose a collection explicitly:

```sh
spatius avatars list --type public --page-size 20
spatius avatars list --type custom --status success,generating --page-size 20
```

`avatars list` defaults to the complete `custom` collection,
including completed avatars and pending/failed creation applications. App mode
also includes Open jobs before an application exists. Resources belong to the
App owner's account, including Studio-created avatars; different Apps of that
account share the visible collection. Results
contain `type`, `avatars`, `pagination.nextPageToken`, and custom status `counts`
when available. Custom counts are global account-visible totals, not the filtered
page size. Preserve stages, failure details, model and any progress returned;
missing progress does not mean 0% and must not be invented. Request the next page with `--page-token`, retaining
the collection, page size, and filters. Custom status filters accept
`success`, `generating`, and `failure`; omit the filter for all statuses.
Public lists reject `--status` and default to the `prism` model. App-mode results
keep the same output shape and omit `totalCount`. Start from the first page when
switching between Studio and App modes; their tokens are not interchangeable.
Custom App tokens are also distinct from completed-avatar and job-list tokens.
Pagination is live, not a snapshot: additions, deletion and status changes can
move entries across pages. Restart when filters change and refresh from the first
page after changes; never use these tokens as durable sync cursors.
An empty page is valid; follow its next token when present. App mode rejects
partial/empty credentials before requests and never falls back on failure.
On App 401, verify the environment pair and Console region; do not log in or run
setup to repair it. On 404, verify `SPATIUS_CONSOLE_URL` and that its Console provides the endpoint.
On Studio 401, log in; on 403, check permission rather than repeatedly retrying.
A failed application is not a reason to create
another avatar automatically.

Public items use `id` as the avatar ID. Custom items distinguish the display
`id`, renderable `avatarId`, creation `applyId`, and optional `jobId`; do not pass a pending
application's `id` or `applyId` to a video request. Use a successful custom item's
`avatarId` once available. Display `id` can change over the lifecycle; keep the
creation's `jobId` and use `avatars jobs get/wait` to track it. Listing does not grant render permission.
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

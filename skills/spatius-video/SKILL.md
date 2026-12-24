---
name: spatius-video
description: Render downloadable Spatius avatar videos from audio and optional backgrounds using Spatius CLI. Use for local or URL media preparation, video submission, polling, safe resume, and MP4 download.
license: MIT
metadata:
  version: '0.1.0-beta.0'
---

# Render an avatar video

Use an existing permitted avatar ID, or create one with the avatar skill. Read
`spatius schema videos create` before the workflow. With a complete
`SPATIUS_APP_ID` + `SPATIUS_API_KEY` environment pair, URL creation, job
lists/details/waits, resume, and download need no Studio login/setup. Have a secret
manager inject credentials; never request them in chat. Partial/invalid pairs
fail without identity fallback. Without either variable, retain Studio/setup.
Local files still require Studio login for the CLI's temporary uploads, but no
setup in App mode. Check `spatius auth status` when that user identity is needed.
The CLI authenticates [Video API](https://docs.spatius.ai/api-reference/video-generation?utm_source=spatius-cli)
requests with the selected App ID and API key. Access is available by default,
subject to the account's plan, balance, and restrictions.

Use an existing avatar the account has permission to render. If the user
needs a new avatar, use the avatar skill. Avatar creation requires separate
enrollment. On HTTP 403 from video creation, check permission to use the
selected avatar and whether an administrator suspended new video requests.
The account can still read existing jobs during a suspension.

Use the supplied audio and optional background; the CLI does not synthesize
speech. Local files upload automatically. Supported audio includes WAV, MP3,
M4A/MP4 audio, AAC, and Ogg, up to 500 MiB. Backgrounds are JPEG, PNG, or WebP up
to 50 MiB. Raw PCM must first be wrapped correctly in WAV; changing its extension
does not convert it. For settings and lifetime details, read
[inputs and recovery](references/inputs-and-recovery.md).

Sizing depends on whether a background is supplied. Without `--background`,
the CLI defaults (1024×1024, `crop`) are fine to send. With `--background`,
do not add `--width`, `--height`, or `--fit` unless the user explicitly asks
for a size or fit: the service sizes the frame from the background when none
is sent, and any explicit value overrides that. A background whose aspect
ratio differs from the CLI defaults is not a reason to set a size. Run
`--dry-run` and confirm the `video` object carries no size or fit fields the
user did not request.

```sh
spatius videos create --avatar-id 00000000-0000-4000-8000-000000000001 --audio ./speech.wav --background ./background.png --dry-run
spatius videos create --avatar-id 00000000-0000-4000-8000-000000000001 --audio ./speech.wav --background ./background.png
```

Replace the UUID and paths with the actual inputs. Save `operationId` and
`jobId`. The CLI saves a request UUID and resolved URLs before submission.
After interruption, use `spatius videos create --resume <operation-id>`;
do not rerun creation with fresh uploads or a new request UUID.
Keep the original authentication mode, App, and service environment for resume.
Local upload preparation also requires its original Studio user. App renders and
Studio uploads have separate saved scopes; neither switches identity on failure.

```sh
spatius videos wait 00000000-0000-4000-8000-000000000001 --timeout 600
spatius videos download 00000000-0000-4000-8000-000000000001 --output ./video.mp4
```

Replace the example job UUID with the returned one. Waiting polls every 10 seconds;
exit 3 means the job is still pending. Download obtains a fresh link and writes
the MP4 atomically. It refuses to replace an existing file unless `--force` is
explicitly supplied.

If a successful job's download-link refresh fails, retry the read/download.
A terminal `failed` or `expired` job does not restart. Explain its error and only
create another render when that is the intended next action. A saved operation
whose source URLs expired after an uncertain submission needs reconciliation,
not replacement inputs under the old request ID.

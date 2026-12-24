# Spatius CLI

> [!NOTE]
> This project is still in beta.

Manage Studio apps and API keys, browse public/custom avatars, and create avatars
and videos from a coding agent or terminal.

Requires Node.js 22+ and a Spatius account. Use existing App credentials or run
Studio login and `spatius setup` for Open API workflows. Local uploads require
Studio login. Video API access is
available by default, subject to your plan, balance, and account restrictions.
Use an avatar you have permission to render. Creating an avatar requires
separate enrollment and uses your existing Avatar Creations balance.

## Install

```sh
npx @spatius/cli install
```

The installer offers global CLI installation, shell completions, agent skills,
and Studio setup. For completions, it suggests the launching shell; choose
Bash, Zsh, Fish, or Skip. Open a new terminal afterward, or use the activation
command printed by the installer.

### Manual installation

```sh
npm install -g @spatius/cli
spatius auth login
spatius setup
```

App credential mode, `spatius credits get`, and `spatius subscription get` are
currently available in the beta: `npm install -g @spatius/cli@beta`.

For App automation, inject `SPATIUS_APP_ID` and `SPATIUS_API_KEY` together through
your secret manager. Credits, subscription, and public/custom-avatar queries, URL-based avatar/video
creation, details, jobs, downloads, and session-token issuance then need no Studio
login or setup. Partial or empty credentials fail without falling back to saved
credentials. Local uploads and app/key management
still require Studio login. See [App authentication](docs/workflows.md#app-authentication)
for endpoint availability and credential boundaries.

### Shell completions

The interactive installer can set these up for you. To configure them manually,
generate completions for Bash, Zsh, or Fish after installing `spatius` on your
`PATH`. They complete commands, flags, allowed values, and local media paths.
No login is needed.

For the current Bash session:

```bash
source <(spatius completion bash)
```

For Zsh, run this after your shell's existing `compinit` initialization:

```zsh
source <(spatius completion zsh)
```

For Fish, save the script in its automatically loaded completions directory:

```fish
mkdir -p ~/.config/fish/completions
spatius completion fish > ~/.config/fish/completions/spatius.fish
```

See [completion installation and recovery](docs/completions.md) for persistent
Bash/Zsh setup and initialization details.

### Use with coding agents

```sh
npx skills add spatius-ai/spatius-cli --skill spatius-shared spatius-avatar spatius-video
```

## Update

```sh
spatius update
```

Updates the global CLI and runs `skills update` for the three Spatius skills,
without prompts. Stable installations follow npm `latest`; beta installations
consider both `beta` and newer stable releases. Use `spatius update --channel beta`
or `--channel latest` to select a channel. Updates never downgrade the CLI.

Skills follow their recorded sources and the scope selected by `skills update`.
Local bundled skills can be skipped, and GitHub skills may have a different
version. The result reports mismatches and partial completion instead of silently
reinstalling skills. No installed skills means only the CLI is updated.

Normal commands can include an `updateAvailable` notice with the update command.
Registry checks run in the background at most daily; a newly discovered release
usually appears on the next invocation. Set `SPATIUS_NO_UPDATE_NOTIFIER=1` to
disable notices and background checks.

See the [workflow guide](docs/workflows.md) for input requirements and recovery,
and the [Spatius API documentation](https://docs.spatius.ai/api-reference/video-generation?utm_source=spatius-cli)
for service behavior. Repository development instructions are in
[CONTRIBUTING.md](CONTRIBUTING.md).

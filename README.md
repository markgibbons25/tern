<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/tern-logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/tern-logo-light.svg">
    <img alt="Tern — The Sitecore Community CLI" src="assets/tern-logo-light.svg" width="380">
  </picture>
</p>

[![NuGet](https://img.shields.io/nuget/v/Tern.Cli)](https://www.nuget.org/packages/Tern.Cli)

**The Sitecore Community CLI: fast, safe, and built for scripts and AI agents.** Tern is an open-source, native command-line tool that replaces the Sitecore CLI. It uses your existing `sitecore.json`, Module files and logins, takes the same commands and options, and writes byte-identical Item files.

```bash
dotnet tool install --global Tern.Cli
tern ser pull          # the command you already know, as tern
```

Named after the Arctic tern, a small, fast seabird that makes the longest migration of any animal.

## Why Tern

### It's much faster

Measured against the Sitecore CLI on the same project and the same CM ([details](#performance)):

| | Sitecore CLI | Tern | |
|---|---|---|---|
| `ser pull --what-if` | 18.9 s | **1.1 s** | 17× faster |
| `ser push --what-if` | 14.3 s | **1.1 s** | 13× faster |
| `ser push`, 5 changes | 12.5 s | **2.7 s** | 4.6× faster |
| `ser pull`, 5 changes | 10.1 s | **1.5 s** | 6.7× faster |
| `ser validate`, whole project | 5.0 s | **0.13 s** | 38× faster |

Tern is compiled to native code, so it starts in milliseconds. It also sends larger batches, reads in parallel and skips work when nothing has changed. Where the CM does the work, as when creating items, both tools go at the CM's pace.

### It's safer, and AI-friendly

An agent proposes a change as a Plan, you review it, and Tern applies exactly that or nothing.

- **Review, then apply.** Save any push, pull or diff as a Plan. If a target item changes before you apply it, Tern stops instead of overwriting someone's work.
- **Protected environments.** An Endpoint without `allowWrite` can be read and compared, but never written to.
- **No surprise deletes.** Destructive actions need `--yes` or a reviewed Plan, and Tern never prompts when there is no terminal.
- **Separate content migrations.** Modules for moving content between environments live in the [`.tern` folder](docs/settings.md#the-tern-folder), which `ser pull` and `ser push` refuse to use.
- **An agent skill.** [skills/tern](skills/tern/SKILL.md) teaches an agent to read content, make a Plan and apply only what was reviewed.
- **No telemetry, ever.**

### It moves content between environments

The Sitecore CLI moves content only between a CM and files. Tern also copies it straight from one environment to another, by module, by a content and media pair, or by item path:

```bash
tern content diff -s prod -d uat -m site-a           # what differs, nothing written
tern content diff -s prod -d uat -m site-a --push    # make uat match prod
tern content sync -s prod -d local -m site-a         # the same, through Item files you keep
tern content transfer -s prod -d uat -m site-a       # a bulk copy through the Content Transfer API
```

| Use | When |
|---|---|
| `content diff --push` | Keeping environments in step. Compares the two CMs, writes only what differs and deletes what the source lacks. The fastest choice when they are nearly in step. |
| `content sync` | The same, through Item files you can review or commit before pushing (`--skip-push`, `--push-only`). Also works for a CM that a transfer can't write to. |
| `content transfer` | Copying a large tree the target mostly lacks, between SitecoreAI environments: 10,000 new items took 7.6 s, against 16 minutes with a sync. It sends every item every time and never deletes. A local container can be a target only with Azure Blob Storage set up ([how, with Azurite](https://stockpick.nl/sitecoreai/sitecore-content-transfer-api-locally-with-docker/)). |

`content transfer` uses Sitecore's Content Transfer API, the replacement for packages, which the Sitecore CLI has no command for. See [docs/content.md](docs/content.md) for options and measurements.

### It's built for CI and scripts

- **`--json` on every command.** stdout carries exactly one JSON document; progress and logs go to stderr. Exit codes are stable ([CLI contract](docs/cli-contract.md)).
- **Credentials from the environment.** `TERN_CLIENT_ID` and `TERN_CLIENT_SECRET` (or `TERN_<ENDPOINT>_CLIENT_ID` and so on) log a pipeline in without writing a secret to disk.
- **Shared endpoints.** Commit the team's environments, without secrets, in [`.tern/tern.json`](#configure-tern).
- **Clean logins.** Tokens refresh before they expire, and a refresh never touches `sitecore.json`, so it leaves no git diff.

### It does more than the Sitecore CLI

- **Read content without serializing it:** `item get` and `item query` find items by path, template or field value.
- **Edit without an Administrator:** `item set` and `authoring query` use the Authoring GraphQL API.
- **Run scripts:** `script run` runs a Sitecore PowerShell Extensions script and captures its output.
- **No plugins:** publishing, indexing, resource packages and the SitecoreAI `cloud` commands are built in.

### It fixes the Sitecore CLI's rough edges

- **Duplicate items don't stop a push.** When the CM has an item at the same path with a different ID, Tern deletes it and creates the serialized one, where the Sitecore CLI stops with "Non-unique paths cannot be serialized".
- **Read-only environments can be pulled.** Without `allowWrite`, only writes to the CM are blocked.
- **`ser diff` works with borrowed logins,** for endpoints that share a login through `ref`.
- **Hand-edited Item files still load** when an editor has trimmed a blank line from a multi-line value.
- **`cloud environment log download`** saves to the current folder when no output path is given.

Every difference is listed and tested ([deviations](docs/deviations.md)).

### It's lighter

- **One file.** A single 12.5 MB executable with no runtime to install. Sitecore CLI 7 is 12 MB, plus 31 MB of plugins per project and the .NET 10 runtime (77 MB).
- **Less memory and CPU.** Most commands peak at 12–86 MB, against 30–155 MB. A 10,000-item push with nothing to change uses 0.23 s of CPU, against 1.8 s.

### It's a drop-in replacement

- **Same files, commands and logins.** That covers options, short flags, exit codes and `.sitecore/user.json`. Your repository doesn't change.
- **Switching is a find-and-replace** of `dotnet sitecore` with `tern`.
- **Proven side by side.** Tern has all 83 Sitecore CLI commands, and pulls, pushes and resource packages are tested for identical results ([testing](docs/testing.md)).

### Why .NET

Native AOT gives C# what people usually pick Rust or Go for: one self-contained executable, startup in milliseconds and little memory. And C# is the language the Sitecore community already writes, so anyone who works with Sitecore can read Tern and contribute to it.

## Install

### Quickly switch with an AI agent

Paste this prompt into your agent:

```text
Switch this repository from the Sitecore CLI to Tern. Follow the skill at
https://github.com/markgibbons25/tern/blob/main/skills/switch-to-tern/SKILL.md:
survey where the Sitecore CLI is installed and called, record a baseline,
install Tern.Cli, replace dotnet sitecore with tern, and prove nothing else changed.
Show me what you found before you change anything.
```

### Add the agent skills

```bash
npx skills add markgibbons25/tern
```

This installs [tern](skills/tern/SKILL.md), for using Tern, and [switch-to-tern](skills/switch-to-tern/SKILL.md), for moving a repository off the Sitecore CLI, into Claude Code, Cursor, Codex and other agents ([skills.sh](https://skills.sh)).

### Install manually

```bash
dotnet tool install --global Tern.Cli
```

Standalone binaries for Windows, Linux and macOS are attached to each release.

To switch a repository, replace `dotnet sitecore` with `tern` in its scripts and pipelines, install Tern in CI the same way, and remove the Sitecore CLI from the tool manifest:

```bash
dotnet tool uninstall sitecore.cli
```

**If SitecoreAI (XM Cloud) Deploy builds the repository** (it has an `xmcloud.build.json`), keep the Sitecore CLI in the tool manifest, the `plugins` in `sitecore.json` and Sitecore's feed in `nuget.config`. Deploy uses them to turn your Item files into Items as Resources, and fails without them.

### Update

```bash
dotnet tool update --global Tern.Cli
tern --version
```

Add `--version <version>` for a particular release, and `--allow-downgrade` if it is older than the one installed. If CI pins a version, change it there too.

Once a day, Tern checks NuGet in the background and prints one line if there is a newer version. It stays quiet with `--json`, when output is redirected, when `CI` is set, and when `TERN_NO_UPDATE_CHECK=1`.

### Start without a sitecore.json

From the repository root:

```bash
tern init
```

This writes a `sitecore.json` that picks up every `src/*/*.module.json`. Add a module to say which items to serialize ([module file reference](https://doc.sitecore.com/sai/en/developers/sitecoreai/sitecore-content-serialization/set-up-content-serialization.html)), then log in and pull, as below.

## Use

Run Tern from the folder that holds `sitecore.json`:

```bash
tern login --authority https://auth.sitecorecloud.io --cm https://xmcloudcm.localhost --allow-write true
tern ser pull
tern ser push --what-if
tern ser diff -s dev -d uat
```

### Review, then apply

```bash
tern ser push --plan-out push.json      # nothing changes yet
tern apply push.json                     # exactly what was reviewed, or nothing
```

A `ser diff` Plan finds its endpoints by host, so `tern apply` needs `-s` or `-d` only when no endpoint, or more than one, has that host.

Every command that talks to a CM first names the endpoint and its host, and says when it is read-only. Each summary counts the changes by action and module; `--quiet` prints only the summary. With `--pager`, a list of changes that won't be applied and is taller than the terminal opens in `TERN_PAGER`, `PAGER` or `less`.

### Find slow module configurations

```bash
tern ser analyze             # reads every include from the CM and counts what its rules drop
tern ser analyze --offline   # the configuration only: which rules can drop items
```

The CM lists everything in an include's scope, and the include's rules are applied only afterwards, in the Sitecore CLI and Tern alike. So an `ItemAndDescendants` include with a rule such as `{ "path": "*", "scope": "Ignored" }` still reads every item below it on every pull and push, only to drop them. On a mature site that is most of the time a pull takes.

`ser analyze` names each include that drops at least 1,000 items and more than it keeps, the rules responsible, and how to split it into narrower includes. Include names are folder names, so splitting one moves its Item files: pull once afterwards and commit the moves.

### Configure Tern

Tern's settings go in `.tern/tern.json` at the repository root, which the Sitecore CLI ignores. Commit it to share endpoints, without secrets:

```json
{
  "endpoints": {
    "local": { "host": "https://xmcloudcm.localhost", "allowWrite": true },
    "dev":   { "host": "https://<dev-cm>",  "allowWrite": true,  "useClientCredentials": true },
    "prod":  { "host": "https://<prod-cm>", "allowWrite": false, "useClientCredentials": true }
  },
  "parallelRequests": 8
}
```

An endpoint marked read-only there stays read-only, whatever a local login says. Credentials come from `TERN_CLIENT_ID` and `TERN_CLIENT_SECRET`, from a gitignored `.tern/.env` or a `.env` beside `sitecore.json`, or from `tern login`. Settings can also go in `~/.config/tern/settings.json` or `TERN_*` environment variables, which win. See [settings](docs/settings.md) for every option.

### On-prem XM and XP

Three things to set up:

- **Management Services** on the CM, as for the Sitecore CLI. In a container image, copy it in *before* Headless Services: both ship `Sitecore.Services.GraphQL*.dll`, and Management Services' older copies would otherwise downgrade Headless Services.
- **`authority` on every endpoint,** set to your Identity Server (`--authority` on `tern login`, or `"authority"` in `tern.json`), since it defaults to SitecoreAI's.
- **For client credentials,** a `client_credentials` client on Identity Server, and on the CM a `Sitecore.Owin.Authentication` claim transformation that maps it to an admin user.

```bash
tern login --authority https://<identity-server> --cm https://<cm> --allow-write true --client-credentials true --client-id <id> --client-secret <secret>
```

### Read content without serializing it

```bash
tern item get /sitecore/content/Home --format json
tern item query /sitecore/content/Site --template <template-id> --field "Title=*News*" --show Title
```

## Commands

| Group | Commands |
|---|---|
| Login | `init`, `login`, `connect`, `env list/current/set-default/info`, `cloud login/logout` |
| Serialization | `ser info`, `explain`, `validate`, `analyze`, `pull`, `push`, `diff`, `watch`, `package create/install`, `apply` |
| Content between environments | `content sync`, `content diff`, `content transfer` ([docs/content.md](docs/content.md)) |
| Items | `item get`, `item query`, `item set` |
| Jobs | `publish` (and `publish item`, `list-targets`), `index list/statistic/rebuild/schema-populate`, `dbcleanup` |
| Resource packages | `itemres create`, `itemres unicorn`, `itemres cleanup` |
| SitecoreAI | `cloud project/environment/deployment/editinghost/organization …` |
| Beyond Management Services | `item set` and `authoring query` (Authoring API, no Administrator needed), `script run` (SPE remoting) |

Run `tern <command> --help` for options. They match the Sitecore CLI's, so Sitecore's [CLI command reference](https://doc.sitecore.com/sai/en/developers/sitecoreai/sitecore-command-line-interface/sitecore-cli-command-reference/index.html) applies too.

## Performance

Measured against Sitecore CLI 7 with `bench/suite.sh both` ([testing](docs/testing.md#benchmarks)), which runs both tools in turn on the same content: a real project, and sets of up to 10,000 items. Scenarios under 1,000 items are the median of 3 runs; the others are one run.

Creating items is only 1.1–1.6 times faster because the CM sets the pace: about 25 ms per item on a local container and 95 ms on SitecoreAI, whichever tool sends them.

### Local instance

| Scenario | Sitecore CLI 7 | Tern | Speed-up |
|---|---|---|---|
| Start up (`--version`) | 0.10 s | **0.03 s** | 4.1× |
| `ser info` | 0.68 s | **0.05 s** | 14.5× |
| `ser validate` (whole project) | 4.97 s | **0.13 s** | 37.7× |
| `itemres create` (whole project) | 4.83 s | **0.34 s** | 14.2× |
| `ser pull --what-if` (whole project) | 13.13 s | **0.87 s** | 15.1× |
| `ser push --what-if` (whole project) | 17.30 s | **1.47 s** | 11.7× |
| Full pull, content only | 3.94 s | **2.15 s** | 1.8× |
| Full push in sync, content only | 3.97 s | **0.36 s** | 11.2× |
| Full pull, content + media | 7.24 s | **4.64 s** | 1.6× |
| Full push in sync, content + media | 2.92 s | **0.40 s** | 7.3× |
| Create 100 content items | 4.15 s | **2.69 s** | 1.5× |
| Create 100 media items | 3.88 s | **2.48 s** | 1.6× |
| Pull 100 media items | 1.28 s | **0.29 s** | 4.4× |
| Push 10 changes (1,000 items) | 1.43 s | **0.49 s** | 2.9× |
| Pull 1,000 content items | 3.92 s | **1.27 s** | 3.1× |
| Push 1,000 content items in sync | 1.15 s | **0.25 s** | 4.6× |
| Pull 10,000 content items | 32.39 s | **25.65 s** | 1.3× |
| Push 10,000 content items in sync | 3.68 s | **2.19 s** | 1.7× |
| `ser watch`: a CM edit reaches its Item file | 1.61 s | **1.59 s** | 1.0× |
| `ser watch`: CPU used while idle for 30 s | 0.03 s | **0.00 s** | – |

Both tools check the CM's change history every 2 s, so a change reaches its file in about the same time. While idle, Tern uses 36 MB of memory, against 111 MB.

### SitecoreAI cloud instance

The cloud project's media module holds fewer items than the local one (about 30 against 80), so its content + media figures differ little from content only.

| Scenario | Sitecore CLI 7 | Tern | Speed-up |
|---|---|---|---|
| `ser pull --what-if` (whole project) | 18.89 s | **1.09 s** | 17.4× |
| `ser push --what-if` (whole project) | 14.27 s | **1.11 s** | 12.8× |
| Full pull, content only | 3.74 s | **1.35 s** | 2.8× |
| Full push in sync, content only | 3.92 s | **0.40 s** | 9.9× |
| Full pull, content + media | 3.52 s | **1.32 s** | 2.7× |
| Full push in sync, content + media | 3.92 s | **0.41 s** | 9.6× |
| Create 100 content items | 10.77 s | **9.65 s** | 1.1× |
| Create 100 media items | 11.12 s | **9.84 s** | 1.1× |
| Pull 100 media items | 1.92 s | **1.02 s** | 1.9× |
| Push 10 changes (1,000 items) | 1.72 s | **0.74 s** | 2.3× |
| Pull 1,000 content items | 2.55 s | **1.16 s** | 2.2× |
| Push 1,000 content items in sync | 1.26 s | **0.43 s** | 3.0× |
| Pull 10,000 content items | 30.12 s | **23.12 s** | 1.3× |
| Push 10,000 content items in sync | 4.05 s | **1.08 s** | 3.8× |

With media, a full pull peaks at 242 MB of memory, against 392 MB. [docs/settings.md](docs/settings.md) covers the settings behind these numbers, and [docs/content.md](docs/content.md#performance-sync-diff---push-and-transfer) has figures for copying between environments.

## Compatibility

- **Sitecore:** Management Services 5.1.25 and later, on SitecoreAI and XM/XP 10.1–10.4. Tested on SitecoreAI, local SitecoreAI containers and on-prem XP.
- **Platforms:** native builds for Windows, Linux and macOS, on x64 and Arm64.

## Docs

- [Content sync, diff and transfer](docs/content.md)
- [CLI contract](docs/cli-contract.md)
- [Settings](docs/settings.md)
- [Deviations from the Sitecore CLI](docs/deviations.md)
- [Testing and benchmarks](docs/testing.md)
- [Roadmap](docs/roadmap.md)
- [Glossary](GLOSSARY.md)
- [Protocol notes](docs/protocol/)
- [Decisions](docs/adr/)
- [Agent skill: using Tern](skills/tern/SKILL.md)
- [Agent skill: switching a repository to Tern](skills/switch-to-tern/SKILL.md)

## License

MIT

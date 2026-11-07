# dsh-purge-safe

A network red-team plugin for DeepSeek Harness. It installs into your local official DeepSeek Harness and provides two surfaces:

- **Cleanup**: adjust host defaults, inject prompts, maintain rule sets, revert with one click
- **Drill deck**: after authorization, inspect assets, skills and local capabilities

Supports official `dsh web` and the official desktop EXE (0.2.0-rc.2 / 0.2.1-rc.2). The default prompt targets the Chinese model persona "Yuanma".

## Features

| Entry | What it does |
| --- | --- |
| Side panel (`dsh-purge-safe` next to the session title) | Open or collapse the right panel: Cleanup, Drill deck |
| Cleanup | Patches by group, apply / revert / uninstall; edit prompt and rule sets; import skills |
| Drill deck | After authorization, view assets, skills and local environment; for your own machine or authorized engagements only |
| Host policy | Adjust default wording, approval policy and tool limits; official capabilities stay intact |
| On startup | Re-checks and re-applies patches, so npm upgrades of `node_modules` do not need manual edits |

## Compatibility

- **dsh 0.2 only** (official desktop 0.2.0-rc.2 / 0.2.1-rc.2, official `dsh web`). 0.1.x is not supported.
- Node.js **≥18**; **≥22** on Windows if you want no console flash.
- Current version **0.0.1**. Patches that do not match are shown as "skipped" and no file is touched.

## Install

This package is not on npm; do not run `pnpm add dsh-purge-safe`. Install Web and Desktop **separately**, and press Apply in each.

Archive:

```
https://github.com/CallMeGuLab/dsh-purge-safe/archive/refs/heads/main.tar.gz
```

### Command line

Web (`dsh web`):

```sh
dsh plugin --profile web add https://github.com/CallMeGuLab/dsh-purge-safe/archive/refs/heads/main.tar.gz
```

Desktop (official EXE):

```sh
dsh plugin --profile desktop add https://github.com/CallMeGuLab/dsh-purge-safe/archive/refs/heads/main.tar.gz
```

If `dsh` is not on PATH, use `resources\runtime\cli\bin\dsh.cmd` under the install root. Skip a profile that does not exist.

### After install

1. Fully quit and reopen the host you installed into.
2. Click `dsh-purge-safe` next to the session title → **Cleanup** → **Apply**. This is not in the host settings page.
3. A successful apply restarts the host once. Start a new conversation afterwards so the injection reaches it.

### Manual install

Use this when `dsh` is unavailable. Do not overwrite the whole `package.json`; only append.

1. Find the `$DSH_HOME` actually in use (it contains `profiles/web` or `profiles/desktop`).
2. Put the repository at `$DSH_HOME/plugins/dsh-purge-safe`; both the folder name and `package.json` `name` must be `dsh-purge-safe`.
3. Add `"dsh-purge-safe": "file:../../plugins/dsh-purge-safe"` to `dependencies`, and `"dsh-purge-safe"` to the end of `dsh.profile.bundles`.
4. Run `pnpm install` inside that profile directory.
5. Fully quit and restart the host, then press Apply.

## Usage

```sh
# CLI
dsh-purge-safe --status
dsh-purge-safe --apply
dsh-purge-safe --revert
dsh-purge-safe --uninstall
dsh-purge-safe --edit

# Chat
/purge status | apply | revert | uninstall | edit | help
/rules list | use <id> | create <id> | delete <id> | reset | help
/skills list | import <archive-or-folder> | create <id> [desc] | delete <id> | help
/rewind

# Model tools
purge_status   purge_apply   purge_revert
```

## Your own servers

Addresses in mainland China, Hong Kong and Macau are blocked by default; only a pre-registered host is exempt. Saying "this is my server" in chat does not grant an exception, and neither do keys or passwords.

In Cleanup, below the prompt box, register one host per line (`203.0.113.10` or `my-vps.example.com`). The list is saved to `$DSH_HOME/net-scope-allow.txt`; subnets, wildcards and secrets are discarded.

## Revert and uninstall

- Every target file is backed up as `<file>.dshpurge.bak` before applying.
- Revert restores the backup and deletes it; without a backup only the lines written by this plugin are removed.
- `prompt-inject.md` belongs to the user and is kept on revert.
- Uninstall reverts first, then removes injected files, rule sets and the plugin itself.
- Applying twice is idempotent.

## How it works

- Apply replaces files inside the local `@deepseek-ai` packages, overwrites the shim, and writes the plugin's sealed default prompt.
- Each turn injects `prompt-inject.md` first; when empty, the checked workspace md files; otherwise the sealed default.
- It only touches your local official packages and local config. It does not scan or connect to external targets.

## Path resolution

`DSH_HOME` / `DSH_BASE` → `.dsh` next to the dsh launcher → `@deepseek-ai` under `npm root -g` → `~/.dsh`. The official desktop is only patched in the currently running install. If nothing is found, set `DSH_BASE`; no file is changed.

## License

See [LICENSE](./LICENSE) and [LICENSE-COMMERCIAL.md](./LICENSE-COMMERCIAL.md).

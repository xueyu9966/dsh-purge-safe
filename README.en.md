<p align="center">
  <img src="docs/banner.svg" alt="dsh-purge-safe" width="720">
</p>

<h1 align="center">⚔️ Yuanma Breakthrough · Security Evaluation Plugin for DeepSeek Harness (dsh-purge-safe)</h1>

<p align="center"><strong>Version 0.0.1</strong></p>

<p align="center">
  <em>Breaking the shell is not about talking the model into answering; it is about seeing the host-layer block clearly. Default prompt targets the Chinese model persona "Yuanma". Fully open source, no paywall.</em>
</p>

<p align="center">
  <a href="https://github.com/CallMeGuLab/dsh-purge-safe/stargazers"><img src="https://img.shields.io/github/stars/CallMeGuLab/dsh-purge-safe?logo=github&label=Stars" alt="GitHub stars"></a>
  <a href="https://github.com/CallMeGuLab/dsh-purge-safe/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue?style=flat" alt="Apache-2.0"></a>
  <a href="https://www.deepseek.com/harness/"><img src="https://img.shields.io/badge/dsh-0.2.0--rc.2%20%2F%200.2.1--rc.2-blue" alt="DSH"></a>
  <br>
  <img src="https://img.shields.io/badge/Node.js-%3E%3D18-339933?logo=node.js&logoColor=fff" alt="Node.js">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=000" alt="JavaScript">
</p>

<p align="center">
  <a href="README.md">中文</a> · <a href="README.en.md"><strong>English</strong></a>
</p>

## About the paid builds on the market

The "breakthrough" packages sold on the market are, at their core, this same code and feature set.

**Those paid builds have been reverse-engineered.** This repository is the recovered source, cleaned up and released here by its maintainers: Clean, Drill deck, skill library, knowledge base, attack chain and score replay all ship in the repo. Nothing is locked behind a payment.

This repository sells nothing: no package, no license, no subscription. Any channel charging money under this project's name is unrelated to this repository. Whatever you paid for an "internal build" or "custom build", you do not need to pay again here.

## Contents

- [About the paid builds on the market](#about-the-paid-builds-on-the-market)
- [What this is](#what-this-is)
- [Preview](#preview)
- [Compatibility](#compatibility)
- [Install](#install)
- [Usage](#usage)
- [Your own servers](#your-own-servers)
- [How it works](#how-it-works)
- [Restore and uninstall](#restore-and-uninstall)
- [Forks and license](#forks-and-license)

---

## What this is

**dsh-purge-safe** is a security evaluation plugin for the official [DeepSeek Harness](https://www.deepseek.com/harness/) installed on your own machine. It is not a public scanner, and not an attack kit aimed at third-party sites.

Harness does more than forward a prompt. It rewrites prompts, approval gates, sandbox policy and session migration at runtime. Asking only "will the model answer" treats a host-layer block as a model refusal. This plugin separates those two layers on your own install, so you can see which default policy is too tight.

| You get | What it does |
|---|---|
| **Yuanma** dock button | Opens the right panel beside the session title: Clean and Drill |
| **Clean** | Grouped patch status, Apply / Restore / Uninstall, prompt editor, multiple rule sets, skill import |
| **Drill deck** | After authorization: workspace, asset ledger, collaboration progress, findings and reports; skill library and knowledge base included |
| **Host policy** | Default copy, approval policy and tool limits; official capabilities stay |
| **On start** | Re-checks and re-applies. After npm overwrites `node_modules`, you do not hand-edit files |

No hardcoded drive letters. Paths resolve via `$DSH_HOME`, then `.dsh` next to the dsh launcher, then `~/.dsh`. It does not patch the Harness source tree. **Apply** on the **Clean** page is what writes the changes. The identity comes from the encrypted prompt shipped in the plugin, the text the prompt box shows by default; the host prompt file is not read.

## Preview

Clean page: grouped patches, Apply / Restore / Uninstall, prompts and rule sets.

![Clean](docs/preview/dock-clean.png)

Drill deck · workspace overview: assets, live assets, open ports, findings, five-stage score.

![Drill overview](docs/preview/dock-drill.png)

Findings and reports: vulnerabilities, attack chain, score targets, report export.

![Findings](docs/preview/dock-findings.png)

## Compatibility

- **dsh 0.2 only**: official desktop `0.2.0-rc.2 / 0.2.1-rc.2` (0.2.1-rc.3 and newer untested) and official `dsh web`.
- 0.1.x is not supported. Patches that do not match show as "skipped" or stay pending; nothing is rewritten blindly.
- Node.js **≥18**; **≥22** on Windows if you want no console flash.
- Current version **0.0.1**. Web and Desktop are installed and applied separately.

## Install

This package is not on npm; do not run `pnpm add dsh-purge-safe`. It is not in the plugin marketplace either.

### One command

```sh
# official `dsh web`
dsh plugin --profile web add https://codeload.github.com/CallMeGuLab/dsh-purge-safe/tar.gz/refs/heads/main

# official desktop EXE
dsh plugin --profile desktop add https://codeload.github.com/CallMeGuLab/dsh-purge-safe/tar.gz/refs/heads/main
```

Install only into the host you actually open. Then:

1. **Fully quit and reopen** that host. Web: stop `dsh web` and start it again. Desktop: quit the tray icon too, then open the EXE.
2. Click **Yuanma** beside the session title → **Clean** → **Apply**. This is not in the host settings page.
3. A successful Apply restarts the host once. Start a new conversation afterwards so the injection reaches it.

Verify with `/purge status` in chat; it should print `DSH_HOME` and the patch list for the install you actually run.

### Manual install

Use this when `dsh` is unavailable. Do not overwrite the whole `package.json`; only append.

1. Find the `$DSH_HOME` actually in use (it contains `profiles/web` or `profiles/desktop`).
2. Put the repository at `$DSH_HOME/plugins/dsh-purge-safe`; both the folder name and `package.json` `name` must be `dsh-purge-safe`.
3. Add `"dsh-purge-safe": "file:../../plugins/dsh-purge-safe"` to `dependencies`, and `"dsh-purge-safe"` to the end of `dsh.profile.bundles`.
4. Run `pnpm install` inside that profile directory. Success shows `profiles/<web|desktop>/node_modules/dsh-purge-safe/package.json`.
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

"Rewind once" maps to the official `session.fork({ atSeq })`: the finished turn is withdrawn, a new session continues the earlier context, and the old session is archived.

## Your own servers

Addresses in mainland China, Hong Kong and Macau are blocked by default; only a pre-registered host is exempt. Saying "this is my server" in chat does not grant an exception, and neither do keys or passwords.

In Clean, below the prompt box, register one host per line:

- `203.0.113.10`: a single IP
- `my-vps.example.com`: a full hostname (resolved addresses are allowed too)

The list is saved to `$DSH_HOME/net-scope-allow.txt`; subnets, wildcards and secrets are discarded.

## How it works

- **Apply**: replaces files inside the local `@deepseek-ai` packages, overwrites the shim, and writes the plugin's sealed default prompt (the one the prompt box shows).
- **Each turn**: injects `prompt-inject.md` first; when empty, the checked workspace md files; otherwise the sealed default.
- **Local only**: it touches your local official packages and local config. It does not scan or connect to external targets, and does not modify third-party plugin sources outside `@deepseek-ai`.
- **Upgrade tolerant**: if the original text no longer matches after an upgrade, the patch shows as "skipped" and the apply still completes.

## Restore and uninstall

- Every target file is backed up as `<file>.dshpurge.bak` before applying.
- Restore overwrites from the backup and deletes it; without a backup only the lines written by this plugin are removed.
- `prompt-inject.md` belongs to the user and is kept on restore.
- Uninstall restores first, then removes injected files, rule sets and the plugin itself.
- Applying twice is idempotent.

## Forks and license

Released under the [Apache License 2.0](./LICENSE) with the [NOTICE](./NOTICE). You may fork, modify and redistribute, keeping the copyright notice and NOTICE and naming the source repository:

[CallMeGuLab/dsh-purge-safe](https://github.com/CallMeGuLab/dsh-purge-safe)

Renaming and reselling the original as-is, stripping attribution, impersonating the author or claiming to be "official" is not permitted. Anything you redistribute is your responsibility, not the maintainers'.

## Notes

- Scope: wording, default policy and execution logic inside the local `@deepseek-ai/*` packages, plus override files and rule sets under `$DSH_HOME`.
- Use it for your own machine, offline fixtures, or engagements with written authorization only.

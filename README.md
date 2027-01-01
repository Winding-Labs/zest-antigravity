# Zest for Antigravity

Track your Antigravity sessions in Zest: automatic standups, token and cost
analytics, and a picture of how your team actually works across every AI tool.

## Install

The Zest installer finds Antigravity and does everything below for you:

    curl -fsSL https://meetzest.com/install.sh | sh

By hand:

    git clone --depth 1 https://github.com/Winding-Labs/zest-antigravity ~/.antigravity-zest/plugin
    agy plugin install ~/.antigravity-zest/plugin

Then run `/zest-login` in Antigravity.

Full instructions: https://meetzest.com/docs/plugins/antigravity/?utm_source=github.com&utm_medium=referral&utm_campaign=plugin-readme

## How it works

The plugin's hooks run when a conversation starts and when each turn ends.
They start a short background process that reads the conversation's
transcript, redacts it on your machine with the same privacy pipeline every
Zest plugin uses, and uploads what is new: your prompts, Antigravity's
replies, the model, token counts and which tools ran. Never the model's
thinking, tool arguments or tool output. A sub-agent's work is part of the
session that started it.

## Commands

| Command | What it does |
|---|---|
| `/zest-login` | Connect this computer to your Zest workspace |
| `/zest-logout` | Sign out of Zest |
| `/zest-status` | Sign-in, workspace, sync state and hooks |
| `/zest-sync` | Upload now |
| `/zest-standup` | Generate today's standup |
| `/zest-enable` | Turn uploading back on |
| `/zest-disable` | Pause uploading (sessions keep queuing locally) |
| `/zest-workspace` | View or switch workspace |
| `/zest-privacy` | View or configure redaction |
| `/zest-ignore` | Stop tracking the current folder in every agent on this computer, and delete the sessions Zest has from it within about an hour, for good |
| `/zest-unignore` | Track the current folder again in every agent on this computer; within the hour, its sessions are kept |

## Update

    git -C ~/.antigravity-zest/plugin pull --ff-only
    agy plugin install ~/.antigravity-zest/plugin

## Runtime

The plugin fetches its compiled runtime from this repository's GitHub
Releases on first use (one time, about 30 MB) and checks its SHA-256. Set
`ZEST_BINARY_PATH` to point at a local binary or `ZEST_DOWNLOAD_BASE_URL` to
use an internal mirror.

## Uninstall

    agy plugin uninstall zest

Then delete `~/.antigravity-zest` and `~/.zest/bin/antigravity`.

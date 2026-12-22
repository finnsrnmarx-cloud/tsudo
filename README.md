# tsudo Releases

This repository holds tsudo's signed installers (on its Releases page), release notes, policies and support issues. The application source code is private and is not published here.

tsudo is a free, accountless Mac app for running local language models with supervised coding, browser and Mac app tools. No model is bundled. The model runs on your Mac. See [PRIVACY.md](PRIVACY.md) for when your Mac contacts other services, [SECURITY.md](SECURITY.md) for what each Access setting allows, and [KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md) for what does not work yet.

## Requirements

- A Mac with Apple silicon and macOS 26 or newer.
- Enough memory for a model, as in the table below. For coding with tools, plan on 16 GB or more.
- Disk space for each model, from under 1 GB to 20 GB or more. tsudo shows a download's size before it starts.

## Install

1. Download the newest DMG and its `.sha256` file from this repository's Releases page.
2. Check them as described below.
3. Open the DMG, drag tsudo to Applications and open it normally. Do not bypass Gatekeeper for an unsigned or rejected copy.

## Check your download

In Terminal, in the folder that holds both files, with `<version>` replaced by the number in the DMG's name, such as 0.5.0:

    shasum -a 256 -c tsudo-<version>-arm64.dmg.sha256
    spctl --assess --type open --context context:primary-signature -v tsudo-<version>-arm64.dmg

The first prints `OK` and the second `accepted`. After installing:

    codesign -dv "/Applications/tsudo.app" 2>&1 | grep TeamIdentifier

This must print `TeamIdentifier=WD6W6K6MR3`.

## Pick a model

tsudo suggests a model for your Mac's memory, from its own benchmark of nine models on one Mac (M5 Pro, 48 GB). The table is in Settings › Model › Open Add Model Guide. Figures for other Macs are estimates. Each model has its own license; read it on the model's page.

| Mac memory | A good first model | Notes |
|---|---|---|
| 8 GB | MiniCPM5 2B, Q8_0 GGUF | About 3.6 GB in use. Qwen3.5 4B also reads pictures. |
| 16 GB | MiniCPM5 15B-A2.5B, Q4_K_M GGUF | About 10 GB in use. |
| 24 GB | MiniCPM5 15B-A2.5B, Q4_K_M GGUF | Or Ternary Bonsai 27B PQ2_0 (needs an M3 or later), or Qwen4 35B-A3B at about 1.5 bits, which reads pictures. |
| 32 GB | Qwen4 35B-A3B, 4-bit GGUF | Part of it is read from the SSD, so it is slower than on 48 GB. |
| 48 GB | Qwen4 35B-A3B, 4-bit GGUF or MLX | Reads pictures. Flint v1.1 is the choice for code. |
| 64 GB | Qwen4 35B-A3B, 4-bit | With room for a helper model, or Qwen3.8 Flash-Next Q2_0. |
| 128 GB and more | Qwen3.8 Flash-Next, Q2_0 GGUF or larger | |

To download a model, choose File › Download Model from Hugging Face…. The window shows tsudo's picks, searches Hugging Face, and lists every version of a model with its size and whether it fits your Mac. Nothing downloads until you click the Download button, which shows the size. The tab On this Mac lists models you already have, also from LM Studio and Hugging Face. To add one from another place, choose File › Import Model… and pick a .gguf file (for a model that comes in several files, any one of them) or a complete MLX folder.

## Permissions

All are optional, and macOS asks only when a feature needs one.

- Accessibility: reads a window's text for Appshots, and lets a chat read, click and type in Mac apps.
- Screen Recording: captures a window for Appshots, and lets a chat see Mac app windows.
- Administrator password: only if you set a custom GPU memory limit in Settings › Memory. The limit applies to the whole Mac until you restart.
- Keychain: used only if you turn on Remember token in Mac Keychain for Hugging Face, or sign in to a connector.
- Desktop, Documents, Downloads, other apps, local network: macOS may ask before tsudo, or a program a chat runs, reads those folders, controls another app or reaches a device on your network.

tsudo never needs Input Monitoring.

## Update

This version does not check for updates. To update, download the new DMG and check it as above, quit tsudo, and drag the new app to Applications, replacing the old one. Your chats, settings and models stay.

## Uninstall and delete your data

These steps follow the places tsudo writes to, but they have not yet been run on a clean Mac.

1. Copy out anything you want to keep, such as work in a kept agent worktree, and projects you made with Create Project (File › Open Workspace…, under New project): each is a folder named with a long ID in the `ManagedWorkspaces` folder, inside the data folder that step 3 deletes. In Settings › Extensions, click Sign Out for each connector, so the service revokes the sign-in where it supports that, then remove it.
2. Quit tsudo and move it from Applications to the Trash.
3. Delete its chats and their earlier copies, screenshots, Revert copies, Local Chat's folder, projects made with Create Project, agent worktrees, skills, browser logins, downloaded models, caches and settings:

       rm -rf "$HOME/Library/Application Support/com.finnmarx.localagent"
       rm -rf "$HOME/Library/Caches/com.finnmarx.localagent"
       rm -rf "$HOME/Library/HTTPStorages/com.finnmarx.localagent"
       rm -rf "$HOME/Library/Saved Application State/com.finnmarx.localagent.savedState"
       defaults delete com.finnmarx.localagent

4. Delete a saved Hugging Face token, then any connector sign-ins left in the Keychain. Repeat each of the last two lines until it says the item could not be found:

       security delete-generic-password -s com.finnmarx.localagent -a huggingface-token
       security delete-generic-password -s com.finnmarx.localagent.mcp.oauth
       security delete-generic-password -s com.finnmarx.localagent.mcp

5. Reset its macOS permissions:

       tccutil reset All com.finnmarx.localagent

6. If a chat worked in an agent worktree of a Git repository, run `git worktree prune` in that repository so Git forgets the deleted worktree.

Models you imported from elsewhere and folders you connected with Choose Existing Folder are not touched. Older copies of chats may remain in Time Machine backups.

## License

Free of charge, under the terms in [BETA-LICENSE.txt](BETA-LICENSE.txt). Third-party components and their licenses are listed in `THIRD_PARTY_NOTICES.html`, in each release's folder here and inside the app.

## Report a problem

Read [KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md) first, then open an issue at https://github.com/finnsrnmarx-cloud/tsudo/issues (needs a GitHub account), or email support@tsudo.dev. Never attach credentials, model weights, prompts, private files, or browser sessions. You can attach a bundle from Settings › Support › Export Redacted Diagnostics…, after reading it. Report security problems privately at https://github.com/finnsrnmarx-cloud/tsudo/security/advisories/new.

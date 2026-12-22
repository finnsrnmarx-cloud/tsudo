# tsudo Privacy Policy

Last updated: December 21, 2026

tsudo runs language models and agent tasks on your Mac. It does not require an account. Nothing is sent to the developer: there are no analytics, and no prompts, workspace contents, browser contents, model files, or unique tracking identifiers. Other services receive data only in the cases listed under Network activity and Connectors.

## Data stored on your Mac

tsudo keeps these in `~/Library/Application Support/com.finnmarx.localagent`: chats with their titles (the first words of your first message, unless you rename them) and tool results (for the latest task of each chat also the IDs and digests of its tool calls), the text of messages waiting to be sent, up to three earlier copies of the chat database (made each time you quit tsudo), the copy from before an update changed the database (30 days), records that could not be read (30 days, or until you delete any chat), parts of stopped downloads (until you finish or delete them), screenshots and files saved in a chat, copies of files from before the agent changed them (for Revert), files that chats without a workspace make (Local Chat's folder, which all of those chats share), projects you make with Create Project (File › Open Workspace…), agent worktrees, your skills, settings, downloaded models, and a separate browser profile that can hold cookies, history and site logins. Some settings are also kept in the app's macOS preferences. If you restore an earlier copy of your chats, the damaged database stays as `….damaged-<date>` until you delete it. While Splash runs, part of a long chat is kept in a file on your SSD. The file has no name, so other programs cannot open it by name, and macOS frees it when Splash ends.

If you let other programs use tsudo's model, tsudo keeps its on/off setting, port and loading choice with its settings, and the key in your macOS Keychain. tsudo does not save what programs ask or what the model answers. To answer the next request faster, the engine can keep a program's last prompt in memory until another prompt takes its place, you turn the feature off (MLX), or the model is unloaded. With Splash, part of a long prompt can also be in Splash's nameless file on your SSD.

`~/Library/Caches/com.finnmarx.localagent` holds caches. The visible browser keeps its page cache there. Chats with GGUF models and model lookups on Hugging Face no longer go through macOS's web cache; in tsudo 0.5.0 beta 5 and earlier they could leave copies there, which stay until you delete that folder.

tsudo does not add its own encryption to these files. The browser profile's logins are not protected by the Keychain, so other programs running under your macOS account can read them. Settings › General › Clear Browser Data signs you out of every site in tsudo's browser and removes its cookies, history, downloads and the caches inside its profile. The visible browser's page cache, in `~/Library/Caches/com.finnmarx.localagent/Browser`, stays until you delete that folder.

Time Machine skips saved chat files, Revert copies, tool outputs, the browser profile and downloaded models, though a model that is loaded while a backup runs can still be copied. It backs up the rest, including the chat database (with images attached to messages) and its earlier copies, Local Chat's folder, your projects, agent worktrees and skills. It does not back up `~/Library/Caches`.

Hugging Face tokens stay in memory unless you turn on **Remember token in Mac Keychain**. In tsudo 0.5.0 beta 5 and earlier, a lookup made with a token could leave a copy of it in macOS's web cache for tsudo, which stays until you delete `~/Library/Caches/com.finnmarx.localagent`. Connector sign-ins are kept in the macOS Keychain. Imported models and workspaces are saved as macOS security-scoped bookmarks.

## Network activity

The model runs on your Mac. Your Mac contacts other services in these cases:

- Model downloads, and looking up a model's files before one, contact Hugging Face. Opening the download window sends nothing: pressing a model, its button elsewhere in tsudo, or searching does. No model downloads until you start it.
- The browser visits sites you or the model open, and web searches go to DuckDuckGo. The visible browser does not contact Google or other services on its own.
- Pages opened from your workspace can load libraries only from cdnjs, jsDelivr and unpkg, and fonts only from Google Fonts (fonts.googleapis.com and fonts.gstatic.com), so a page that uses Google Fonts contacts Google. They can contact no other site.
- Connectors send their calls to the services you added (see Connectors). After a connector call that worked, tsudo also downloads up to four image, audio or video links found in its result, but only from the service's own site, the sites it signs in at, and sites you allowed on the connector's card. Links to other sites are not opened.
- Programs a chat runs can use the network freely.
- Letting other programs use the model opens an address on your Mac only (127.0.0.1). Other devices cannot reach it, and tsudo sends nothing out. What a program does with the answers is up to that program. It also works in Offline.

In Reduced requests or Bypass permissions, or once you have allowed browsing or commands in a chat, the model acts without asking each time, so a website or program can receive anything that chat can read. In Ask for new access, a chat holding your files asks once for each new website it sends to; in Always ask it asks every time.

Normal, Allowed domains and Offline control tsudo's own network use. In Allowed domains and Offline, chats cannot run commands or control Mac apps, and switching to either ends programs that chats started. A program that detaches itself keeps running with its network, and neither setting affects your Terminal or other apps. Only turning off every network interface gives a true air gap.

This version does not check for updates.

## Connectors

A connector links an online service, such as an image generator, to your chats. You add it in Settings › Extensions and sign in through your browser; the sign-in tokens stay in the macOS Keychain. Each call sends the service the arguments the model chose, which can include anything the chat can read, and a call may spend the service's credits. A connector call asks you every time, except in a chat on Bypass permissions, and except tools the connector labels read-only once you turn on Trust read-only labels for it; those then follow the chat's Access. Results are treated as untrusted. Files a service returns, and up to four media links in a result (see Network activity), are saved in the chat. Sign Out revokes the sign-in at the service when the service supports that. Remove deletes the sign-in from your Keychain but does not yet revoke it at the service, so sign out first.

## Diagnostics

tsudo does not upload diagnostics automatically. If you choose to export a diagnostic bundle, it is created locally for you to inspect and share manually. The default export excludes prompts, file contents, browser contents, credentials, access tokens, and model weights.

## macOS permissions

All are optional. tsudo asks for Accessibility and Screen Recording only when a feature needs them: Appshots, or a chat using Mac apps. It never needs Input Monitoring. Setting a custom GPU memory limit asks for an administrator password, and the limit applies to the whole Mac until it restarts. macOS may also ask before tsudo, or a program a chat runs, reads your Desktop, Documents or Downloads folder, controls another app, or reaches a device on your local network. You can revoke these permissions in System Settings › Privacy & Security.

While a chat works in an app, tsudo keeps a live picture of that one window from its first action there until the task ends. macOS shows its screen-recording indicator for that time. A few seconds of small pictures are kept in memory, never on disk. While tsudo plays a game it also watches for your keyboard and mouse, only to stop as soon as you use them; it does not record which keys you press.

## Deletion

Deleting a chat removes its messages, tool history, saved files and screenshots, and Revert copies, overwrites its messages in the chat database, and stops the programs it started, except any that detached themselves. Some copies stay:

- A goal you set for it with Set Goal… stays in the chat database, and so in its earlier copies and backups, until you delete tsudo's data folder.
- Its messages, including images and Appshots attached to them, stay in the earlier copies of the chat database until tsudo has quit normally three more times, and in the copy from before an update until it goes after 30 days.
- Files it wrote into Local Chat's folder, or into its agent worktree, stay there.
- Pages it opened and searches it made can stay in the history, cookies and cache of tsudo's browser, which all chats share, until you use Clear Browser Data; the visible browser's page cache stays until you delete `~/Library/Caches/com.finnmarx.localagent/Browser`.
- For a chat with a GGUF model that ran in tsudo 0.5.0 beta 5 or earlier, macOS's web cache for tsudo can still hold copies of its requests and replies from then, until you quit tsudo and delete `~/Library/Caches/com.finnmarx.localagent`.
- Copies may also remain in Time Machine backups.

This version has no single delete-all button. To remove everything, follow the uninstall steps in the README. Models you imported and folders you connected with Choose Existing Folder stay where you put them. Projects you made with Create Project are inside tsudo's data folder.

## Contact

Ask privacy questions by email to support@tsudo.dev, or in a public issue at https://github.com/finnsrnmarx-cloud/tsudo/issues (needs a GitHub account). Issues are public, so do not include private prompts, credentials, or workspace files. Report anything sensitive privately at https://github.com/finnsrnmarx-cloud/tsudo/security/advisories/new, or, without a GitHub account, by email to support@tsudo.dev.

# tsudo Security Policy

## Supported releases

Only the newest public beta or stable release receives security fixes. This is the first public release; from the next one on, the previous two signed installers stay available, but older builds may contain known issues, and an older build cannot open data that a newer one has upgraded (see KNOWN_LIMITATIONS.md). Updating is manual in this version: tsudo does not check for updates, so install new versions from the Releases page yourself.

## Reporting a vulnerability

Report it privately at https://github.com/finnsrnmarx-cloud/tsudo/security/advisories/new. Without a GitHub account, email support@tsudo.dev. Do not include model weights, credentials, prompts, browser sessions, or private workspace files. Include the tsudo version, macOS version, affected feature, reproduction steps, and a locally exported redacted diagnostic bundle if useful.

## Security boundary

- Inference is local and helper communication is authenticated over loopback or stdio.
- Each chat has its own Access setting. New chats use Ask for new access: tsudo asks once for each kind of access and remembers it for that chat. Always ask reviews every call. Full Access lets enabled tools act without routine prompts. Forget remembered access revokes what a chat remembered.
- Web pages, connector results, text read off your screen and skills that did not come from you are untrusted. In Ask for new access, once a chat has read such content, its next file change, command and Mac app step each ask once, naming where the content came from, and ask again when content from a new source arrives. A chat holding your files asks once for each new website it sends to. Always ask asks every time; Full Access does not ask. A hostile file already in your workspace does not count as outside content.
- Private files (SSH, cloud and Git credentials, keychains, browser profiles and tsudo's data folder, `~/Library/Application Support/com.finnmarx.localagent`) ask every time in Ask for new access and Always ask, and a helper reads only what its chat may read without asking. Full Access reads them without asking. Commands are not checked for them: a command can read anything your macOS account can. tsudo's caches in `~/Library/Caches/com.finnmarx.localagent`, which can hold copies of chats with GGUF models, are not covered.
- In Ask for new access, commands that start open, osascript, shortcuts, automator, launchctl, lsappinfo or screencapture ask every time. This reads only the command's own words, so it is a help, not a boundary: programs and scripts a command runs are not checked. Choose Always ask to see every command. Full Access lets commands open and control other apps.
- Using Mac apps works only in apps a chat may use, up to a level tsudo sets for each app. Login windows, security dialogs, password managers and tsudo itself are never used, System Settings is only seen, and terminals, code editors and the AI coding apps on tsudo's list can only be clicked. Any other app can be typed into once you allow it, and if that app runs commands or sends messages, that can happen without another question. A step that needs your real pointer asks once per app in each task, in every mode.
- A control that a page or app names like pay, buy, purchase, checkout, transfer, donate, subscribe or place order asks every time, in every mode, Full Access included. In Mac apps, in Ask for new access and Always ask, a control named like send, delete or confirm also asks; the built-in browser asks only about the payment words. These checks read the labels the page or app shows: a control can pay under another name, and in Full Access a command, or a script any command runs, can control an app without this question.
- A connector call asks every time, in every mode, except tools the connector labels read-only once you let those follow the chat's Access. A call may spend the service's credits. Remove deletes a connector's sign-in from your Keychain but does not yet revoke it at the service; Sign Out first.
- Skills are instructions only. They grant no tools, approvals or network access, and anything a skill asks for follows the chat's Access setting.
- Helpers run read-only investigations, on the chat's model or on a smaller downloaded model you set up. They get no approvals of their own and never run in Always ask chats.
- Pages opened from your workspace can load libraries only from cdnjs, jsDelivr and unpkg and fonts from Google Fonts, and can contact no other site.
- Allowed domains and Offline limit tsudo's own network use, and chats cannot run commands or control Mac apps in them. Switching to either ends programs chats started, but a program that detaches itself keeps running with its network, and your Terminal and other apps are not affected. Only turning off every network interface gives a true air gap.
- In Mac apps, login screens, authorization dialogs, password fields, Secure Input, DRM content, and unsupported Accessibility surfaces are outside autonomous control. In tsudo's built-in browser, a chat can type into a website's login form, password field included, as its Access setting allows.

## Release integrity

A build is publishable only after it is Developer ID signed, notarized, stapled, and accompanied by a SHA-256 checksum, SPDX SBOM and third-party notices, plus a signed Sparkle appcast once a release has an update feed. This version updates manually and has no appcast. Never install a build that fails Gatekeeper or whose checksum does not match.

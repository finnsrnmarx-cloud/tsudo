# tsudo 0.5.0-beta.3

The public beta of tsudo, a free Mac app that runs a language model on your own Mac and lets it work with your files, a browser and Mac apps, asking you before risky steps. It needs a Mac with Apple silicon and macOS 26 or newer. No model is included: the app suggests a size for your Mac's memory and downloads one only when you click Download.

## New in beta 3

- GGUF versions of Qwen4 now load: the GGUF engine is llama.cpp b13041 (was b10456). Qwen4's 11.5 GB n-gram table is read from the model file as needed instead of into memory; a 33 GB Qwen4-35B-A3B file was estimated at about 24 GB and used about 20 GB once loaded.
- Native MTP for GGUF: a GGUF that carries its own MTP layers can draft with them. Choose Native MTP in the model's Speculation setting. Measured with one Qwen4 35B-A3B GGUF on an M5 Pro with 48 GB: 70–78 tokens per second against 55–58 without it. It is experimental and untested on other models, and helpers do not run while it is on.
- tsudo no longer refuses to load a model that may not fit in memory. It still recommends a size for your Mac and shows its estimate, and then loads what you chose. A model that is too big can make the Mac slow, fill swap or end tsudo. Settings › Memory › "Refuse to load a model that may not fit" turns the old check back on. A Custom GPU limit you set still applies.
- A GGUF downloaded from Hugging Face is now named after its repository and file, such as "Qwen3.8-27B (Q5_K_M)", instead of whatever name is written inside the file, which was often just "Model". Its quantization and size are read correctly too. Models already in your library get the new name the next time they load.
- A gated model on Hugging Face now says so: agree to its terms on its page, then add a Read token under Advanced. Before, the download was tried anyway and failed with a message about a mistyped link.
- One part of a GGUF that is split into several files is refused when you add it, with the reason, instead of failing later at load.
- Downloading a complete MLX model now also fetches `chat_template.json` and `added_tokens.json` when the model has them.

## What it does

- Chats with GGUF and MLX models on your Mac. Qwen3.5, Qwen3.8 and Qwen4 are the models tested with tools. Other models can try tools too; a malformed tool call is refused and the model is asked to retry, never run or repaired.
- Runs Qwen4-35B-A3B on a 48 GB Mac: its 11.5 GB of n-gram tables are read from the model files instead of memory.
- Downloads models from Hugging Face with a list of every file, Select All, visible progress, and pause and resume. A downloaded model can be deleted.
- Works in a folder you choose, or, without one, in Local Chat's own folder inside tsudo's data, which all such chats share: reads and edits files, runs commands, shows each change, and asks first according to the chat's Access setting.
- Lets one message run for up to 1,000 model rounds and 2,500 tool calls. A run that reaches either limit gets one more round, without tools, to report how far it got. A goal keeps its own smaller budget of 48 rounds and 100 tool calls and stops exactly there.
- Opens your own pages and the websites you allow in a built-in browser. It asks before it presses a control labelled like paying, such as pay, buy, checkout or place order, in every Access mode. It goes by the label, so a control that pays under another name is not caught.
- With your permission, sees and uses the Mac apps you allow. Controls that macOS lets tsudo press directly, scrolling a listed element, and typing work in the background. Other clicks, scrolls and drags normally use your own pointer and bring the app to the front, after asking once per app in each task; if you keep your pointer, clicks and scrolls are tried in the background instead. This is experimental.
- Runs skills you write and start with /name, and uses online connectors such as Higgsfield, asking before each call, except calls to tools the service labels read-only once you choose to trust those labels; those follow the chat's Access. It can hand a read-only investigation to a helper.
- Reuses the unchanged start of a prompt between rounds, so later rounds start faster. On MLX, the N-gram cache can be turned on for Qwen4, and for Qwen3.5 and Qwen3.8 builds that load as text models: it speeds up replies that repeat earlier text, such as edits, and keeps the prompt reuse.
- MTP for Qwen4-35B-A3B on MLX: Get MTP head (in the model's settings) downloads only Qwen4's 0.5 GB MTP layer from mlx-community at a pinned version and checks it. With MTP on, the model drafts each next word with that layer and checks it, thinking included, and prompt reuse stays on. In the app on an M5 Pro, replies ran at 55–63 tokens per second instead of about 45 (42–53 instead of 29–31 in an earlier headless run). N-gram + MTP is offered as experimental, with a warning.
- Exports redacted diagnostics for bug reports, and clears the browser's logins from Settings.
- Explains every setting with an (i) beside it. One switch in Settings › General hides them all for a cleaner window, and shows them again.

## Limits in this beta

- Updates are manual. This version does not check for updates: download the next DMG from the Releases page, quit tsudo and replace the app. Your data stays.
- If you have an earlier test build called Local Agent, quit it and move it to the Trash after installing tsudo. tsudo keeps its chats, models, settings and Mac permissions. Connectors you signed in to there may ask you to sign in again.
- Long prompts are slow, and how fast a model runs depends on its size, your Mac's memory and the prompt.
- Qwen4 calls tools correctly with thinking on, which is the default. With thinking off its calls come out malformed and are refused. After a reply that was all thinking, or two empty replies in a row, tsudo turns thinking off until a round succeeds, and for the rest of the task after two all-thinking replies in a row. A refused call does not count as success, so on Qwen4 such a task can end with refused calls.
- Helpers send their rounds with thinking off, so on Qwen4 itself their tool calls are refused, and helpers do not run while MTP or N-gram + MTP is on. With Qwen4, a helper works only as a smaller helper model you set up, with speculation off.
- Using Mac apps is experimental and needs macOS Accessibility and Screen Recording. If you keep your pointer when tsudo asks for it, clicks and scrolls go to the app in the background, and some apps ignore those. Protected screens such as login windows cannot be controlled.
- Replies can claim more than was checked. Read the approvals, diffs and the browser's own record of what happened, and test results yourself.
- Allowed domains and Offline limit tsudo's own network use. They are not a sandbox for your other apps. A program a chat starts in the background keeps running after the task ends (Stop during the task ends it), until you press Emergency Stop, switch to Allowed domains or Offline, quit tsudo or delete the chat. A program that detaches itself keeps running even then.
- The browser's logins are not protected by the Keychain. The browser cannot play protected video or audio.
- This is a beta: it can contain errors or lose data. Keep backups of work that matters.

The full list is in KNOWN_LIMITATIONS.md. Privacy and security details are in PRIVACY.md and SECURITY.md.

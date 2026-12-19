# tsudo 0.5.0-beta.8

The public beta of tsudo, a free Mac app that runs a language model on your own Mac and lets it work with your files, a browser and Mac apps, asking you before risky steps. It needs a Mac with Apple silicon and macOS 26 or newer. No model is included: the app suggests a size for your Mac's memory and downloads one only when you click Download.


## New in beta 8

Splash, a faster engine, built in
- tsudo now includes Splash 1.8.1, Inco AI's open-source Metal engine (Apache-2.0), and uses it by default for the models it supports: Qwen4 35B-A3B (GGUF and MLX), Qwen3.8 Flash-Next, Flint and Ternary Bonsai 27B (Prism's 2-bit GGUF). Splash runs inside tsudo, offline and only on this Mac. On an M5 Pro with 48 GB:
  - Qwen4 wrote 111 to 200 tokens per second in everyday chat and up to 470 for rewrites, against 55 to 112 before, and read prompts at about 2,600 tokens per second.
  - Qwen3.8 Flash-Next, which is bigger than the Mac's memory, wrote 72 to 145 tokens per second against 30 to 33. Flint wrote 130 to 184 against 75 to 79, and Ternary Bonsai 27B 74 to 335 against about 30 on MLX.
- Splash drafts ahead with a small model of its own for each family. "Get Splash draft", in the model's settings, downloads it once at a pinned version and checks it: 0.8 GB for Qwen4 and Flint, 1.2 GB for Flash-Next, 3.85 GB for Ternary Bonsai. Until then the model runs on its own engine.
- Engine, in the model's Advanced settings, is Auto (Splash where it can run, otherwise the model's own engine), the model's own engine (llama.cpp or MLX), or Splash. In tsudo's tool check Splash picked the exact tool slightly less often, 21 of 25 against 23 on llama.cpp, and none of its picks was unsafe; choose the model's own engine for the most exact tool choice.
- Splash needs an M3 or later, macOS 26.4 or later, and at least 24 GB of memory for Qwen4 and Ternary Bonsai, 36 GB for Flint and 48 GB for Flash-Next. Other Macs and other models run as before.
- With Splash inside, the app is about 1.2 GB.

Long contexts and pictures
- On Splash, Qwen4 loads with its whole 1,048,576-token context: Splash keeps a long conversation's memory in a cache on the SSD (a quarter of the free space at most, and at most 32 GB) instead of swapping. A 1M-token Qwen4 setup with its image add-on loaded in 25 s and used about 27 GB.
- On llama.cpp, the context now stops where more of the model would have to be read from the SSD: for Qwen4 on a 48 GB Mac, 786,432 tokens. The slider stops there, and a saved setup above it loads at the limit with a note. Before, a 1M setup on llama.cpp ran at about 41 tokens per second and pushed the Mac into swap.
- A picture added to a long chat is read on top of what the model already read, on Splash too: 0.55 s in a 53,000-token chat, against 1.25 s on MLX in beta 7.
- A GGUF's image add-on works on Splash: Qwen4 with its add-on read a test picture's text and shapes correctly.

Faster MLX
- MLX 0.33.1, and larger reading steps while a chat is short: Qwen4 on MLX reads prompts about 2.2 times as fast (2,042 against 921 tokens per second for a 4,600-token prompt), with about 1 GiB more memory at the peak.

Finding models
- A new download window: tsudo's picks (models it tested, with what was measured), Hugging Face search, every build of a model with its size and whether it fits this Mac, the model's description and Open on Web, and a tab for models already on this Mac (your ~/Models folder and LM Studio's and Hugging Face's caches). The exact link view is still there, and the window says beside the button why a selection cannot be downloaded.
- Suggestions by memory, from tsudo's nine-model benchmark: MiniCPM5 2B for 8 GB, MiniCPM5 15B-A2.5B for 16 and 24 GB, Qwen4 35B-A3B for 32 to 96 GB, and Qwen3.8 Flash-Next for 128 GB and more.
- Each model starts with the fastest settings it supports, still changeable.
- Ternary Bonsai 27B on MLX can draft with its own MTP head: about 13% faster prose and 25% faster code.
- Every mixture-of-experts GGUF can keep some layers' experts on the SSD when it does not fit, with a choice in its settings.

Tool calls
- More of the call forms written by models without an adapter are read (Mellum's and maple's among them), and a repeated </parameter> is dropped instead of the call being refused.

The window
- The model settings panel hides and shows from the toolbar, as the chat list and the workbench do.
- "Find a Model" opens the model search, a build list's arrow turns as it opens, and the model panel names Splash when Splash runs the model.

## Also new in beta 7

Pictures without the wait
- With Qwen4 on MLX, a screenshot or picture in a long chat is read on top of what the model already read, instead of the whole chat again. In a 53,000-token chat the picture round took 1.25 s instead of 40 s on an M5 Pro with 48 GB, and a picture now fits where it was refused for memory before.

Mac apps in the background
- Shortcuts for an app behind your other windows (Select All, Bold, New) go through that app's own menus, so they work without taking your keyboard.
- When a command needs the app in front, tsudo brings it forward without asking, keeps it there for the task, and puts your app back when the task ends. Your pointer still asks first, moving the mouse still pauses, and Escape twice stops.
- A command that is dimmed because its app is in the background now says why, and tsudo no longer types blindly into an app with no text field.
- Fast computer use (beta), in Settings › General › Background tools, keeps clicks and scrolls in the background by default, adds background workers (up to 3, one Mac app each, taking turns on the model) and only one chat at a time ever uses your pointer. It is off unless you turn it on.

Drawing, video and voice
- tsudo's own browser can draw on a web canvas in the background, with its own purple cursor you can watch in the Browser panel. A stroke only lands on a drawing surface, never on a button.
- Attach a video and it becomes up to 4 frames the model can look at. Its sound is not read.
- A microphone button starts macOS Dictation in the message box. macOS does the listening; tsudo never hears the audio.

Smaller Macs
- A 24 GB Mac is offered Qwen4 35B-A3B at about 1.5 bits (about 12-13 GB in use), runs at most 2 workers, and sends slightly smaller screenshots.

## What it does

- Chats with GGUF and MLX models on your Mac, through llama.cpp, MLX or Splash. Qwen3.5, Qwen3.8 and Qwen4 are the models tested with tools. Other models can try tools too; a malformed tool call is refused and the model is asked to retry, never run or repaired.
- Runs Qwen4-35B-A3B on a 48 GB Mac: its 11.5 GB of n-gram tables are read from the model files instead of memory.
- Downloads models from Hugging Face with a list of every file, Select All, visible progress, and pause and resume. A downloaded model can be deleted.
- Works in a folder you choose, or, without one, in Local Chat's own folder inside tsudo's data, which all such chats share: reads and edits files, runs commands, shows each change, and asks first according to the chat's Access setting.
- Lets one message run for up to 1,000 model rounds and 2,500 tool calls. A run that reaches either limit gets one more round, without tools, to report how far it got. A goal keeps its own smaller budget of 48 rounds and 100 tool calls and stops exactly there.
- Opens your own pages and the websites you allow in a built-in browser. It asks before it presses a control labelled like paying, such as pay, buy, checkout or place order, in every Access mode. It goes by the label, so a control that pays under another name is not caught.
- With your permission, sees and uses the Mac apps you allow. Controls that macOS lets tsudo press directly, scrolling a listed element, and typing work in the background. Other clicks, scrolls and drags normally use your own pointer and bring the app to the front, after asking once per app in each task; if you keep your pointer, clicks and scrolls are tried in the background instead. This is experimental.
- Runs skills you write and start with /name, and uses online connectors such as Higgsfield, asking before each call, except calls to tools the service labels read-only once you choose to trust those labels; those follow the chat's Access. It can hand a read-only investigation to a helper.
- Reuses the unchanged start of a prompt between rounds, so later rounds start faster. On MLX, the N-gram cache can be turned on for Qwen4, and for Qwen3.5 and Qwen3.8 builds that load as text models: it speeds up replies that repeat earlier text, such as edits, and keeps the prompt reuse.
- MTP for Qwen4-35B-A3B on MLX uses the MTP layer in the model's own folder when it has one (Unsloth's upload does); otherwise Get MTP head (in the model's settings) downloads only Qwen4's 0.5 GB MTP layer from mlx-community at a pinned version and checks it. The model drafts several words with that layer and checks them all, thinking included, and prompt reuse stays on. N-gram + MTP, which also copies ahead where the reply repeats earlier text, is the starting mode and is still marked experimental.
- Exports redacted diagnostics for bug reports, and clears the browser's logins from Settings.
- Explains every setting with an (i) beside it. One switch in Settings › General hides them all for a cleaner window, and shows them again.

## Limits in this beta

- Background workers cannot always read what an app shows (they get no picture); the chat checks their results.
- A game with other heavy apps open (for example Minecraft and Chrome beside a 24 GB model) can push a 48 GB Mac into swap.
- The 24 GB preset has not been run on a 24 GB Mac yet.

- Updates are manual. This version does not check for updates: download the next DMG from the Releases page, quit tsudo and replace the app. Your data stays.
- If you have an earlier test build called Local Agent, quit it and move it to the Trash after installing tsudo. tsudo keeps its chats, models, settings and Mac permissions. Connectors you signed in to there may ask you to sign in again.
- How fast a model runs depends on its size, your Mac's memory, the engine and the prompt. On an M5 Pro with 48 GB, Qwen4 writes new prose at about 115 tokens per second on Splash and 55 to 70 on its own engines. Speed-ups help most on code and rewrites.
- Contexts above 262,144 tokens were tried only with Qwen4, on Splash and on llama.cpp, on one 48 GB Mac.
- Splash has been run only on an M5 Pro with 48 GB. It cannot read Ternary Bonsai's MLX build (use its PQ2_0 GGUF), and models of other families, such as Mellum, maple and MiniCPM5, run on their own engines.
- Switching chats while a model is still loading can leave it loaded until the next model change.
- Qwen4 calls tools correctly with thinking on, which is the default. With thinking off its calls come out malformed and are refused. After a reply that was all thinking, tsudo now keeps Qwen4's thinking on with a short limit instead of turning it off; if that retry is all thinking too, the next round runs without thinking.
- Helpers run one at a time. On a GGUF model a helper takes the chat's place in the engine, so the chat's prompt may be read again after it; how long that takes has not been measured.
- Using Mac apps is experimental and needs macOS Accessibility and Screen Recording. If you keep your pointer when tsudo asks for it, clicks and scrolls go to the app in the background, and some apps ignore those. Protected screens such as login windows cannot be controlled.
- Replies can claim more than was checked. Read the approvals, diffs and the browser's own record of what happened, and test results yourself.
- Allowed domains and Offline limit tsudo's own network use. They are not a sandbox for your other apps. A program a chat starts in the background keeps running after the task ends (Stop during the task ends it), until you press Emergency Stop, switch to Allowed domains or Offline, quit tsudo or delete the chat. A program that detaches itself keeps running even then.
- The browser's logins are not protected by the Keychain. The browser cannot play protected video or audio.
- This is a beta: it can contain errors or lose data. Keep backups of work that matters.

The full list is in KNOWN_LIMITATIONS.md. Privacy and security details are in PRIVACY.md and SECURITY.md.

# tsudo 0.5.0-beta.7

The public beta of tsudo, a free Mac app that runs a language model on your own Mac and lets it work with your files, a browser and Mac apps, asking you before risky steps. It needs a Mac with Apple silicon and macOS 26 or newer. No model is included: the app suggests a size for your Mac's memory and downloads one only when you click Download.

## New in beta 7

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

## Also new in beta 6

Faster replies
- A loaded model now reads the open chat (its instructions, tools and earlier messages) while you write, so Send waits only for your new words. On an M5 Pro with 48 GB the first words came 0.07 to 0.38 seconds after Send instead of 1.7 to 8.8 seconds, across six models.
- A second chat with the same model and setup uses the model already loaded instead of loading it again.
- Picking a model or starting a new chat no longer stops the window for seconds: reading a model file's details is about 20 times faster.
- Qwen4-35B-A3B on MLX now starts with N-gram + MTP, using the MTP layer that comes in its own folder (nothing extra to download), and it checks up to seven drafted words at a time. In runs of the engine on an M5 Pro, replies came at about 70 tokens per second for prose, 104 for code and 130 for rewrites, against 61 to 62 with it off. The model still checks every drafted word before it is kept; the wording can differ slightly from a reply with speed-ups off.
- Drafts per step (model settings, Advanced) lets you fix how many words are drafted at once; Auto was the fastest overall.
- Every profile (Fast, Balanced, Long, Max Speed) now keeps the model's fastest measured mode instead of turning speed-ups off.
- llama.cpp is updated to b13171, its latest release.

Bigger models on less memory
- Qwen3.8 Flash-Next (125B) runs on a 48 GB Mac: the experts of some layers are read from the SSD instead of kept in memory, and the model panel says how many. On an M5 Pro with 48 GB it wrote at about 30 tokens per second.
- Qwen4 MLX builds that store their n-gram table in many parts, as Unsloth's current upload does, load at about 22 GB instead of about 32 GB.

Pictures
- Qwen4 on MLX now reads pictures and screenshots itself, through Qwen4's own picture processing. In a test it read the text in a picture and where things were, and replies without a picture ran as fast as before.
- Image input starts on for any model where a picture fits in memory. A saved setup that was off only by the earlier rule is switched on once, with a note in the model panel.
- The image reader (for models that cannot see) now copies every piece of text word for word, then says where each thing is, as a region and a position from the left and the top. It gives every picture enough detail to read small text: in a test with the Qwen3.5 4B reader, text it had misread before was read exactly.

The window and settings
- Fixed: in a long chat the window could freeze for minutes. The chat now shows its newest messages, and "Show earlier messages" adds older ones.
- Less lag while a reply streams.
- Model settings now take effect when you Load or Send. With a model loaded, "Apply and reload model" does both, and the panel says what the loaded model really uses.
- The model panel is simpler: profile, context, maximum response, Faster replies and Image input come first, and everything else is under Advanced.
- Context can go up to each model's own maximum (for Qwen4, 1,048,576 tokens), and a chat is compacted at 95% of it instead of 80%.
- Liquid Glass is gone: choose System, Light or Dark, and your own colours by hex.
- Settings › General counts the tokens written and read so far.
- Each recognised model family (Qwen3.8, Qwen4, MiniCPM5, Flint) starts with its maker's recommended settings and its fastest measured mode, and MiniCPM5 and Flint GGUFs call tools in their own format.
- A web page in the built-in browser can no longer reach servers on your local network.

## Also new since beta 4 (beta 5)

- Qwen4-35B-A3B GGUF files have their own adapter: Qwen4's own tool format and thinking levels (Low, Medium, XHigh).
- When a reply says the model will act next but sends no tool call, tsudo asks it once to send the call or say it is finished.
- Thinking Off for Qwen4 GGUF files no longer sends an effort word their template does not accept.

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
- MTP for Qwen4-35B-A3B on MLX uses the MTP layer in the model's own folder when it has one (Unsloth's upload does); otherwise Get MTP head (in the model's settings) downloads only Qwen4's 0.5 GB MTP layer from mlx-community at a pinned version and checks it. The model drafts several words with that layer and checks them all, thinking included, and prompt reuse stays on. N-gram + MTP, which also copies ahead where the reply repeats earlier text, is the starting mode and is still marked experimental.
- Exports redacted diagnostics for bug reports, and clears the browser's logins from Settings.
- Explains every setting with an (i) beside it. One switch in Settings › General hides them all for a cleaner window, and shows them again.

## Limits in this beta

- Background workers cannot always read what an app shows (they get no picture); the chat checks their results.
- A game with other heavy apps open (for example Minecraft and Chrome beside a 24 GB model) can push a 48 GB Mac into swap.
- The 24 GB preset has not been run on a 24 GB Mac yet.

- Updates are manual. This version does not check for updates: download the next DMG from the Releases page, quit tsudo and replace the app. Your data stays.
- If you have an earlier test build called Local Agent, quit it and move it to the Trash after installing tsudo. tsudo keeps its chats, models, settings and Mac permissions. Connectors you signed in to there may ask you to sign in again.
- Long prompts are slow, and how fast a model runs depends on its size, your Mac's memory and the prompt. Speed-ups help most on code and rewrites; new prose runs at about 70 tokens per second with Qwen4 on an M5 Pro.
- A round with a picture on an MLX model reads the whole prompt again, so it is slower than a round without one. A window above 262,144 tokens of context has not been tried.
- Qwen4 calls tools correctly with thinking on, which is the default. With thinking off its calls come out malformed and are refused. After a reply that was all thinking, tsudo now keeps Qwen4's thinking on with a short limit instead of turning it off; if that retry is all thinking too, the next round runs without thinking.
- Helpers run one at a time. On a GGUF model a helper takes the chat's place in the engine, so the chat's prompt may be read again after it; how long that takes has not been measured.
- Using Mac apps is experimental and needs macOS Accessibility and Screen Recording. If you keep your pointer when tsudo asks for it, clicks and scrolls go to the app in the background, and some apps ignore those. Protected screens such as login windows cannot be controlled.
- Replies can claim more than was checked. Read the approvals, diffs and the browser's own record of what happened, and test results yourself.
- Allowed domains and Offline limit tsudo's own network use. They are not a sandbox for your other apps. A program a chat starts in the background keeps running after the task ends (Stop during the task ends it), until you press Emergency Stop, switch to Allowed domains or Offline, quit tsudo or delete the chat. A program that detaches itself keeps running even then.
- The browser's logins are not protected by the Keychain. The browser cannot play protected video or audio.
- This is a beta: it can contain errors or lose data. Keep backups of work that matters.

The full list is in KNOWN_LIMITATIONS.md. Privacy and security details are in PRIVACY.md and SECURITY.md.

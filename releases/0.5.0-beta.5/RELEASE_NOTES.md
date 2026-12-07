# tsudo 0.5.0-beta.5

The public beta of tsudo, a free Mac app that runs a language model on your own Mac and lets it work with your files, a browser and Mac apps, asking you before risky steps. It needs a Mac with Apple silicon and macOS 26 or newer. No model is included: the app suggests a size for your Mac's memory and downloads one only when you click Download.

## New in beta 5

- Qwen4-35B-A3B GGUF files, one-file or in two files, now have their own adapter: tools are given in Qwen4's own format and thinking has the same levels as on MLX (Low, Medium, XHigh). Before, they used a general tool format and had no thinking levels. In a test of a four-step file task through tsudo's own loop, a 4-bit build and the 2-bit and 1.5-bit Unsloth versions each finished every step.
- When a reply says the model will act next but sends no tool call, tsudo now asks it once to send the call or say it is finished, at most twice per task, instead of ending the run there.
- Thinking Off for Qwen4 GGUF files no longer sends an effort word their template does not accept.
- In a long Minecraft test with the Qwen4 GGUF and its image add-on, the model went further than in any earlier test, though it did not finish the task.

## Also new since beta 3 (beta 4)

- A Qwen4 GGUF can read pictures and screenshots. In the model panel, Get image add-on downloads Qwen4's 0.9 GB image add-on (`mmproj-F16.gguf` from unsloth/Qwen4-35B-A3B-GGUF, at a pinned version) and checks it. In a test on an M5 Pro with 48 GB it read an app screenshot correctly in under half a second and added about 0.4 GB of memory. It also pairs with modified builds of Qwen4, and the panel says that picture reading with such a build is untested.
- An image reader for models that cannot see. Settings › Model › "Image reader for models that cannot see" offers Qwen3.5 4B (3.4 GB) or Qwen3.5 2B (1.95 GB), each a small model that can see, kept loaded beside the chat's model. When a chat's model cannot read pictures, such as Qwen4 on MLX or K2 Horizon, the reader describes screenshots and attached pictures to it in words, and the model can ask it a question about a window. In tests each answer took 1 to 3 seconds once the reader was loaded. What it says may be wrong, and it has not yet been tried in a long game.
- When a model cannot see a window that is only a picture, such as a game, tsudo now says so, and tells the model not to guess.
- GGUF models that come in several files, including the standard small Qwen4 versions, now download, add and load as one model. A two-file Qwen4 keeps its lookup table on disk as a one-file one does: on a 48 GB Mac the 2-bit version (24.5 GB of files) was estimated at 14.7 GB and the 1.5-bit version at 11.5 GB. Neither has been run on a 16 GB or 24 GB Mac yet.
- Helpers work with Qwen4. They now run while Native MTP, MTP or N-gram + MTP is on, and on Qwen4 they keep a little thinking on so their tool calls are not refused. On a Qwen4 GGUF with Native MTP, 11 of 12 helper rounds made a correct tool call at about 88 tokens per second.
- K2 Horizon (0.9B, 3.7B and 7B, MLX or GGUF) has its own adapter: tools in its own format and three thinking efforts. Before, it often said it would act and never called a tool. In tests the 3.7B (MLX) and 7B (GGUF) made 13 or 14 correct calls in 14 tries.
- When macOS's Screenshot tool is left open over the screen, a computer-use click now says so and asks you to close it, instead of retrying.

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
- Qwen4 calls tools correctly with thinking on, which is the default. With thinking off its calls come out malformed and are refused. After a reply that was all thinking, tsudo now keeps Qwen4's thinking on with a short limit instead of turning it off; if that retry is all thinking too, the next round runs without thinking.
- Helpers run one at a time. On a GGUF model a helper takes the chat's place in the engine, so the chat's prompt may be read again after it; how long that takes has not been measured.
- Using Mac apps is experimental and needs macOS Accessibility and Screen Recording. If you keep your pointer when tsudo asks for it, clicks and scrolls go to the app in the background, and some apps ignore those. Protected screens such as login windows cannot be controlled.
- Replies can claim more than was checked. Read the approvals, diffs and the browser's own record of what happened, and test results yourself.
- Allowed domains and Offline limit tsudo's own network use. They are not a sandbox for your other apps. A program a chat starts in the background keeps running after the task ends (Stop during the task ends it), until you press Emergency Stop, switch to Allowed domains or Offline, quit tsudo or delete the chat. A program that detaches itself keeps running even then.
- The browser's logins are not protected by the Keychain. The browser cannot play protected video or audio.
- This is a beta: it can contain errors or lose data. Keep backups of work that matters.

The full list is in KNOWN_LIMITATIONS.md. Privacy and security details are in PRIVACY.md and SECURITY.md.

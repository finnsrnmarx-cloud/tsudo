# tsudo 0.5.0-beta.9

The public beta of tsudo, a free Mac app that runs a language model on your own Mac and lets it work with your files, a browser and Mac apps, asking you before risky steps. It needs a Mac with Apple silicon and macOS 26 or newer. No model is included: the app suggests one for your Mac's memory and downloads it only when you click Download.

## New in beta 9

Tasks that keep going
- A task has no limit on steps or tool calls, in any mode. tsudo stops one only when it gets nowhere: the same step with the same result five times, looking or waiting on and on with nothing new, or five unusable replies in a row. It says why, and offers Continue.
- When a model says what it will do next and sends no tool call, tsudo asks it for the call.
- A message you send during a task reaches the model at its next step. Return never stops a reply.
- A long chat is shortened without starting over: the model keeps its last rounds and a list of its last steps.
- Refused tool calls tell the model what was wrong. A malformed call is never mended and never run.
- Flash-Next now calls tools in its own format. tsudo had taught it a general one, in which about 1 call in 10 came out malformed at the hardest moment tested, and none in its own.

Access
- Full Access is now called Reduced requests. It works as before.
- New: Bypass permissions, for one chat at a time. tsudo asks nothing in that chat, not even before paying, deleting or using your pointer. Only you can switch it on.
- In the modes that ask, tsudo asks every time before it writes files that run later: shell startup files, launch agents, git settings and hooks.
- A question names the chat that asks. Return, pressed for a message you are typing, no longer answers a question that has just appeared.

Helpers
- Ask for them in your own words, such as "use two helpers to compare the parsers", or choose Chat › Start Helpers (Shift-Command-H) to give each helper its task, its model and what it waits for.
- One request can hold several tasks. They run at once where memory allows, and one can start with the reports of others. Each has a card with its progress and a Stop button.
- A helper or background worker that repeats itself is told, and then stopped, like the chat itself. What it found so far still reaches the chat.
- Every task you set in Start Helpers runs, on the model you picked for it, also when the chat's model asks for only some of them.
- Helpers started together each get only their own task. One that says it cannot read files without having tried is asked once to use its tools.
- A small model can do the helpers' work beside the chat's model: name it in your message or pick it in Start Helpers. tsudo recommends models by your Mac's memory, and the chat can now run on any engine, Splash included.

Mac apps and games
- In a game, tsudo can follow, fight, walk and turn by itself while the model thinks, and hold several keys at once. For your own worlds, or where automation is allowed. Touch the mouse or keyboard to take over.
- Waiting can end as soon as something changes, comes to rest, or a word appears.
- Escape twice stops a chat that is using an app, also between its steps.
- Background workers can see the app they work in.
- Pictures of the whole screen leave out apps with a password field.

Models
- tsudo picks the engine, and the model panel says which one runs and, when it is not Splash, why. Settings that engine ignores are hidden.
- Splash now runs every family it was made for, as a GGUF or an MLX folder: Qwen3.8 27B, Qwen3.6 35B-A3B, Qwen3.5 122B-A10B and Inkling 2 Mini join Qwen4, Flash-Next, Flint and Ternary Bonsai. The new ones have not been measured in tsudo yet.
- An engine that answers late once, on a busy Mac, no longer loses its loaded model.
- The context slider ends where your Mac can really go. Apply reloads the model only when a setting needs it.
- With Qwen3.5 and Qwen3.8 on MLX, a new picture is read on top of the chat, as with Qwen4.
- The download window offers a version only where an engine on your Mac can run it, sends nothing until you press a model, and lists downloads you stopped with Resume and Delete. Models in Hugging Face's cache can be used without copying.
- The optional tool check could never pass because of a fault in tsudo. Earlier 0 of 10 multi-step scores are not the model's.
- New: other programs on your Mac can use tsudo's model. Turn it on in Settings › Network › Other programs. It speaks OpenAI's chat completions and Anthropic's Messages, answers on this Mac only, and needs a key. It is off until you turn it on.
- A model you moved in Finder on the same disk is found again by itself.
- The image add-on that fits your model is used without pairing it first. None is remembered.

Chats and window
- Chats are named by your first message, and Rename… is in each chat's menu. A new chat goes to the top.
- What a reply had written stays in the chat when you stop it or quit, and the model can go on from there. After a crash the chat says why its last reply is missing.
- Going back to a workspace opens the chat you left open there.
- The View menu shows or hides the sidebar (Control-Command-S), Model Settings and the workbench.
- The ring by the message box shows what the chat uses, no longer the space kept for the reply.
- Settings and other sheets have a solid background, and the Tools, Memory, Workflows and Permissions pages say it in plain words.

Files, git and connectors
- Looking at a git repository no longer runs any program that repository names.
- Commands that time out keep their output. Revert works outside the workspace.
- A connector's pictures and other files are fetched only from the service's own sites and sites you allow.
- Each chat has its own browser tabs. A browser step returns the page's text, which often saves a separate read.

Your data
- If saved chats are damaged, tsudo says so at launch and offers the newest good copy.
- Emergency Stop and Quit no longer hang on something that does not answer.
- Unload Model, or new settings that need a reload, work in the middle of a reply. Before, the reply was stopped and the model stayed loaded.
- A number far too large in a tool call, a connector's result or a model file no longer ends tsudo.
- The list of parts (SBOM) now names Splash and everything inside it.

## What it does

- Chats with GGUF and MLX models on your Mac, through llama.cpp, MLX or Splash. Qwen3.5, Qwen3.8 and Qwen4 are the models tested with tools. Other models can try tools too; a malformed tool call is refused and the model is asked to retry, never run or repaired.
- Runs Qwen4-35B-A3B on a 48 GB Mac: its 11.5 GB of n-gram tables are read from the model files instead of memory.
- Downloads models from Hugging Face with a list of every file, Select All, visible progress, and pause and resume. A downloaded model can be deleted.
- Works in a folder you choose, or, without one, in Local Chat's own folder inside tsudo's data, which all such chats share: reads and edits files, runs commands, shows each change, and asks first according to the chat's Access setting.
- Lets one message run for as many rounds and tool calls as it needs. tsudo ends a task only when it gets nowhere, and says why.
- Opens your own pages and the websites you allow in a built-in browser. It asks before it presses a control labelled like paying, such as pay, buy, checkout or place order, in every Access mode except Bypass permissions. It goes by the label, so a control that pays under another name is not caught.
- With your permission, sees and uses the Mac apps you allow. Controls that macOS lets tsudo press directly, scrolling a listed element, and typing work in the background. Other clicks and scrolls are sent to the app in the background too, and a small arrow in the chat's colour shows where. Games, drags and apps that ignore such clicks use your own pointer and come to the front, after asking once per app in each task. Settings › General › Fast computer use turns this off. This is experimental.
- Runs skills you write and start with /name, and uses online connectors such as Higgsfield, asking before each call, except calls to tools the service labels read-only once you choose to trust those labels; those follow the chat's Access. It can hand read-only investigations to helpers, several at once.
- Reuses the unchanged start of a prompt between rounds, so later rounds start faster. On MLX, the N-gram cache can be turned on for Qwen4, and for Qwen3.5 and Qwen3.8 builds that load as text models: it speeds up replies that repeat earlier text, such as edits, and keeps the prompt reuse.
- MTP for Qwen4-35B-A3B on MLX uses the MTP layer in the model's own folder when it has one (Unsloth's upload does); otherwise Get MTP head (in the model's settings) downloads only Qwen4's 0.5 GB MTP layer from mlx-community at a pinned version and checks it. The model drafts several words with that layer and checks them all, thinking included, and prompt reuse stays on. N-gram + MTP, which also copies ahead where the reply repeats earlier text, is the starting mode and is still marked experimental.
- Exports redacted diagnostics for bug reports, and clears the browser's logins from Settings.
- Explains every setting with an (i) beside it. One switch in Settings › General hides them all for a cleaner window, and shows them again.

## Limits in this beta

- Bypass permissions asks nothing, not even before paying or deleting. Pages and files the model reads can steer it. Use it only for work you would let run unattended.
- Game control follows a patch of the picture and does not know what it is. It can lose its target or hit the wrong thing. Use it only in your own worlds or where automation is allowed.
- Game control is early. In one Minecraft test each with Qwen4 35B, on a 48 GB Mac, it gathered wood on Splash in about 8 minutes, was slower on llama.cpp, and got none on MLX in two tries. Fighting, and keeping its aim after looking fully up or down, have been tried only in a simulated game.
- Once beta 9 has opened your chats, beta 8 cannot. The copy from before is kept for 30 days (KNOWN_LIMITATIONS.md says how to go back).
- A game with other heavy apps open (for example Minecraft and Chrome beside a 24 GB model) can push a 48 GB Mac into swap.
- The 24 GB preset has not been run on a 24 GB Mac yet.
- Updates are manual. This version does not check for updates: download the next DMG from the Releases page, quit tsudo and replace the app. Your data stays.
- If you have an earlier test build called Local Agent, quit it and move it to the Trash after installing tsudo. tsudo keeps its chats, models, settings and Mac permissions. Connectors you signed in to there may ask you to sign in again.
- How fast a model runs depends on its size, your Mac's memory, the engine and the prompt. On an M5 Pro with 48 GB, Qwen4 writes new prose at about 115 tokens per second on Splash and 55 to 70 on its own engines. Speed-ups help most on code and rewrites.
- Contexts above 262,144 tokens were tried only with Qwen4, on Splash and on llama.cpp, on one 48 GB Mac.
- Splash has been run only on an M5 Pro with 48 GB, with Qwen4, Flash-Next, Flint and Ternary Bonsai. It cannot read Ternary Bonsai's MLX build (use its PQ2_0 GGUF), and models of other families, such as Mellum, maple and MiniCPM5, run on their own engines. Mellum and maple write many malformed tool calls, which are refused.
- Qwen4 calls tools correctly with thinking on, which is the default. With thinking off its calls come out malformed and are refused. After a reply that was all thinking, tsudo now keeps Qwen4's thinking on with a short limit instead of turning it off; if that retry is all thinking too, the next round runs without thinking.
- Several helpers at once and a helper model beside the chat were tried on one 48 GB Mac with short reading tasks. Small helper models sometimes report wrong things. Helpers on the chat's own model take turns, and on a GGUF model the chat's prompt may be read again after them.
- Using Mac apps is experimental and needs macOS Accessibility and Screen Recording. If you keep your pointer when tsudo asks for it, clicks and scrolls go to the app in the background, and some apps ignore those. Protected screens such as login windows cannot be controlled.
- Replies can claim more than was checked. Read the approvals, diffs and the browser's own record of what happened, and test results yourself.
- Allowed domains and Offline limit tsudo's own network use. They are not a sandbox for your other apps. A program a chat starts in the background keeps running after the task ends (Stop during the task ends it), until you press Emergency Stop, switch to Allowed domains or Offline, quit tsudo or delete the chat. A program that detaches itself keeps running even then.
- The browser's logins are not protected by the Keychain. The browser cannot play protected video or audio.
- Other programs using tsudo's model take turns: one request at a time, after your own chats. This is new. It was tried on one Mac, on Splash, llama.cpp and MLX.
- This is a beta: it can contain errors or lose data. Keep backups of work that matters.

The full list is in KNOWN_LIMITATIONS.md. Privacy and security details are in PRIVACY.md and SECURITY.md.

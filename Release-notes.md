# Release notes

Every release, newest first. This page updates itself when a release is published; downloads are on the [releases page](https://github.com/bornaradusin/wire-pod/releases).

## [wire-pod 1.2.7](https://github.com/bornaradusin/wire-pod/releases/tag/v1.2.7)

*2026-12-26*

wire-pod 1.2.7 goes with WallyOS 1.3.7.

##### Install

- **Update**: click **Update now** under **Updates & look**, run `./update-release.sh` in your wire-pod folder, or let the weekly timer do it.

##### New

- **WallyOS update** is one **Update** button under **Robot & network**: greyed out while he runs the newest WallyOS, and when a newer one is out, one click and he downloads and installs it, then restarts by himself. The button shows the progress (WallyOS 1.3.7).
- Lua scripts can ask about what the robot sees: `describeCamera("question")` takes one photo and returns the AI's answer, to speak, check or send on (from kercre123/wire-pod #570 by @gdhgdhgdh).
- The camera stream works in strict players such as ffmpeg, go2rtc and Home Assistant's camera (from kercre123/wire-pod #536 by @levoniust).
- Arch Linux: setup and update skip packages that are already installed (from kercre123/wire-pod #561 by @Labu1).

##### Fixed

- A voice request with an empty bit of audio could crash wire-pod (from kercre123/wire-pod #560 by @tnalbant).
- When speech-to-text failed or heard nothing during a question, the robot's request was left open (from kercre123/wire-pod #566 by @P1R4N351).
- Weather: a city with a space in its name, such as New York, or with "tomorrow" after it was sent to the weather service wrongly, and "tomorrow afternoon" gave today's weather (from kercre123/wire-pod #569 by @KuriGohan-Kamehameha).
- Timers with number words in other languages, such as "fünf Minuten", weren't understood (from kercre123/wire-pod #562 by @noNyve).
- A Lua script's behaviour control priority wasn't checked, and a call without a number asked for none (from kercre123/wire-pod #558 by @P1R4N351).

## [wire-pod 1.2.6](https://github.com/bornaradusin/wire-pod/releases/tag/v1.2.6)

*2026-12-26*

wire-pod 1.2.6 goes with WallyOS 1.3.7.

##### Install

- **Update**: click **Update now** under **Updates & look**, run `./update-release.sh` in your wire-pod folder, or let the weekly timer do it.

##### New

- **WallyOS update** under **Robot & network**: his WallyOS version and the newest release, with **Update now** when a newer one is out, its progress, and **Restart to finish** (WallyOS 1.3.7). **Check now** looks on GitHub again.
- **Scan lines** under **Screen & eyes**: off, faint, light or normal (WallyOS 1.3.7).
- **Face overlay** under **Screen & eyes**: a picture inside his eyes (pride flags, frog, rainbow, galaxy or your own 184 x 96 JPEG), with its opacity (WallyOS 1.3.7).
- Home Assistant: scan lines, face overlay and the update state in the settings, plus **Update now**, **Restart** and **Power off**.

##### Fixed

- Settings changed together (from Home Assistant, or custom back-light colours) were lost except the last one.

## [wire-pod 1.2.5](https://github.com/bornaradusin/wire-pod/releases/tag/v1.2.5)

*2026-12-26*

wire-pod 1.2.5 goes with WallyOS 1.3.6.

##### Install

- **Update**: click **Update now** under **Updates & look**, run `./update-release.sh` in your wire-pod folder, or let the weekly timer do it.

##### New

- **Bedtime and wake-up time** under **Sleep & behaviour** (WallyOS 1.3.6).
- **Restart** and **Power off** buttons under **Robot & network**, each asks first.
- **Test features** switch under **Robot & network**: shows a Test features tab with the Viccyware and WallyOS style switches (WallyOS 1.3.6). Vector's own animations and sounds are always on.
- Style switches, bedtime and the Test features switch in the Home Assistant settings.
- Robot page tabs in a clearer order: **Sound & voice** includes listening, **Sleep & behaviour** has bedtime and habitat mode, time zone comes first in **Time & region**.

##### Fixed

- A robot's long feature list was dropped, so new WallyOS options didn't show.

## [wire-pod 1.2.4](https://github.com/bornaradusin/wire-pod/releases/tag/v1.2.4)

*2026-12-26*

wire-pod 1.2.4 goes with WallyOS 1.3.5.

##### Install

- **Update**: click **Update now** under **Updates & look**, run `./update-release.sh` in your wire-pod folder, or let the weekly timer do it.

##### Fixed

- **Hey Wally button**: the button on the robot page always makes him listen, also when his back button is set to Home Assistant, mute or time and weather.

## [wire-pod 1.2.3](https://github.com/bornaradusin/wire-pod/releases/tag/v1.2.3)

*2026-12-26*

wire-pod 1.2.3 goes with WallyOS 1.3.5.

##### Install

- **Update**: click **Update now** under **Updates & look**, run `./update-release.sh` in your wire-pod folder, or let the weekly timer do it.

##### Improved

- **Home Assistant**: robots on WallyOS 1.3.5 send their state when it changes, instead of wire-pod keeping a status stream open to them all the time. The robot uses less CPU, awake and asleep. Home Assistant shows the same entities and values. Older robots work as before.

## [wire-pod 1.2.2](https://github.com/bornaradusin/wire-pod/releases/tag/v1.2.2)

*2026-12-25*

wire-pod 1.2.2 goes with WallyOS 1.3.5.

##### Install

- **Update**: click **Update now** under **Updates & look**, run `./update-release.sh` in your wire-pod folder, or let the weekly timer do it.

##### New

- **More voice commands for WallyOS 1.3.5**: "how does the wild west sound", "how does formula one sound" and "how bad are you".

## [wire-pod 1.2.1](https://github.com/bornaradusin/wire-pod/releases/tag/v1.2.1)

*2026-12-25*

wire-pod 1.2.1 goes with WallyOS 1.3.5.

##### Install

- **Update**: click **Update now** under **Updates & look**, run `./update-release.sh` in your wire-pod folder, or let the weekly timer do it.

##### New

- **Voice commands for WallyOS 1.3.5**: hide and seek, cheer for me, it's my birthday, freeze, give me a kiss, fire truck, be a dog, be a cat, do an animal, let's work out and are you hungry.
- **Quick answers without the wake word**: "bless you" right after he sneezes, and "boo!" while he has hiccups.
- **Habitat mode switch** on the robot page for WallyOS robots: he treats white lines as the edge.
- Messages and announcements from Home Assistant are said right away, at any hour.

##### Fixed

- A phrase with "and" in it, like "hide and seek", is no longer split into two requests.

## [wire-pod 1.2.0](https://github.com/bornaradusin/wire-pod/releases/tag/v1.2.0)

*2026-12-23*

wire-pod 1.2.0 goes with WallyOS 1.3.4 and the WallyOS integration for Home Assistant.

##### Install

- **Update**: click **Update now** under **Updates & look**, run `./update-release.sh` in your wire-pod folder, or let the weekly timer do it.

##### New

- **Home Assistant support**: messages, announcements, battery and sensors for each robot, through the [WallyOS integration](https://github.com/bornaradusin/wire-pod-homeassistant).
- **Home Assistant page**: make an access key, with an option to lock the whole page behind it.
- wire-pod is found automatically on the network.
- **Button & lights tab**: choose what a single press on the back does, and pick back-light packs from other Vector projects.
- **Custom back lights**: a colour and a pattern for each state.
- The robot page shows each robot's software version and its battery, CPU and head temperatures.
- **Set up a new robot over Bluetooth** from wire-pod's own page.
- More natural yes and no answers in every language, such as "yeah", "nope" and "no thank you".
- When the robot asks a question, an answer that matches nothing no longer goes to the AI.

##### Removed

- Alexa leftovers: the back-button Alexa option, the Alexa settings and endpoints, and the Alexa sign-in voice commands.

## [wire-pod 1.1.2](https://github.com/bornaradusin/wire-pod/releases/tag/v1.1.2)

*2026-12-23*

wire-pod 1.1.2 goes with WallyOS 1.3.3.

##### Install

- **Update**: click **Update now** (under **Updates & look**; on 1.1.1 it is on the Version page), run `./update-release.sh` in your wire-pod folder, or let the weekly timer do it.

##### New

- **New web interface**: a page per robot with tabs, one-tap buttons for every setting, and a layout that works on phones.
- **Robot settings show what is saved on the robot.** Needs WallyOS 1.3.3.
- **Eye colour** presets and red, green and blue sliders.
- **Drive & camera** tab: take control, drive, head, lift, mirror mode, say text and play a sound.
- **Take a photo** from the robot page.
- **Robot logs**: the last 7 days are kept and shown on the Log page. Needs WallyOS 1.3.3.

## [wire-pod 1.1.1](https://github.com/bornaradusin/wire-pod/releases/tag/v1.1.1)

*2026-12-22*

wire-pod 1.1.1 goes with WallyOS 1.3.2.

##### Install

- **Update**: click **Update now** on the Version page, run `./update-release.sh` in your wire-pod folder, or let the weekly timer do it.

##### New

- **"Come to my hand"**, **"power off"** and **"restart"** voice commands. Need WallyOS 1.3.2.
- **WallyOS extras** on the robot page: longest question (3–15 s), end-of-question pause (0.2–1.5 s), speech glow, a second network name and the remote log. Need WallyOS 1.3.2.
- **Set up WallyOS unlocks locked robots** with the community Unlock-Prod update from websetup.skittle.dev (by Froggitti and kercre123), with a backup copy if their server is down.
- **WallyOS setup page** for machines without Bluetooth: https://bornaradusin.github.io/WallyOS/setup/
- **Update now** button on the Version page.
- **Release notes on the wiki**, updated with every release.
- **"What am I holding?"** turns the robot to you before the photo. Needs WallyOS 1.3.2.

##### Fixed

- The robot IP address, PIN and Wi-Fi password boxes in Set up WallyOS didn't take typing.

## [wire-pod 1.1.0](https://github.com/bornaradusin/wire-pod/releases/tag/v1.1.0)

*2026-12-22*

wire-pod 1.1.0 adds spoken reminders, an eye size setting and voice commands for new WallyOS 1.3.1 features.

##### Install

- **Update**: run `./update-release.sh` in your wire-pod folder, or let the weekly timer do it.

##### New

- **Spoken reminders**: "remind me to take the washing out in 20 minutes", "remind me at 5 pm to call home", "tomorrow at 9", "half past six" and more. When it is time the robot gets your attention and says the reminder, by name if it recognises you, and repeats it once a minute later if nobody was around. "What are my reminders?" lists them and "cancel my reminders" clears them. Reminders survive a wire-pod restart.
- **Eye size** on the Screen page: Small, Medium, Normal or Large. Needs WallyOS 1.3.1 or later.
- **"Initiate self-destruct"** and **"play with the laser"** voice commands. Need WallyOS 1.3.1 or later.

##### Improved

- **Screen & eyes** page: eye colour now sits on the same page as brightness and eye size.
- With WallyOS 1.3.1, reminders also show a ringing bell on the robot's screen.

##### Fixed

- Animations chosen by the AI during a conversation no longer move the robot's wheels.

## [wire-pod 1.0.9](https://github.com/bornaradusin/wire-pod/releases/tag/v1.0.9)

*2026-12-22*

wire-pod 1.0.9 understands more ways of asking for the robot's built-in commands.

##### Install

- **Update**: run `./update-release.sh` in your wire-pod folder, or let the weekly timer do it.

##### Improved

- **72 more phrases** for existing commands, for example "go on an adventure", "bust a move", "party time", "take a selfie", "say cheese", "do a barrel roll", "rise and shine", "sweet dreams", "go to bed", "turn it up", "how much time is left", "where is my cube", "deal me in" and "surprise me".
- **Short words count only on their own**: "spin", "wheelie", "reverse", "hush", "cancel", "quit" and "thank you" trigger a command only when that is the whole request, so longer questions still go to the AI.
- **Punctuation is ignored** when matching, so "spin." or "come here!" match exactly.

## [wire-pod 1.0.8](https://github.com/bornaradusin/wire-pod/releases/tag/v1.0.8)

*2026-12-22*

wire-pod 1.0.8 makes the AI more aware and lets it act, and adds a screen brightness setting for WallyOS robots.

##### Install

- **Update**: run `./update-release.sh` in your wire-pod folder, or let the weekly timer do it.

##### New

- **Screen page** in the robot settings: screen brightness Auto, Low, Medium or High. Auto dims the screen when the room is dark. Needs WallyOS 1.3.0 or later.
- **The AI knows the moment**: the time and day, the battery level, whether the robot is on its charger, and who it is talking to when it recognises a face.
- **The AI can act**: when you ask, it can dance, explore, come to you, go to the charger, fist bump, high five, roll a die, flip a coin, play rock paper scissors, sing or play keepaway, once it has finished talking. Some actions need WallyOS 1.3.0 or later.
- **More expressions**: the AI can use the WallyOS animations (shy, proud, grumpy, hopeful, startled, tada, yawn and more).

##### Improved

- **Faster replies**: the robot starts talking as soon as the answer is ready.
- **Combined questions**: a request like "what time is it and how are you" goes to the AI as a whole instead of matching only one part.
- **"Come over here"** now works as the come-here command.
- **Photo countdown** is shorter.
- **AI settings**: the configured temperature and top-p are now used.

##### Fixed

- The AI's play-sound action no longer collides with another command.

## [wire-pod 1.0.7](https://github.com/bornaradusin/wire-pod/releases/tag/v1.0.7)

*2026-12-21*

wire-pod 1.0.7 adds a switch for **smoother animations (60 fps)** on WallyOS robots.

##### Install

- **Update**: run `./update-release.sh` in your wire-pod folder, or let the weekly timer do it.

##### New

- **Animations page** in the robot settings: turn smoother animations (60 fps) on or off. It is off by default; it uses more power and makes the robot warmer. The robot applies it after it restarts. Needs WallyOS 1.2.0 or later.

## [wire-pod 1.0.6](https://github.com/bornaradusin/wire-pod/releases/tag/v1.0.6)

*2026-12-21*

wire-pod 1.0.6 gives the **Speaking** volume the same choices as the robot's main volume.

##### Install

- **Update**: run `./update-release.sh` in your wire-pod folder, or let the weekly timer do it.

##### Changed

- **Volume page**: Sounds and Speaking both have Mute, Low, Medium Low, Medium, Medium High and High. Speaking needs WallyOS 1.1.0 or later; its Mute needs WallyOS 1.1.1.

## [wire-pod 1.0.5](https://github.com/bornaradusin/wire-pod/releases/tag/v1.0.5)

*2026-12-21*

wire-pod 1.0.5 tidies the **Volume** settings.

##### Install

- **Update**: run `./update-release.sh` in your wire-pod folder, or let the weekly timer do it.

##### Changed

- **Volume page**: two matching lists side by side, **Sounds** (the robot's main volume) and **Speaking** (his voice, 1 to 10, WallyOS 1.1.0 or later), instead of a slider.

## [wire-pod 1.0.4](https://github.com/bornaradusin/wire-pod/releases/tag/v1.0.4)

*2026-12-21*

wire-pod 1.0.4 adds a **guided WallyOS setup**, a **speaking volume slider** and the **knowledge face** on every question.

##### Install

- **Update**: run `./update-release.sh` in your wire-pod folder, or let the weekly timer do it.

##### New

- **Set up WallyOS**: the Bot Setup page now walks through connecting a robot (Bluetooth or its IP address), Wi-Fi, checking its software, installing the latest WallyOS release from GitHub, activation, and applying wire-pod's settings. Robots on the original software are detected, with an explanation that they must be unlocked first. The previous setup is still under Advanced.
- **Speaking volume**: a 1 to 10 slider on the robot's Volume settings sets how loud his voice is, separately from his other sounds (WallyOS 1.1.0 or later).

##### Changed

- **Knowledge face while thinking**: every question answered by the AI shows the knowledge searching animation while the answer is on its way, not only questions that start with "I have a question". His normal face and expressions come back when he speaks.
- **Setup over SSH** only connects to robots on the local network.

## [wire-pod 1.0.3](https://github.com/bornaradusin/wire-pod/releases/tag/v1.0.3)

*2026-12-21*

wire-pod 1.0.3 shows the **battery as it is right now**: every reading, as soon as it comes in.

##### Install

- **Update**: run `./update-release.sh` in your wire-pod folder, or let the weekly timer do it.

##### Changed

- **Live battery**: the robot card shows the battery level and voltage from each reading, every 10 seconds, on and off the charger ("battery 72% (3.89 V)", "charging, 96% (4.07 V)"). Vector only reports its voltage, so the level dips while its motors run and rises on the charger, exactly as the battery does.

## [wire-pod 1.0.2](https://github.com/bornaradusin/wire-pod/releases/tag/v1.0.2)

*2026-12-21*

wire-pod 1.0.2 brings back the **battery level** on the robot cards of the settings page, worked out more carefully than before.

##### Install

- **Update**: run `./update-release.sh` in your wire-pod folder, or let the weekly timer do it.

##### New

- **Battery on the robot card**: an active robot shows "charging" or "charged" on its charger, and "battery about 70%" off it. Hover over the card for the exact voltage.
- **A steadier reading**: Vector only reports its battery voltage, which drops while its motors run and rises on the charger. The level is worked out only off the charger, from the middle of the last five readings taken a minute apart, so it doesn't jump around while the robot moves.

## [wire-pod 1.0.1](https://github.com/bornaradusin/wire-pod/releases/tag/v1.0.1)

*2026-12-21*

wire-pod 1.0.1 fixes the **version check** on the settings page, which always said an update was available.

##### Install

- **Update**: run `./update-release.sh` in your wire-pod folder, or let the weekly timer do it.

##### Fixed

- **Version info**: the settings page now compares your wire-pod with this build's newest release and shows its version number, instead of the original wire-pod's newest change, which a separate build never matches. **Update Guide** now opens this build's newest release.

## [wire-pod 1.0.0](https://github.com/bornaradusin/wire-pod/releases/tag/v1.0.0)

*2026-12-21*

wire-pod 1.0.0 is the first versioned release of this wire-pod build. It brings **your own Whisper server** for speech-to-text, **listening until you've finished talking**, **ready-made downloads with a self-updater that rolls back**, a **weekly sync with the official wire-pod**, a camera that **takes a new photo every time and answers what it really sees**, **shorter AI instructions**, **no more spoken command leftovers**, an eye colour command that **only listens to eye phrases**, and **new voice commands for robots running WallyOS**.

##### Install

- **New install**: set up wire-pod with the official [installation guide](https://github.com/kercre123/wire-pod/wiki/Installation), choosing Whisper as the speech-to-text service, then switch it to this build as the [guide](https://github.com/bornaradusin/wire-pod/wiki#install) shows and run `./update-release.sh`.
- **Update**: run `./update-release.sh` in your wire-pod folder, or let a weekly timer run it. It downloads the newest release for your machine (x86-64 or 64-bit ARM), checks its checksum, restarts wire-pod, and goes back to the version before by itself if wire-pod doesn't start.

##### New

- **Your own Whisper server**: set `WHISPER_URL` in `chipper/source.sh` to any OpenAI-compatible transcription endpoint, for example a local faster-whisper on your own machine. Without it, OpenAI's is used as before.
- **Ready-made downloads**: each version is built for x86-64 and 64-bit ARM (a Raspberry Pi 4 or 5 with a 64-bit OS, for example) and published under Releases with SHA-256 checksums. `start.sh` runs the downloaded `chipper-whisper` when `STT_SERVICE=whisper`, so nothing has to be compiled.
- **update-release.sh**: installs the newest release, source and program together, checks the download's checksum, and rolls back the source and the program if wire-pod doesn't come back up. `--force` reinstalls the newest release.
- **Weekly sync with the official wire-pod**: every Monday the latest official wire-pod is merged in and released as a new version, with its changes listed in the notes. If a merge needs a hand, an issue is opened instead and nothing changes.
- **Voice commands for robots running WallyOS**: sing a song, roll a dice, flip a coin, rock paper scissors, high five, count to ten, magic 8-ball, staring contest, play dead, beatbox, goodnight everyone, and talk louder or quieter. These are matched before the other commands so their phrases always win. Robots on other firmware aren't affected.
- **Own README, guide and banner**: a short README, the full guide in the [wiki](https://github.com/bornaradusin/wire-pod/wiki), and wire-pod branding.

##### Changed

- **Listens until you've finished talking**: it needs 0.3 s of speech before it can stop and stops after 0.6 s of silence (was 0.18 s and 0.23 s), so the robot's own motor and animation noise no longer cuts a command short.
- **Shorter AI instructions**: the instructions sent to the AI with every question are half the size, with the same rules.
- **Photo answers are plain and factual**: when the robot looks at something, the AI gets the photo in high detail and is told it is the photo it just took, and answers in one or two plain sentences from what is really in it, without jokes, invented details or guesses (lower temperature). It says when something is unclear.

##### Fixed

- **"What do you see" always takes a new photo**: questions about what the robot sees, what you're holding or what is in front of it always take a new photo, and are asked without the chat history, so the robot never answers from an earlier photo. It no longer guesses before the photo is taken.
- **Photo questions with a local AI server**: the photo request no longer sends an empty message, which servers such as llama.cpp rejected, so the robot answers instead of going quiet.
- **No spoken command leftovers**: a cut-off or malformed `{{command||parameter}}`, stray braces and pipes are no longer read out loud.
- **Eye colour only on eye phrases**: the eye colour command now needs words like "eye colour" or "your eyes", so questions like "what colour is this" or anything with "change" in it no longer switch the robot's eye colour.

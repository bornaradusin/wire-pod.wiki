# wire-pod guide

[Repository](https://github.com/bornaradusin/wire-pod) · [Downloads](https://github.com/bornaradusin/wire-pod/releases)

**On this page:** [Features](#whats-different-from-the-official-wire-pod) · [Installation](#install) · [Updates](#update) · [Upstream sync](#staying-current) · [Credits](#credits)

My build of [wire-pod](https://github.com/kercre123/wire-pod), the free server that makes voice commands work on Anki / Digital Dream Labs [Vector](https://web.archive.org/web/20190417120536if_/https://www.anki.com/en-us/vector) robots (1.0 and 2.0). It stays up to date with the official wire-pod every week and comes as ready-made downloads.

## What's different from the official wire-pod

- **Use your own Whisper server.** Set `WHISPER_URL` in `chipper/source.sh` to any OpenAI-compatible transcription
  endpoint, for example a local faster-whisper on your own machine. Without it, OpenAI's is used as before.
- **Listens until you've finished talking.** It needs 0.3 s of speech before it can stop, and stops after 0.6 s of
  silence (was 0.18 s and 0.23 s), so the robot's own motor and animation noise doesn't cut a command short.
- **Ready-made downloads.** Each version (v1.0.0, v1.0.1, ...) is built for x86-64 and 64-bit ARM (e.g. Raspberry Pi 4/5
  with a 64-bit OS) and published under [Releases](https://github.com/bornaradusin/wire-pod/releases) with notes on what changed. `start.sh` runs it when `STT_SERVICE=whisper`.
- **Set up WallyOS.** The Bot Setup page walks through connecting a robot, Wi-Fi, installing the newest
  [WallyOS](https://github.com/bornaradusin/WallyOS) and activating it. The standard setup is still under Advanced.
- **Two volumes.** The robot page's **Sound & voice** tab has **Sounds volume** and **Speaking volume** (his voice only, WallyOS 1.1.0 or later),
  each from Mute to High.
- **Smoother animations switch.** The robot page's **Screen & eyes** tab turns WallyOS's 60 fps mode on or off
  (WallyOS 1.2.0 or later). Off by default: it uses a little more power and runs warmer.
- **Screen brightness.** The robot page's **Screen & eyes** tab sets his screen to Auto, Low, Medium or High (WallyOS 1.3.0 or
  later). Auto dims it when the room is dark.
- **Eye size.** The same **Screen & eyes** tab sets his eye size to Small, Medium, Normal or Large in every animation
  (WallyOS 1.3.1 or later).
- **Live battery.** The robot card shows the battery level and voltage, updated every 10 seconds.
- **Knowledge face while thinking.** Every question the AI answers shows the knowledge animation while the answer is
  on its way, not only after "I have a question".
- **Camera questions.** "What do you see?" and "What am I holding?" take a new photo every time and answer plainly
  (needs an AI model that understands images).
- **The AI knows the moment.** It knows the time and day, the battery level, whether the robot is on its charger, and
  who it is talking to when it recognises a face.
- **The AI can act.** When you ask, it can dance, explore, come to you, go to the charger, fist bump, high five, roll a
  die, flip a coin, play rock paper scissors, sing or play keepaway, once it has finished talking (some need WallyOS
  1.3.0 or later). It can also use the WallyOS animations to show how it feels.
- **Faster replies.** The robot starts talking as soon as the answer is ready.
- **Combined questions.** "What time is it and how are you?" goes to the AI as a whole instead of matching only one part.
- **Spoken reminders.** "Remind me to take the washing out in 20 minutes" (or "at 5 pm", "tomorrow at 9", "in half an
  hour") and at that time the robot wakes up, says hello and tells you, by name if he has just seen you. "What are my
  reminders?" and "cancel my reminders" work too. They are kept in `chipper/jdocs/reminders.json`, so a restart
  doesn't lose them (English only).
- **WallyOS voice commands.** It knows the phrases for WallyOS's games and tricks (sing, dice, coin, rock paper
  scissors, high five and more), and "come over here" works as the come-here command.
- **WallyOS 1.3.1 commands.** "Initiate self-destruct" and "play with the laser". With 1.3.1 reminders also show a ringing
  bell on his screen.
- **A page per robot.** Tabs, one-tap buttons for every setting and a layout that works on phones. The settings show
  what is saved on the robot (WallyOS 1.3.3 or later).
- **Eye colour.** Presets, or red, green and blue sliders.
- **Drive & camera.** Take control, drive, move his head and lift, say text, play a sound and take a photo.
- **Robot logs.** The last 7 days are kept and shown on the Log page (WallyOS 1.3.3 or later).
- **Button & lights.** Choose what a single press on his back does, pick back-light packs from other Vector projects,
  or set your own colour and pattern for each state.
- **Set up a new robot over Bluetooth** from wire-pod's own page.
- **Home Assistant.** Messages, announcements, battery and sensors for each robot through the
  [WallyOS integration](https://github.com/bornaradusin/wire-pod-homeassistant). With WallyOS 1.3.5 the robot sends
  its state only when it changes, so it uses less CPU. Integration 1.2.0 with wire-pod 1.2.6 adds the robot's
  settings, Restart and Power off buttons and the WallyOS update.
- **WallyOS 1.3.5 commands.** Hide and seek, cheer for me, it's my birthday, freeze, give me a kiss, fire truck, be a
  dog, be a cat, do an animal, let's work out, are you hungry, how does the wild west sound, how does formula one
  sound and how bad are you. "Bless you" after he sneezes and "boo!" while he has hiccups work without the wake word.
- **Habitat mode switch.** On the robot page's **Sleep & behaviour** tab: he stays playful and treats white lines as the edge.
- **Bedtime and wake-up time.** On the robot page's **Sleep & behaviour** tab (WallyOS 1.3.6 or later): at bedtime he goes
  to his charger and sleeps, and noises, pokes or the lights don't wake him before the wake-up time. "Hey Wally" and
  touching him still do.
- **Restart and Power off.** Buttons on the robot page's **Robot & network** tab, each asks first (WallyOS 1.3.6 or later).
- **Test features.** A switch on the **Robot & network** tab shows a **Test features** tab with the style switches
  (WallyOS 1.3.6 or later): turn the Viccyware or WallyOS animations and sounds on or off. Vector's own are always on.
- **Scan lines.** On the robot page's **Screen & eyes** tab: off, faint, light or normal (WallyOS 1.3.7 or later).
- **Face overlay.** On the same tab: a picture inside his eyes (pride flags, frog, rainbow, galaxy, or your own 184 x 96
  JPEG uploaded there), with an opacity slider (WallyOS 1.3.7 or later). No restart needed.
- **WallyOS update.** On the **Robot & network** tab: his WallyOS version and the newest release, and one **Update**
  button. It's greyed out while he runs the newest; when a newer one is out, one click and he downloads and installs it,
  then restarts by himself, with the progress on the button. **Check now** looks on GitHub again (WallyOS 1.3.7 or later,
  wire-pod 1.2.7 or later).
- **Ask about what he sees from Lua.** `describeCamera("question")` takes one photo (no movement) and returns the AI's
  answer and an error message, using the same AI and model as "what do you see?" (the model must accept images). Use
  the answer however you like:

  ```lua
  assumeBehaviorControl(20)
  local answer, err = describeCamera("What colour is the thing in front of you?")
  if answer ~= "" then
    sayText(answer)
    if string.find(string.lower(answer), "red") then playAnimation("anim_pounce_success_01") end
  else
    sayText("Sorry, I couldn't make that out.")
  end
  releaseBehaviorControl()
  ```
- **Settings sent together arrive.** Several settings changed at once (from Home Assistant, or custom back-light colours)
  are sent to the robot one after another, so none is lost.
- **The AI never drives him.** Animations the AI picks during a conversation leave his wheels alone, so he stays on his
  charger.

## Install

Set up wire-pod first with the official [installation guide](https://github.com/kercre123/wire-pod/wiki/Installation),
choosing Whisper as the speech-to-text service. Then switch it to this version:

```sh
cd /root/wire-pod
git remote set-url origin https://github.com/bornaradusin/wire-pod
git fetch origin && git checkout main && git reset --hard origin/main
./update-release.sh
```

This replaces local edits to wire-pod's own files. Your settings, certificates and custom intents are kept.

## Update

Run `./update-release.sh` again, or put it on a weekly timer. It downloads the newest release, checks its checksum,
restarts wire-pod, and rolls back by itself if wire-pod doesn't start.

## Staying current

Every Monday GitHub merges the latest official wire-pod and releases it as a new patch version (1.0.0 to 1.0.1), its
notes listing what changed in wire-pod. If a merge needs a hand, it opens
an issue instead of changing anything.

## Community

Join the [Discussions](https://github.com/bornaradusin/wire-pod/discussions):
- **[Ideas](https://github.com/bornaradusin/wire-pod/discussions/categories/ideas):** suggest something new for wire-pod, and give a thumbs up to the
  ideas you'd like most.
- **[Q&A](https://github.com/bornaradusin/wire-pod/discussions/categories/q-a):** help with installing wire-pod, connecting a robot, or anything that
  isn't a bug.
- **[Show and tell](https://github.com/bornaradusin/wire-pod/discussions/categories/show-and-tell):** Lua scripts, Home Assistant automations, photos and
  videos.
- **[Announcements](https://github.com/bornaradusin/wire-pod/discussions/categories/announcements):** every new release.

Something broken? [Report a bug](https://github.com/bornaradusin/wire-pod/issues/new/choose).

## Credits

This build (local Whisper, the self-updater, the camera fixes and the WallyOS voice commands) is made by [bornaradusin](https://github.com/bornaradusin).

All the real work is [kercre123](https://github.com/kercre123)'s wire-pod and everyone credited there:
[Digital Dream Labs](https://github.com/digital-dream-labs) for open-sourcing chipper and escape pod,
[bliteknight](https://github.com/bliteknight), [dietb](https://github.com/dietb), [fforchino](https://github.com/fforchino),
[xanathon](https://github.com/xanathon), and everyone who opened an issue or pull request. For help with wire-pod
itself, see its [wiki](https://github.com/kercre123/wire-pod/wiki).
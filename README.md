# Hypnos

**A voice assistant that lives on your laptop.** Say *"Hey Hypno"*: it wakes up, listens, does
what you asked on your computer, and answers out loud.

**Website: [hypnos.kaushalloya.in](https://hypnos.kaushalloya.in) · Documentation: [hypnos.kaushalloya.in/docs](https://hypnos.kaushalloya.in/docs/)**

- **Private by default.** Hearing you, understanding you and acting all happen on your own
  computer. It works fully offline, with no account and no tracking.
- **Understands you in your own words**, in English, Hindi and Hinglish. Hypnos's own command
  model handles everyday requests in a split second; a local AI "Brain" handles the rest.
- **Safe.** It can only use its own list of actions. Anything risky (sending a message, deleting,
  shutting down) is read back and needs your yes, and most things can be undone.
- **Smarter if you want.** Optionally connect an online brain or voice from a provider you pick
  (several have free tiers). It only understands and talks: it never gets control of your
  computer, and quick commands never go online.

> Hypnos is in active development. Windows 10/11 is the main platform today; Mac and Linux builds
> are made with every release but haven't been tested yet.

## Download

Get the newest version from **[Releases](https://github.com/Kaushal-Loya/Hypnos/releases/latest)**:

| File | For |
|---|---|
| `HypnosSetup-<version>.exe` | **Windows 10/11, recommended.** The installer |
| `Hypnos-<version>-windows-portable.zip` | Windows without installing: unzip anywhere, run `Hypnos\Hypnos.exe` |
| `Hypnos-<version>-macos-arm64.zip` | Macs with Apple M-series chips (not tested yet) |
| `Hypnos-<version>-linux-x86_64.tar.gz` | Linux (not tested yet) |

Once installed, **Hypnos updates itself**: it checks for new versions and offers them in the app.

## Install on Windows

Nothing else is needed: no Python, Go or Node.js, and no administrator password.

1. Run `HypnosSetup-<version>.exe`. Windows may show *"Windows protected your PC"* because the
   installer isn't signed yet: click **More info → Run anyway**. It installs only for you.
2. On the last page, leave **Start Hypnos and set it up** ticked and press **Finish**.
3. A one-minute setup opens:
   - your name;
   - the **brain size**, Standard or Pro. It recommends one for your computer and downloads the
     voice and AI models once: a few hundred MB for voice, plus 1 to 5 GB for the Brain;
   - your WhatsApp contacts, if you like (imported from your phone's contacts file).
4. Say **"Hey Hypno"**. Hypnos lives in the tray by the clock: right-click it for **Open Hub…**,
   **Start with Windows** and **Quit Hypnos**. **Ctrl+Alt+Space** opens a box to type a request.

**Uninstall:** Settings → Apps → Hypnos → Uninstall. Your settings, contacts and models stay in
`%LOCALAPPDATA%\Hypnos`; delete that folder to remove them too.

## Install on Mac (testing)

The Mac app isn't signed by Apple yet, so macOS blocks it the first time:

1. Unzip it and drag **Hypnos.app** into **Applications**, then open it.
2. When macOS blocks it, open **System Settings → Privacy & Security**, find *"Hypnos" was
   blocked…* and press **Open Anyway**.
3. If macOS says the app *"is damaged"*, run this once in Terminal and open it again:

   ```bash
   xattr -dr com.apple.quarantine /Applications/Hypnos.app
   ```

4. Allow **Microphone**, and turn Hypnos on under **Accessibility** and **Automation** in
   Privacy & Security (needed to control apps).

## Install on Linux (testing)

Unpack the `.tar.gz` and run `./Hypnos` inside the `Hypnos` folder. Reading selected text needs
`xclip` (X11) or `wl-clipboard` (Wayland).

## Things to try

*"Open Notepad"* · *"volume 40"* · *"what's the time"* · *"remind me in 10 minutes to stretch"* ·
*"tell Mom I'll be late"* · *"play Blinding Lights on Spotify"* · *"close it"* · *"explain this"*
(with text selected) · *"remember that my sister's birthday is in May"* · *"what can you do?"*

The [command reference](https://hypnos.kaushalloya.in/docs/using/commands) lists everything.

## What it can do

| Area | Examples |
|---|---|
| Apps and windows | Open or close any program; minimise, maximise, snap to a side, switch, close tabs |
| Music and media | Play, pause, next; play a song or playlist on Spotify |
| Volume | Up, down, mute, "set volume to 40", microphone volume |
| Files | Find, open, create folders, move, rename, delete (to the Recycle Bin) |
| Messages | Send WhatsApp messages to your contacts (Windows and Mac) |
| System | Lock, sleep, restart, shut down, settings pages, battery, screenshot, Wi-Fi and Bluetooth |
| Everyday helpers | Reminders and timers, time and date |
| Web | Open a website or search in your browser |
| Selected text | "Explain / summarise / translate this", "what's this error?", "read this out" |
| Conversation | Questions answered in its own words, several requests at once, follow-ups ("a bit more") |
| Memory | "Remember that…", "what do you know about me?", "forget…"; only what you ask it to keep |
| Your voice | Learns your voice so it answers only you (and family you add) and ignores the TV |
| Add-ons | New abilities from plugins that speak MCP, an open standard |
| Briefings and nudges | Optional morning summary, battery and disk warnings (off unless you turn them on) |

## Will it run on my computer?

Hypnos checks your computer and picks a setup that fits; you can change it in the Hub.

| Your computer | Setup | What to expect |
|---|---|---|
| A typical laptop (8 to 16 GB of memory, or an Apple M-series Mac) | **Standard** | Everything works, with short pauses for harder requests |
| A graphics card with 6 GB or more, or an M-series Mac with 16 GB | **Pro** | The best hearing and the smartest answers |

Both setups share Hypnos's own command model, so everyday commands are just as quick on either.

## Privacy

- Everything runs on your computer. Nothing you say, type or see leaves it unless you turn on the
  online brain or voice.
- With the online brain on, only the request and a little context go to the provider you picked:
  never your files, your microphone audio, or control of the computer. A picture of the screen is
  sent only when you ask about your screen, and only after you say yes.
- Keys for online providers are kept in their own file on your computer.
- No usage tracking or analytics. History and memory stay on your computer, and you can view and
  delete them in the Hub.

## Documentation

Everything about using and building on Hypnos is at **[hypnos.kaushalloya.in/docs](https://hypnos.kaushalloya.in/docs/)**:

- [Install](https://hypnos.kaushalloya.in/docs/guide/install) and [your first commands](https://hypnos.kaushalloya.in/docs/guide/first-commands)
- [Command reference](https://hypnos.kaushalloya.in/docs/using/commands): everything you can say
- [Settings](https://hypnos.kaushalloya.in/docs/settings/hub) and [privacy and safety](https://hypnos.kaushalloya.in/docs/privacy)
- For developers: the [event protocol API](https://hypnos.kaushalloya.in/docs/developers/protocol), [plugins (MCP)](https://hypnos.kaushalloya.in/docs/developers/plugins) and the [command line](https://hypnos.kaushalloya.in/docs/developers/cli)
- [Troubleshooting](https://hypnos.kaushalloya.in/docs/help/troubleshooting) and [FAQ](https://hypnos.kaushalloya.in/docs/help/faq)

## Report a problem or suggest an idea

- **From the app (easiest):** Hub → **Report a problem**. It fills in the version and, if you
  choose, a short diagnostics report (no keys, contacts or memory).
- **Here:** [open an issue](../../issues/new/choose): *Something isn't working* or *An idea*.


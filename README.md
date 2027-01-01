# <img src="docs/icon-128.png" alt="" width="48" align="center"> Skynr Master

*Formerly **WavMasta**. Same app, new name: your settings, presets and projects carry over.*

[![License](https://img.shields.io/badge/license-Skynr_Master_License-blue?style=flat-square)](LICENSE)
[![Version](https://img.shields.io/badge/version-3.0.2-8B5CF6?style=flat-square)](https://skynrlabs.com/master/)
[![skynrlabs.com](https://img.shields.io/badge/skynrlabs.com-%2424.99-8B5CF6?style=flat-square)](https://skynrlabs.com/master/)
[![Microsoft Store](https://img.shields.io/badge/Microsoft_Store-get_it-0078D6?style=flat-square&logo=microsoft&logoColor=white)](https://apps.microsoft.com/detail/9NBM4FQGLK8V)
[![Free demo](https://img.shields.io/badge/free_demo-Windows_%7C_Mac_%7C_Linux-2EA44F?style=flat-square)](https://skynrlabs.com/master/)

> Your mix in, a release-ready master out.  
> Find what's wrong with your song, fix it, and master it for Spotify, Apple Music and YouTube.

<p>
  <a href="https://apps.microsoft.com/detail/9NBM4FQGLK8V"><img src="https://get.microsoft.com/images/en-us%20dark.svg" alt="Get it from Microsoft" width="200"></a>
</p>

**$24.99** at [skynrlabs.com](https://skynrlabs.com/master/) for Windows, Mac and Linux, with **35% off ($16.24) until January 4, 2027**. Also on the [Microsoft Store](https://apps.microsoft.com/detail/9NBM4FQGLK8V) (signed by Microsoft, updates itself) and the [KVR Marketplace](https://www.kvraudio.com/marketplace/skynr-master-by-skynr-labs). Pay once: every update is free. Want both apps? [Skynr Master and Skynr MIDI together](https://itch.io/s/224163/skynr-labs-audio-toolkit-bundle-skynr-midi-skynr-master) are $21.99 until January 4, 2027, then $27.99.

**Already own Skynr Master or WavMasta? 3.0.2 is a free update.**

🎛️ **Mix in a DAW?** [Skynr Master Live](#skynr-master-live-the-plugin) is the mastering chain as a plugin, sold separately.

🎧 **Try it free first.** The free demo is on [skynrlabs.com](https://skynrlabs.com/master/) for Windows, Mac and Linux, and as the free trial on the [Microsoft Store](https://apps.microsoft.com/detail/9NBM4FQGLK8V). Check, every repair, cleanup and mastering setting and Before/After work in full. Saved masters have a soft chime in them, it masters up to 3 songs at a time, and reference matching and album mode are in the full version.

![Skynr Master](docs/screenshot.png)

**More:** [skynrlabs.com/master](https://skynrlabs.com/master/) &nbsp;·&nbsp; [Blog](https://skynrlabs.com/blog/) &nbsp;·&nbsp; [Support and FAQ](https://skynrlabs.com/support/) &nbsp;·&nbsp; [Contact](https://skynrlabs.com/contact/?app=master) &nbsp;·&nbsp; [YouTube](https://www.youtube.com/@skynrlabs) &nbsp;·&nbsp; [Instagram](https://www.instagram.com/skynrlabs/)

---

## What Is Skynr Master?

Skynr Master is a desktop app that takes your finished mix and makes it ready for release. It checks the song for problems (clicks, clipped peaks, hiss, hum, a whine, harsh highs and upper mids, sharp "s" and "sh" sounds, bass spread too wide), cleans them up, and brings the song to the right loudness for Spotify, Apple Music and YouTube, with its peaks kept safely under the ceiling.

Every step is laid out in a **signal chain** you can see and adjust: **Repair, Clean, Tone, Dynamics, Stereo and Output**. Press **Before** and **After** to hear the difference at the same loudness, then **Master** to save `<song> - master.wav` next to the original. Your original is never changed.

It's great with AI songs from Suno too: the ready-made **Suno song** sound sets up the cleanup they usually need in one click.

---

## 💬 Why Skynr Master?

Getting a mix to sound finished usually means a chain of plugins, a loudness meter and a lot of guessing. Online mastering services work, but they cost money per song and you can't see what they did.

Skynr Master does the standard mastering steps in one window, tells you in plain English what it found and what it changed, and lets you hear the result fairly before you save anything. It runs entirely on your computer: no uploads, no subscription.

---

## 🆕 New in 3.0.2

- ⚖️ **A fairer Before**: with a quiet mix, Before could play quieter than After, even with **Match loudness** on. Now they play at the same loudness, so you hear only what the mastering changed
- 💿 **Keep quiet songs quieter**: a new **Album mode** option, so a ballad still sounds like a ballad next to the loud songs
- 🎵 **MP3 and AAC under the ceiling**: each file is checked as a player will hear it, and corrected if converting pushed a peak over
- 📤 **WAVs in the format Spotify asks for**, and cleaner highs when converting to 44.1 or 48 kHz
- 🔊 **Surround files** keep every channel when mixed down to stereo, including the vocal in the centre
- 🧲 **Steadier glue**: the left and right sides are compressed together, so the stereo image stays put
- 🔍 **A smarter Check**: it no longer mistakes a held organ note for a whine

## New in 3.0

- 🌈 **See every problem**: a **Spectrogram** view above the player shows hum as a steady line, clicks as thin streaks and hiss as a haze
- 📈 **See your EQ land**: the song's spectrum behind the EQ curve reshapes as you drag a band, with the song as it came dotted beneath, and the meters' spectrum follows the master as it plays
- 🔄 **Change it while it plays**: adjust any setting and the master updates in a moment, from the same spot, while the loudest 20 seconds play on repeat (or the whole song)
- 🎛️ **A signal chain with knobs**: six stages in the order your song goes through them, each with its own on/off switch. Swap **Tone** and **Dynamics** with the ⇄ button to let the EQ shape the compressed sound
- ⓘ **Every control explained**: the info button on each stage says what its knobs do in plain words
- 🎚️ **An EQ you can grab**: up to 12 bands with bells, shelves, notches and 12 or 24 dB/oct cuts. Drag a point or the curve itself, scroll for width, double-click to add a band
- 🔍 **A smarter Check**, tested on full-length songs: finds hum that's only in part of a song, hum and whine under a fade-out or a bass note, hiss under a quiet intro or outro, harsh upper mids (and suggests an EQ dip big enough to fix them), sharp "sh" sounds, a flipped side that cancels on mono speakers, and songs that came from an MP3. It doesn't mistake a held guitar or bass note for hum or a whine
- 🧱 **Limiter controls**: Transparent, Balanced or Aggressive, a ceiling for each song and soft clip. A meter shows how hard the limiter works, and if a song can't get louder without being flattened, Skynr Master tells you instead of crushing it
- 🩹 **Repair**: **Repair clipping** rebuilds clipped peaks and **Remove clicks** takes out pops and crackle. Check turns them on when it hears them
- ✨ **Smooth AI shimmer**: calms the metallic, warbling highs of AI-generated songs
- 🖼️ **A new look**: a smooth waveform with the master over the original, and the meters in one line under the player, with the full meters a click away
- 🎯 **More accurate true peaks**, checked against an independent meter

---

## ✨ Features

- 🔍 **Check this song**: measures loudness and true peak, finds clicks, clipping, hiss, hum, whine, harsh highs and mids, sharp "s" and "sh" sounds, wide bass and mono problems, and suggests a fix for each. A pink dot marks each stage it would change; **Use suggestions** makes those changes
- 🩹 **Repair**: clipping repair and click removal; a flipped side is turned back on its own
- 🧹 **Clean**: noise reduction, hum and whine removal, tame harsh highs, a de-esser (with optional "sh" softening) and AI shimmer smoothing, each only as strong as your song needs
- 🎨 **Tone**: gentle presets (Neutral, Country, Roots rock, Pop, Warm, Bright) with a 12-band EQ on top, or **match a released song's** tone, density, width and loudness
- 🧲 **Dynamics**: glue compression (**Smooth**, **Punchy** or **Three-band** so a loud kick doesn't duck the vocal) and **Restore punch** for songs that were limited too hard
- ↔️ **Stereo**: width from mono to 150%, with **Keep bass centred** to hold everything below 120 Hz in the middle
- 📏 **Loudness for every platform**: Streaming (-14 LUFS), Apple Music (-16), YouTube (-14), Podcast (-16), Loud (-11) and Very loud (-9), with a true-peak limiter that never clips
- 🎧 **Hear it on Spotify, Apple Music or YouTube**: plays your master the way each service will, through a streaming codec and at its loudness, and shows its peak once streamed
- ▶️ **Fair Before and After**: the loudest 20 seconds on repeat or the whole song at equal loudness; switch mid-song and it carries on from the same spot. **Loop A–B**, **Mono**, and zoom in on any part of the waveform or spectrogram
- 💾 **Formats**: WAV 24-bit (for distributors), WAV 16-bit with dither (CD), FLAC, MP3 320, and AAC or Apple Lossless (.m4a) when ffmpeg is installed. Save at 44.1 or 48 kHz, with the song's title, artist and cover art kept
- 🎛️ **Your own sounds**: save a song's settings under a name and use them on any song; **Suno song** is a ready-made starting point for AI songs
- 📦 **Batch and albums**: drop a whole folder; **Apply to all songs** copies one sound to the rest. **Album mode** matches the songs' tone and loudness so the record plays as one, with **Keep quiet songs quieter** to let a ballad stay softer
- 📮 **Prepare Release**: everything a distributor asks for in one folder: masters in the formats you pick, promo excerpts, tags, cover art and a mastering report
- 📋 **A report for every master**: **History** shows what was found, what was changed, how the master measures and what streaming services will do to it
- 🗂️ **Projects**: save the whole session (songs, sounds, loop markers) as a `.skynrmaster` project and pick it up later (older `.wavmasta` projects still open)

---

## 📸 Screenshots

<table>
<tr><td width="50%"><img src="docs/shot-spectrogram.png" alt="The spectrogram view"><br><sub>See every problem in the spectrogram</sub></td><td width="50%"><img src="docs/shot-check.png" alt="Check lists what's wrong"><br><sub>Check finds what's wrong and suggests a fix</sub></td></tr>
<tr><td width="50%"><img src="docs/shot-eq.png" alt="The 12-band EQ over the song's spectrum"><br><sub>An EQ you can grab, over your song's spectrum</sub></td><td width="50%"><img src="docs/shot-limiter.png" alt="Limiter controls"><br><sub>Limiter styles, ceiling and soft clip</sub></td></tr>
<tr><td width="50%"><img src="docs/shot-streaming.png" alt="Hear it on Spotify"><br><sub>Hear it the way Spotify will play it</sub></td><td width="50%"><img src="docs/shot-release.png" alt="Prepare Release"><br><sub>Prepare Release for your distributor</sub></td></tr>
</table>

---

## Skynr Master Live, the plugin

![Skynr Master Live](docs/skynr-master-live.png)

**[Skynr Master Live](https://skynrlabs.com/live/)** puts the mastering chain on your DAW's master bus, so you hear the finished song while you're still mixing it.

- **It sets the loudness for you.** Play the loudest 30 seconds to get going, or the whole song to make it exact, and it lands on your target: -14 LUFS for streaming, or any level you choose. Change a setting and the loudness follows
- **Warm, Balanced and Bright** styles, a 12-band EQ over your song's live spectrum, Glue, Punch, stereo width and a true-peak limiter
- **Before and After at the same loudness**, A/B, a mono check, and meters for loudness, true peak and loudness range
- **The same sound engine as the app**, and the same saved sounds

It runs on Windows, Mac and Linux as VST3 and CLAP, plus an Audio Unit for Logic Pro and GarageBand. There's no AAX version, so it doesn't run in Pro Tools.

**$29.99** once, every update free, from [itch.io](https://skynrlabs.itch.io/skynr-master-live) or the [KVR Marketplace](https://www.kvraudio.com/marketplace/skynr-master-live-by-skynr-labs). The free demo has every feature and no time limit, with a soft chime every 45 seconds.

**Plugin or app?** The plugin is for mastering while you mix. The app is for finished songs: it finds and repairs problems, matches a reference song, masters whole albums and prepares your release.

---

## 📥 Install

### Windows, Mac and Linux: from skynrlabs.com

Buy and download from [skynrlabs.com](https://skynrlabs.com/master/) (payment and downloads are handled by itch.io). Your purchase stays in your itch.io library, so you can download every future update there.

- **Windows 10 and 11:** run the installer. No admin rights needed. Windows may show **"Windows protected your PC"** because this installer isn't code-signed: click **More info → Run anyway**, or get the signed version from the Microsoft Store.
- **Mac:** open the disk image and drag **Skynr Master** into **Applications**. One download works on Apple Silicon and Intel Macs, needs macOS 11 (Big Sur) or newer, and is signed and notarized by Apple, so it opens without a warning. To update, replace the old app in Applications; your settings are kept.
- **Linux:** install the `.deb` (Ubuntu, Debian, Mint) with your software installer or `sudo apt install ./skynr-master_*.deb`, the `.rpm` (Fedora, openSUSE), or make the `.AppImage` executable (`chmod +x Skynr*Master*.AppImage`) and run it on any distribution.

### Windows: Microsoft Store

Open **[Skynr Master on the Microsoft Store](https://apps.microsoft.com/detail/9NBM4FQGLK8V)**. The Store version is signed by Microsoft, so there's no security warning, and it **updates itself**. Use one version or the other, not both.

### KVR Marketplace

Bought it on the [KVR Marketplace](https://www.kvraudio.com/marketplace/skynr-master-by-skynr-labs)? Your code is an itch.io download link: open it, sign in to itch.io (or make a free account) and click **Claim**. Skynr Master is then in your itch.io library for good, with every update.

### Upgrading from WavMasta

WavMasta is now called Skynr Master. Your settings, saved sounds, history and recent projects move over the first time you open Skynr Master, and your `.wavmasta` projects still open.

- **Microsoft Store:** nothing to do. WavMasta updates itself to Skynr Master.
- **Windows (itch.io):** install Skynr Master and open it once, then remove the old app with **Settings → Apps → WavMasta → Uninstall**.
- **Mac:** drag Skynr Master into **Applications**, open it once, then drag the old **WavMasta** to the Bin.
- **Linux:** install the new package, open Skynr Master once, then remove WavMasta with your software manager (or delete the old AppImage).

---

## ⚙️ How It Works

1. **Add songs**: drop WAV, FLAC, MP3, AIFF or OGG files (or a whole folder) anywhere in the window, or press **Add songs**. Use your final mix, ideally peaking around -3 to -6 dB with no limiter on the master bus.
2. **Check**: Skynr Master measures the song and lists what's wrong. **Use suggestions** turns on the fixes; **Details** shows everything it found.
3. **Shape the sound**: the signal chain runs left to right. **Repair** and **Clean** fix problems, **Tone** sets the character (or match a **Reference** song), **Dynamics** glues the mix and restores punch, **Stereo** sets the width, and **Output** sets the loudness. A stage whose top edge is lit is changing the sound; its round button switches it off and on.
4. **Hear before and after**: **Before** and **After** play the loudest stretch on repeat (or the whole song) at equal loudness, so you hear only what changed. Change a setting while it plays and it updates in a moment, from the same spot. **Hear it on** plays it the way Spotify, Apple Music or YouTube would.
5. **Master**: saves `<song> - master` next to each song (or the folder you pick), with the title, artist and cover art kept. **Prepare Release** exports a full package for your distributor instead.

### The signal chain

| Stage | What it does |
|---|---|
| 1 · Repair | **Repair clipping** rebuilds peaks clipped flat (up to 2 ms); **Remove clicks** patches pops and crackle and leaves drums alone. A flipped side is turned back on its own, and Check says if the song came from an MP3 |
| 2 · Clean | **Noise reduction** lowers steady hiss in the quiet parts; **Tame harsh highs** turns down a fizzy top by up to 6 dB; **De-ess** softens sharp "s" and "t" sounds (optionally "sh" and "ch" too); **Smooth AI shimmer** evens out warbly highs; **Remove hum and whine** notches out mains hum and steady whines |
| 3 · Tone | A gentle **Tone** preset, or a **Reference** song to match (80% is natural), with your own 12-band **EQ** on top |
| 4 · Dynamics | **Glue** compression (Smooth, Punchy or Three-band; 20-40% is gentle) and **Restore punch** for songs that came in squashed flat. The ⇄ button swaps Tone and Dynamics |
| 5 · Stereo | **Stereo width** from mono to 150%, and **Keep bass centred** below 120 Hz |
| 6 · Output | **Loudness** target, **Ceiling** (-1.0 dBTP is safe everywhere; louder masters are kept under -2), the **Limiter** style (Balanced is the usual choice), **Soft clip**, **Fade-out** and **Trim silence** |

### ⌨️ Keyboard shortcuts

| Keys | Action |
|---|---|
| `Ctrl+O` | Add songs |
| `Ctrl+I` | Check the selected song |
| `Space` | Play, or switch between Before and After |
| `Ctrl+B` / `Ctrl+P` | Hear before / after |
| `↑` `↓` | Pick a song |
| `Esc` | Close the open panel or the meters, or stop playback |
| `Ctrl+Enter` | Master |
| `Ctrl+N` / `Ctrl+S` / `Ctrl+Shift+S` | New project / save / save as |
| `Ctrl+2` to `Ctrl+4` | History, Settings, Help (again to close) |
| `F1` | Help |
| `Ctrl+Q` | Quit |

On a Mac, use `⌘` instead of `Ctrl`.

---

## 💡 Tips

- Mastering polishes a good mix; it can't fix a bad one. If the vocal is buried or the bass is boomy, fix it in the mix first.
- Louder isn't better on streaming. Spotify and YouTube turn songs down to about -14 LUFS, so a -9 master just ends up sounding flatter. Try **Hear it on** to hear for yourself.
- Pick the glue style by ear: **Punchy** for songs built on live drums, **Three-band** when a big kick or bass makes the vocal dip, **Smooth** for everything else.
- Use only as much noise reduction as Check suggests; too much makes cymbals and breaths sound watery.
- Small EQ moves go a long way: 1 to 3 dB is usually plenty.
- Pick a reference in the same style as your song, mastered the way you want yours to sound. Start at 80% and adjust by ear.
- Upload **WAV 24-bit** to your distributor (DistroKid, CD Baby, TuneCore and others).

---

## 🩺 Troubleshooting

| Problem | Fix |
|---|---|
| **"Windows protected your PC"** when installing | That's the installer from skynrlabs.com, which isn't code-signed. Click **More info → Run anyway**, or install the signed version from the [Microsoft Store](https://apps.microsoft.com/detail/9NBM4FQGLK8V). |
| The Mac app won't open | Make sure you dragged it into **Applications** first and are on macOS 11 or newer. If it still won't start, [open an issue](https://github.com/skynrlabs/SkynrMaster/issues) and say which Mac and macOS version you have. |
| The master sounds squashed or lifeless | Use **Streaming (-14 LUFS)** instead of Loud or Very loud, lower **Glue** to 20-30%, try the **Punchy** glue style, or add some **Restore punch**. |
| Skynr Master says the song can't get louder | The limiter would have to flatten it to reach that loudness. Pick a quieter target: on streaming it will sound just as loud. |
| The vocal dips every time the kick or bass hits | Set the glue style to **Three-band**. |
| Matching a reference barely changes anything | Raise **Match** towards 100%, and check **History** for what it changed. A reference in a different style from your song won't match well. |
| Watery, swirly or "underwater" sound | Lower **Noise reduction** or **Smooth AI shimmer**. |
| The highs sound dull | Lower **Tame harsh highs** and **Noise reduction**, or try the **Bright** tone. |
| **Check** says the song came from an MP3 | Master the WAV or FLAC if you have it: the MP3's lost highs can't be brought back. |
| **Check** reports clipping | Turn on **Repair clipping**, or better, export the mix a few dB quieter and master that. |
| A hum or buzz is still there | Hum removal catches steady tones. A buzz that comes and goes, or changes pitch, needs fixing in the mix. |
| Crackles or distortion after uploading | Lower the **Ceiling** to -2.0 dBTP and master again. |
| **Skynr Master Live** doesn't show up in your DAW | Rescan plugins, then look under **Skynr Labs**. The [support page](https://skynrlabs.com/support/#live) lists the folders your DAW should scan, and more plugin help. |
| No sound when pressing Before or After | Check the speaker picked at the right of **Hear it on**, your system volume and that headphones or speakers are connected. Pick **System default** if the device you chose was unplugged. |

Still stuck? [Open an issue](https://github.com/skynrlabs/SkynrMaster/issues) with your settings and, if you can share it, a short clip of the song.

---

## 🔐 Privacy

Skynr Master runs entirely on your computer. Your audio is never uploaded anywhere. Projects and release packages are written to the locations you choose. A small `settings.json` remembers export defaults, saved sounds and recent projects, plus the window's size and position. It is stored in `%APPDATA%\Skynr Master` on Windows, `~/Library/Application Support/Skynr Master` on macOS or `~/.config/skynr-master` on Linux. Before/After plays straight from memory; nothing is written to disk until you master.

---

## 💜 Support Skynr Master

Skynr Master is made by one person. If it saves you time, you can buy it at [skynrlabs.com](https://skynrlabs.com/master/), on the [Microsoft Store](https://apps.microsoft.com/detail/9NBM4FQGLK8V) or on the [KVR Marketplace](https://www.kvraudio.com/marketplace/skynr-master-by-skynr-labs), or sponsor Skynr Labs on [GitHub Sponsors](https://github.com/sponsors/skynrlabs). A rating or review, starring the repo, following [@skynrlabs](https://www.instagram.com/skynrlabs/) and sharing it with other musicians all help too.

---

## 🐞 Bugs and ideas

Found a bug, a sound problem, or have an idea? [Open an issue](https://github.com/skynrlabs/SkynrMaster/issues/new/choose), or use the [contact form](https://skynrlabs.com/contact/?app=master&kind=bug) on skynrlabs.com. This repo is where Skynr Master and Skynr Master Live are supported; the source code itself is private.

## 🔒 Security

See [SECURITY.md](SECURITY.md) to report a vulnerability privately.

## 💬 Help

Questions about using it? See [Support and FAQ](https://skynrlabs.com/support/), send a message with the [contact form](https://skynrlabs.com/contact/?app=master), or email [support@skynrlabs.com](mailto:support@skynrlabs.com).

## 📄 License

Skynr Master is proprietary software under the [Skynr Master License](LICENSE). Copyright © 2026 Skynr Labs.

- **You can** install and use Skynr Master on computers you own or control, whatever you paid for it.
- **Your music is yours.** Masters you make with Skynr Master are yours to use however you like, commercial releases included.
- **You can't** share, sell or reverse-engineer Skynr Master without written permission (except as the third-party libraries' own licenses allow). Point people to [skynrlabs.com](https://skynrlabs.com/master/) or the [Microsoft Store](https://apps.microsoft.com/detail/9NBM4FQGLK8V) instead.

Earlier versions released under the MIT License, and the source code once published under the earlier source-available WavMasta License, stay under those licenses. See [LICENSE](LICENSE) for the full terms.

### Third-party libraries

Skynr Master is built on [Tauri](https://tauri.app) and [Svelte](https://svelte.dev) (MIT/Apache-2.0, MIT), [Symphonia](https://github.com/pdeljanov/Symphonia) (MPL-2.0), [RustFFT and RealFFT](https://github.com/ejmahler/RustFFT) (MIT/Apache-2.0), [cpal](https://github.com/RustAudio/cpal) (Apache-2.0), [hound](https://github.com/ruuda/hound) (Apache-2.0), [flac-codec](https://github.com/tuffy/flac-codec) (MIT/Apache-2.0), [Lofty](https://github.com/Serial-ATA/lofty-rs) (MIT/Apache-2.0) and [Rayon](https://github.com/rayon-rs/rayon) (MIT/Apache-2.0); MP3s are written with [LAME](https://lame.sourceforge.io) (LGPL). The interface uses the [Roboto](https://fonts.google.com/specimen/Roboto) font (Apache-2.0).

---

Made by [Skynr Labs](https://skynrlabs.com) &nbsp;·&nbsp; [skynrlabs.com](https://skynrlabs.com/master/) &nbsp;·&nbsp; [Microsoft Store](https://apps.microsoft.com/detail/9NBM4FQGLK8V) &nbsp;·&nbsp; [KVR Marketplace](https://www.kvraudio.com/marketplace/skynr-master-by-skynr-labs) &nbsp;·&nbsp; [YouTube](https://www.youtube.com/@skynrlabs) &nbsp;·&nbsp; [Instagram](https://www.instagram.com/skynrlabs/)

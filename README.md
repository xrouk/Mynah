# Mynah

[![Download](https://img.shields.io/github/v/release/xrouk/Mynah?color=ffb81c&label=download&sort=semver)](https://github.com/xrouk/Mynah/releases/latest)
![Windows](https://img.shields.io/badge/platform-Windows-6ea8ff)

A live AI voice changer for Windows, written in Rust. A neural network listens to
what you say and says it again in another voice, a moment later. Everything runs
on your PC; no audio leaves it.

Built by Rouk and Claude.

![The Voices page](docs/voices.png)

## Start

1. Download the file ending in `setup.exe` from
   [Releases](https://github.com/xrouk/Mynah/releases/latest) and open it. It installs
   Mynah with everything it needs, and offers the virtual microphone from step 3.
   Mynah isn't code-signed, so Windows may warn you the first time.
2. Press the play button on a voice to go live with it. **Start** goes live too, with
   your own voice until you turn **AI on**. Press **Hear me** to listen to yourself
   (wear headphones, or it will echo).
3. In Discord, OBS or a game, set the microphone to **CABLE Output**.
   That needs [VB-CABLE](https://www.vb-cable.com) by VB-Audio, which the installer
   can add. It's donationware, all participations are welcome. Restart your PC after
   adding it. If your own sound goes quiet, pick your speakers again in Windows'
   sound settings.
   In Discord, also turn off Krisp noise suppression: it can mistake character
   voices for noise.

You need 64-bit Windows 10 (version 1903) or newer and about 1.5 GB of space. The
installer needs no administrator, except for VB-CABLE. To remove Mynah, use Windows'
Installed apps; it asks before deleting anything of yours.

### Updates

Mynah tells you when there's a new version, and installs it when you press
**Update**: a download without the big AI models, then it closes for a few seconds. Your settings, voices
and sounds stay. It never updates by itself or while you're live. Before installing,
it checks that the update carries our signature.

To find out, Mynah asks GitHub when it opens and once a day. GitHub sees your internet
address, as any website does, and Mynah's version; nothing else is sent. You can turn
this off under Settings, Updates. If you have 1.2.0 or older, get the new installer
once by hand.

Versions up to 1.1.1 came as a zip. To move your settings, voices and sounds over, run
the installer, close Mynah, and copy the `library` folder from the old Mynah folder
into `%LOCALAPPDATA%\Programs\Mynah`.

### Check your download (optional)

Releases are signed with [Minisign](https://jedisct1.github.io/minisign/), so you can
check that a file came from us and wasn't changed. Download the `.minisig` file next
to it, then run this in the same folder:

```powershell
minisign -Vm Mynah-1.6.0-setup.exe -P RWQ9bjPMRHW04jNxwyYVgj0fC3pnvl5ZGeBQsmjgCikin5GqRhwuuZo3
```

It should say `Signature and comment signature verified`. The same public key is in
[minisign.pub](minisign.pub).

## What's in it

- **29 AI voices**: Juniper, Miles, Robin the kid and 26 characters. Right-click one
  for a shortcut. Juniper, Miles and Robin have AI models of their own, for the most
  natural sound.
- **Your pitch**: they rise and fall when you do, in their own register. Settings
  can turn that down, or let the AI make up its own melody.
- **Soundboard** with 12 sounds, search and favorites. Add your own (wav, mp3, ogg,
  flac, m4a), loop them, and give them shortcuts that work inside games. Pressing a sound again can
  stop, pause, restart or overlap it, or it can repeat for as long as you hold it.
- **Trim and cut** a sound without touching its file, so you can always undo it.
- **Online sounds**: search [Myinstants](https://www.myinstants.com), listen, and add
  what you like to your soundboard.
- **Play something through your mic**: a song or sound file with a seek bar and volume,
  or the sound of an open app, like a video in your browser.
- **Clip** turns the last 15 seconds into a sound pad. **Record** saves everything
  others hear to `recordings`.
- **Voice Lab**: learn a voice from a short clip, blend two voices, import RVC v2
  models, stack 12 effects, or convert a whole recording.
- **Autotune**: a voice card that snaps your own voice to the notes of A minor.
- **Colors**: 12 themes, light and dark, plus any highlight color, in Settings.
- **System tray**: minimizing tucks Mynah away by the clock, where it keeps
  changing your voice and shortcuts keep working. Click the bird to bring it back,
  or right-click it to start, stop, mute or quit. Settings, Run in the background
  turns this off, makes the X button do the same, or starts Mynah with Windows.

![The Soundboard](docs/soundboard.png)

Your settings, voices and sounds are in the `library` folder next to the app.

If the AI is loading or fails, Mynah sends silence, never your real voice. Your
natural voice is only sent while **AI off** shows, which is how Mynah opens.

## Good to know

- Expect about 0.8 seconds of delay with the built-in voices, or 0.6 with the
  shortest delay under Settings, Quality and speed. Juniper, Miles, Robin and RVC voices take
  about 1 second. The AI needs to hear part of a word before it can say it.
- Following your pitch adds about 0.04 seconds of delay.
- Most built-in voices sound like a good phone call. Juniper, Miles, Robin and RVC voices are
  fuller, and run best on a graphics card.
- RVC import supports v2 models with pitch (`.pth` or `.onnx`). Version 1 models
  and `.index` files are not supported.
- If the sound breaks up, choose a lighter setting under Settings, Quality and speed.
- If you unplug your headphones or microphone, Mynah uses them again by itself once
  they're back.
- Sending an app's sound needs Windows 10 version 2004 or newer. All of that app's sound
  goes out: for a browser, every tab. Check that you may share what you play.
- Online sounds come from Myinstants, which isn't part of Mynah. It sees your internet
  address when you open that view, search, listen or add. People upload the sounds
  there, so check that you may use one before you stream or publish it.
- Only copy the voice of someone who has agreed to it.

## License

Mynah is free to download and use, but it is not open source: the source code is not published, and all rights are reserved. The AI models and libraries keep their own
licenses, listed below, in [licenses](licenses) and in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

## Credits

| Part | Source | Licence |
| --- | --- | --- |
| MeanVC2 voice conversion | [kiarina/MeanVC2-ONNX](https://huggingface.co/kiarina/MeanVC2-ONNX) | Apache-2.0, see `models/meanvc2/NOTICE` |
| WavLM speaker encoder (`speaker.int8.onnx`) | same | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) |
| ContentVec and RMVPE | [TigreGotico/voiceclonnx-rvc](https://huggingface.co/TigreGotico/voiceclonnx-rvc) | ContentVec MIT, RMVPE Apache-2.0, see `models/rvc` |
| RVC v2 model design, and the base model Juniper, Miles and Robin were trained from | [RVC project](https://huggingface.co/lj1995/VoiceConversionWebUI) | MIT |
| Speech the bundled voices were made from | [Kokoro 82M](https://huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX) | Apache-2.0 |
| ONNX Runtime, through [ort](https://docs.rs/crate/ort) | Microsoft | MIT |
| VB-CABLE, in the installer, unmodified | [VB-Audio](https://www.vb-cable.com) | Donationware, see [VB-Audio's terms](https://vb-audio.com/Services/licensing.htm) |
| Visual C++ runtime, in the installer | [Microsoft](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist) | Microsoft's own terms |
| DirectML (`DirectML.dll`) | [Microsoft](https://www.nuget.org/packages/Microsoft.AI.DirectML) | Microsoft's own terms |

The bundled voices come from synthetic speech, not from recordings of a particular
person. The soundboard sounds are generated by Mynah's own code.

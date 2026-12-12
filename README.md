# Laberbacke

### Hold a key. Speak. Put your words where you work.

Place the cursor in a message, document or browser field. Hold your recording
key, speak and release it. Laberbacke streams your voice to Gemini as you talk
and inserts the finished text in one go. Double-tap the key to dictate hands-free.
Your dictionary helps with names and technical terms in German and English.

[**Download the latest release**](https://github.com/till10k/Laberbacke-Releases/releases/latest) · [Installation](#installation) · [Privacy](#privacy)

## What changed in 0.8.0

- **Keep talking past 30 minutes.** The automatic cutoff is gone. Laberbacke
  renews the live connection in the background. Long recordings still need
  enough memory and storage on your Mac.
- **Start the next dictation as soon as the microphone is free.** Laberbacke
  can finish preparing the previous recording in the background. If you quit
  just after releasing the key, the app waits for that last recording to finish.
- **Recover a dropped connection.** Laberbacke can reconnect while you speak,
  start a retry sooner and resend large recordings in sections. Press Escape
  to cancel processing, even during a stalled upload.
- **Keep what you just copied.** If you copy something else while Laberbacke
  prepares to paste, it leaves your new clipboard contents alone and shows your
  dictation on a card for you to copy.

**Get one finished insertion.** Laberbacke waits for the final sections of a
long dictation before it pastes. If the destination app doesn't accept the
text, you can recover it from the card or, with history enabled, from history.

With history enabled, you can retry a recording that finished saving after a
timeout. Offline recordings can be transcribed once you're back online with
the same account. The result goes to history, so it won't appear in a different
chat. Retries may use additional quota. Time to insertion depends on the
recording, your connection, the speech service and the receiving app.

## Talk to Gemini about your desktop

Open **Laberbacke → Desktopgespräch mit Gemini …** for a separate voice
conversation in German. Ask about an open document, check your calendar or
play a track in Spotify. Use **Rechte einrichten …** to review Mac permissions.
If your account doesn't include desktop access, you'll need your own Gemini
API key. Usage then goes through your Google account.

**Hands-free control is on by default.** Gemini can click, type, run scripts
and send messages. To review clicks, typing and scripts individually, turn off
**Desktop freihändig steuern** before starting. Laberbacke remembers your choice.

**Close sensitive windows first.** Google receives microphone audio and screen
images throughout the conversation, even with hands-free control off. Gemini
can also receive text from supported files in your home folder and iCloud Drive.
Laberbacke saves notes and summaries locally and shares them with Gemini for
context in later sessions. **Leeren …** clears the local memory.

Choose **Gespräch starten** to begin and **Gespräch beenden** to stop.
By default, tapping **Fn three times** starts or ends the conversation.
You can also say **“Okay, Ende”** to stop.

## Installation

You'll need an Apple Silicon Mac (M1 or newer), macOS 14 or later and an
approved Laberbacke account. The interface is in German. Cloud transcription
requires internet access. Downloading the app doesn't create an account.

1. Download the DMG from the [latest release](https://github.com/till10k/Laberbacke-Releases/releases/latest).
   The app is self-signed and **not notarized by Apple**. Before opening the DMG,
   run the SHA-256 command on that release page. Only proceed if the entire
   checksum matches.
2. Drag **Laberbacke.app** into **Applications** and launch it from there.
   Follow the first-launch instructions for your macOS version in
   [INSTALLATION.txt](https://github.com/till10k/Laberbacke-Releases/releases/latest/download/INSTALLATION.txt).
3. Sign in, allow microphone and Accessibility access, then try a short dictation.

Sparkle downloads updates automatically, verifies the signed feed and archive,
and waits for dictation and insertion to finish before restarting.

## Privacy

Ordinary dictation streams audio directly to **Google Gemini**. It sends
dictionary hints, filtered terms from visible windows across your displays
and a short app description. Those terms can include sensitive information.
Ordinary dictation takes no screenshots.

Retries can send some or all of the audio to Google again through the operator's
server, which can retain an encrypted transcript until your Mac confirms it
was saved or for up to 30 days. Optional GPT rewriting sends text and instructions
to OpenAI through the operator.

History and saved recordings live on your Mac. Your dictionary and learned
corrections sync with your account. Other active users can see your display
name, profile picture and dictation totals on the leaderboard. The operator
receives diagnostic reports by default, including your account ID and email
when signed in. See [DATENSCHUTZ.txt](https://github.com/till10k/Laberbacke-Releases/releases/latest/download/DATENSCHUTZ.txt)
for details on storage, reporting and deletion.

## Earlier releases

- [0.7.12](https://github.com/till10k/Laberbacke-Releases/releases/tag/v0.7.12) moved all dictation to Gemini and removed the model picker. Retries now use the same speech service.
- [0.7.11](https://github.com/till10k/Laberbacke-Releases/releases/tag/v0.7.11) expanded Edit menu support for pasting.
- [0.7.7](https://github.com/till10k/Laberbacke-Releases/releases/tag/v0.7.7) improved recovery after a timeout or microphone dropout.
- [0.7.5](https://github.com/till10k/Laberbacke-Releases/releases/tag/v0.7.5) improved detection of key releases.
- [0.7.4](https://github.com/till10k/Laberbacke-Releases/releases/tag/v0.7.4) added temporary muting of supported speakers during dictation.
- [0.7.3](https://github.com/till10k/Laberbacke-Releases/releases/tag/v0.7.3) added background connection renewal for long dictations.

[Browse all releases](https://github.com/till10k/Laberbacke-Releases/releases)

---

<sub>This repository distributes the built app. © 2026 Rügamer-Steiner. All rights reserved.</sub>

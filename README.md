# Laberbacke

### Hold a key. Speak. Put your words where you work.

Place the cursor in a message, document or browser field. Hold your recording
key, speak and release it. Laberbacke streams your voice to Gemini as you talk
and inserts the finished text in one go. Double-tap the key to dictate hands-free.
Your dictionary helps with names and technical terms in German and English.

[**Download the latest release**](https://github.com/till10k/Laberbacke-Releases/releases/latest) · [Installation](#installation) · [Privacy](#privacy)

## What changed in 0.10.1

- **Your text is there in 1.6 seconds on average, down from 2.4.** A second model
  listens while you speak. If both understood the same words, the text appears
  about 0.6 seconds after you let go of the key. That was the case in 42% of 315
  real dictations.
- **Corrections arrive faster, too.** When the models disagree, Laberbacke waits
  for the correction. It now asks for it twice at the same time and takes the
  first good answer.
- **Come back from a break and start talking.** After 15 minutes without input,
  the closed connection is back within about two seconds of your first key press
  or click, plus the time to connect. It used to take up to 30 seconds to notice.
- **Just as accurate as 0.10.0.** On 320 real dictations, the faster way left as
  many errors that change the meaning as correcting every single one: 21.

The times include an assumed half second for the detour through our server and
leave out pasting. Dictations longer than 30 seconds usually still wait for the
correction, and those longer than four minutes keep the live text. The
[release notes](https://github.com/till10k/Laberbacke-Releases/releases/tag/v0.10.1)
explain how this was measured.

**Get one finished insertion.** Laberbacke waits for the final sections of a
long dictation before it pastes. If the destination app doesn't accept the
text, you can recover it from the card or, with history enabled, from history.

With history enabled, you can retry a recording that finished saving after a
timeout. Offline recordings can be transcribed once you're back online with
the same account. The result goes to history, so it won't appear in a different
chat. Retries may use additional quota. Time to insertion depends on the
recording, your connection, the speech service and the receiving app.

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

Ordinary dictation streams audio directly to **Google Gemini**, where two models
listen at the same time. It sends dictionary hints, filtered terms from visible
windows across your displays and a short app description. Those terms can include
sensitive information. Ordinary dictation takes no screenshots.

After you let go of the key, Laberbacke also sends the recording and the live text
to Google through the operator's server, often even if the two models agree. The
server asks for the correction twice at the same time. The corrected text is kept there
encrypted for at most one hour. Retries can also send some or all of the audio
again; that transcript can stay encrypted on the server until your Mac confirms
it was saved or for up to 30 days. Optional GPT rewriting sends text and instructions
to OpenAI through the operator.

History and saved recordings live on your Mac. Your dictionary and learned
corrections sync with your account. Other active users can see your display
name, profile picture and dictation totals on the leaderboard. The operator
receives diagnostic reports by default, including your account ID and email
when signed in. See [DATENSCHUTZ.txt](https://github.com/till10k/Laberbacke-Releases/releases/latest/download/DATENSCHUTZ.txt)
for details on storage, reporting and deletion.

## Earlier releases

- [0.10.0](https://github.com/till10k/Laberbacke-Releases/releases/tag/v0.10.0) added the correction by a stronger model, which cut errors that change the meaning from 48 to 23 in 320 real dictations.
- [0.9.0](https://github.com/till10k/Laberbacke-Releases/releases/tag/v0.9.0) saved the last dictation when you quit, kept recordings the service turned down and removed the desktop conversation.
- [0.8.2](https://github.com/till10k/Laberbacke-Releases/releases/tag/v0.8.2) made double-tap Fn lock the microphone on without waiting for a third tap.
- [0.8.0](https://github.com/till10k/Laberbacke-Releases/releases/tag/v0.8.0) removed the 30-minute limit and added recovery for dropped connections.
- [0.7.12](https://github.com/till10k/Laberbacke-Releases/releases/tag/v0.7.12) moved all dictation to Gemini and removed the model picker. Retries now use the same speech service.
- [0.7.11](https://github.com/till10k/Laberbacke-Releases/releases/tag/v0.7.11) expanded Edit menu support for pasting.
- [0.7.7](https://github.com/till10k/Laberbacke-Releases/releases/tag/v0.7.7) improved recovery after a timeout or microphone dropout.
- [0.7.5](https://github.com/till10k/Laberbacke-Releases/releases/tag/v0.7.5) improved detection of key releases.
- [0.7.4](https://github.com/till10k/Laberbacke-Releases/releases/tag/v0.7.4) added temporary muting of supported speakers during dictation.
- [0.7.3](https://github.com/till10k/Laberbacke-Releases/releases/tag/v0.7.3) added background connection renewal for long dictations.

[Browse all releases](https://github.com/till10k/Laberbacke-Releases/releases)

---

<sub>This repository distributes the built app. © 2026 Rügamer-Steiner. All rights reserved.</sub>

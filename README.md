# Laberbacke

### Hold a key. Speak. Put your words where you are working.

Laberbacke is a dictation app for Apple Silicon Macs. Hold your recording key,
speak, and release it to insert the completed text into your current app.
Your dictionary, familiar work terms, history and saved recordings stay part
of the same workflow.

Version 0.7.2 lets every user choose **Gemini, MAI Transcribe or Soniox** in
**Settings → Language → Transcription model**. Your choice stays saved for your
Laberbacke account on this Mac, including after restarting or signing out.
Another account keeps its own selection.

New recordings use your chosen provider or the administrator’s default. Audio
streams directly from your Mac. If the provider cannot connect or stops
responding, Laberbacke 0.7.11 can send the same recording to another provider
to finish it. This also applies when retrying a saved recording. Your account
supplies short-lived access. Permanent keys stay on the server.

[**Download the latest release**](../../releases/latest)

### Pay for audio, without a Laberbacke subscription

Costs depend on the selected provider. Soniox real-time transcription is listed at **about $0.12 per audio hour**, or
**roughly $0.002 per audio minute**. Five hours of processed audio would therefore cost
**about $0.60** at that estimated rate. Actual billing is token-based and
depends on audio and text context. Retries and aborted audio can add usage;
optional text refinement and service infrastructure add separate costs. The
shared provider account is billed to the operator. Local tariff figures are
estimates; the provider's bill remains authoritative.

For comparison, [Wispr Flow Pro](https://wisprflow.ai/pricing) lists **$15 per
user per month**, or **$12 per month billed annually**, checked October 29,
2026. Its free plan lists 2,000 words per week on desktop. These are different
cost models: a paid managed service versus a separately operated app and cloud
account. This comparison is about published pricing; Wispr's recognition
speed and quality have not been measured against this build.

Soniox pricing source: [Soniox API pricing](https://soniox.com/pricing).

### New in 0.7.11 — Recover dictations during a provider outage

When a speech service stalls, Laberbacke can try another one automatically.
Short recordings also leave the retry queue sooner. If Chrome or Claude holds
Secure Input in the background, Laberbacke can paste through the Edit menu.
Password fields stay protected. [Read the 0.7.11 release notes](../../releases/tag/v0.7.11).

### New in 0.7.7 — Recover a dictation that stalls

If Chrome releases secure keyboard input while your text field still has
focus, Laberbacke can finish the paste automatically. If a paste stalls,
you can copy the finished text from the dictation card. With history enabled,
you can retry a recording that timed out or came back blank, or transcribe
what your Mac captured before a microphone dropout. Gemini now checks empty
passages for audible input and can try the full recording sooner if its
second attempt fails. We checked the paste in Chrome and reproduced these
recognition failures with synthetic audio and simulated provider responses.

### New in 0.7.6: when Google stalls, your text doesn't

When Gemini does not answer after you release the key, Laberbacke no longer
waits for it. Previously it held on for up to 45 seconds before trying again;
one dictation with 34.1 s of audio took 49.0 s to appear. Now the affected
stretch of audio goes out a second time, in parallel, as soon as the answer is
overdue (1.4 s after release for a 28-second dictation), and whichever answer
arrives first is used. Measured against Google's service on November 15, 2026,
that second pass delivered in 2.8 s for 6 s of audio, 3.7 s for 28 s and
5.5–6.3 s for 97 s. In long dictations, a stalled or dropped stretch is redone
on its own while you keep talking, instead of the whole recording being sent
again.

Google's more common stall of about five seconds still costs about five
seconds. The timings come from synthetic speech with clear pauses; one of six
193-second test runs returned 28 words too many and could not be reproduced. A
full 30-minute dictation has not been run. The second pass applies to Gemini
only.

### New in 0.7.5: let go and keep going

When a release event for Fn, Command or Control goes missing, Laberbacke now
checks the current key state and catches up after two consecutive checks
confirm the release. Previously, that recovery depended on macOS reporting
a disabled keyboard listener, so a held recording could remain active.
Recordings finish through the normal transcription path, and deliberately
locked hands-free recordings stay running until you stop them.

The keyboard suite passed 99 tests, including 60 repeated missing-release
cycles. Confirmation on the originally affected Mac is still pending.
This targets lost modifier-release events; it does not cover custom keyboard
shortcuts, a frozen app or an unresponsive audio driver.

### New in 0.7.4: your videos stay out of your text

When a video or music plays through your speakers while you dictate — built-in,
a display or a Bluetooth speaker — Laberbacke mutes that output for as long as
the dictation runs and turns it back on the moment you let go. Before, the
Mac's microphone heard the speakers and every model wrote down what the video
said (measured on November 10, 2026: a test sentence played at 63% volume was
transcribed almost word for word). Headphones and AirPods are unchanged, and
nothing is touched while no other app is playing. The first 0.3 seconds after
you press the key are not covered, Bluetooth speakers with a hands-free
microphone count as headsets, and outputs without a mute control (many HDMI
displays) stay unprotected. A real dictation with a video playing through the
release build has not been measured.

### New in 0.7.3: long Gemini dictations, back in seconds

Gemini dictations longer than about four minutes no longer keep loading after
you release the key. Gemini ends a live recording by itself 222 seconds after
it starts (measured against Google's service on November 10, 2026); Laberbacke
now renews the connection every three minutes in the background, so the text
is ready seconds after the last section closes. If a connection drops, long
Gemini recordings are recovered in up to six parallel parts instead of one
slow pass. Gemini is the default model for new accounts; an existing personal
choice stays. Long Soniox recordings recover reliably again and about three
times faster. A real ten-minute Gemini dictation through the app has not yet
been measured; recordings remain capped at 30 minutes.

### New in 0.7.2: your personal choice of transcription model

Choose Gemini, MAI Transcribe or Soniox without an administrator changing the
shared default for everyone. Your selection stays saved for your account on
this Mac. Switching models prepares the next dictation immediately, without
carrying over a failed provider's retry delay. An active recording keeps its
original model, including all sections of a long dictation. Recovered offline
recordings and audio reprocessing use the current choice when they start.

### New in 0.7.1: broader insertion and microphone speaker selection

Native apps, browsers and previously unknown editors now share the additional
Paste-menu route. Laberbacke recognizes more custom text fields and checks the
foreground again while preparing an insertion. Switching apps stops the old
attempt and keeps the complete text available; an ambiguous menu response does
not trigger a duplicate paste.

Soniox speaker labels and microphone levels can now select a clearly stronger
voice over quieter background speakers, without a saved voice profile. If the
evidence is unclear, the full transcript is kept. Loudness is only an
approximation of microphone distance, and overlapping audio is not physically
separated. Synthetic audio checks passed their defined keyword checks; real-office
speech and insertion across third-party editors still need broader practical
validation. This is not a guarantee for every text field.

### The details that matter while dictating

* **Keep dictating while usage records are saved.** Version 0.6.1 moves local
  usage writes off the audio path. A busy database can no longer hold up
  every audio packet; counts stay ordered and normal shutdown waits for them.
* **One completed insertion.** Long recordings rotate streaming connections;
  text is released only after all final sections are confirmed. Incomplete
  output is not inserted as if it were the whole recording.
* **German first, English when selected.** Recognition hints keep German
  sentences German while allowing familiar English product names. Selecting
  only English uses English recognition.
* **Record now, recover later.** Completed offline recordings remain on the
  Mac for transcription after reconnecting. Repeated failures eventually pause
  automatic retries, keeping the recording available for manual recovery.
* **Your text has a recovery path.** History and clipboard recovery remain
  available if a target app does not accept automatic insertion.
* **Automatic updates wait for a quiet moment.** Sparkle verifies signed
  update archives and defers restart while a dictation or insertion is active.

### Requirements and limits

Apple Silicon, macOS 14 or later, a permitted Laberbacke account and microphone
and Accessibility permissions are required. The download does not create an
account or broaden the operator's existing access policy. Internet access is
required for cloud transcription. Builds are self-signed and not notarized; follow
`INSTALLATION.txt` in the release for the first launch.

The MAI option is a **Microsoft public preview without an SLA**. Recognition
quality and time to insertion depend on the recording, network and target app.
No universal millisecond latency is promised. The privacy notice inside the app
describes audio sent to the selected and fallback providers, filtered recognition hints, local storage
and optional text processing. Older installations keep their previous speech
path until updated.

Wispr Flow is a trademark of its respective owner. Prices can change.

---

<sub>This repository distributes the built app. Source code lives privately in
`till10k/Laberbacke`. © 2026 Rügamer-Steiner. All rights reserved.</sub>

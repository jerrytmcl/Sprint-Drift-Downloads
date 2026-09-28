<!-- sparkle-sign-warning:
IMPORTANT: This file was signed by Sparkle. Any modifications to this file requires updating signatures in appcasts that reference this file! This will involve re-running generate_appcast or sign_update.
-->
# Sprint Drift 0.1.2

Sprint Drift 0.1.2 is a focused stability and polish release for the timer,
capture, review, and feedback paths. It does not add an account, integration,
new record type, or new background behavior.

## What changed

- Keeps the compact timer and its controls usable at all four screen corners.
- Fixes microphone permission metadata in the packaged app so voice capture can
  request access correctly.
- Briefly confirms successful note, Spark, and voice-note saves on the compact
  control that was used.
- Makes the sprint-ended review window freely movable and stops it from staying
  above other apps.
- Brings Sprint and Spark record lists, date groups, separators, and detail
  layouts into a more consistent visual system.
- Replaces public issue reporting with a simple private feedback form available
  from the app menu, Settings, and Records. Sprint Drift does not automatically
  attach sprint content, recordings, transcripts, or diagnostic data.

## Compatibility

- Apple silicon only.
- macOS 15 or later.
- Existing Sprint Drift records remain local and compatible with this update.
- Optional voice capture still requires the separate 227.5 MB model download;
  transcription runs on this Mac.

## Updating

Sprint Drift checks its signed update feed automatically and asks before
installing. You can also choose **Sprint Drift → Check for Updates…**.

To send feedback, choose **Sprint Drift → Send Feedback…**, or use the
feedback link in Settings or Records. Adding an email address is optional.

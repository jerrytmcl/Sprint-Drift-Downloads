<!-- sparkle-sign-warning:
IMPORTANT: This file was signed by Sparkle. Any modifications to this file requires updating signatures in appcasts that reference this file! This will involve re-running generate_appcast or sign_update.
-->
# Sprint Drift 0.1.3

Sprint Drift 0.1.3 is a focused interaction-reliability update for the floating
companion and ended-sprint review. It does not add an account, integration, new
record type, or new background behavior.

## What changed

- Fans the compact actions inward at all four screen corners so the first and
  last controls meet the nearby screen edges without spilling offscreen.
- Keeps the brief green save confirmation in the exact note, voice, or Spark
  control that was used.
- Makes the expanded overtime state red and immediately recognizable.
- Restores reliable dragging throughout the non-interactive areas of the
  ended-sprint review while preserving normal scrolling and control clicks.
- Makes **Add a reflection** easier to open and restores reliable reflection
  saving.
- Makes the red close control respond on the first click, even when another app
  is active, and preserves the current sprint or saved handoff when hiding the
  companion. **Done for now** remains the explicit action that clears the saved
  handoff.

## Compatibility

- Apple silicon only.
- macOS 15 or later.
- Existing Sprint Drift records remain local and compatible with this update.
- Optional voice capture still requires the separate 227.5 MB model download;
  transcription runs on this Mac.

## Updating

Sprint Drift checks its signed update feed automatically and asks before
installing. You can also choose **Sprint Drift → Check for Updates…**.

To send feedback, choose **Sprint Drift → Send Feedback…**, or use the feedback
link in Settings or Records. Adding an email address is optional.

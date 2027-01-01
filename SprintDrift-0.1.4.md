<!-- sparkle-sign-warning:
IMPORTANT: This file was signed by Sparkle. Any modifications to this file requires updating signatures in appcasts that reference this file! This will involve re-running generate_appcast or sign_update.
-->
# Sprint Drift 0.1.4

This update protects your local records and makes it easier to take a copy
of your work with you.

## What changed

- If a mirror update would replace an unrelated file or a file you edited,
  Sprint Drift stops the update and shows a warning in Records and Settings.
  You can still save your sprint. Choose a new empty folder or resolve the
  conflict and select **Update Mirror**.
- In **Records → Sprints → Export**, save an exact JSON copy of the archive
  or a ZIP of saved and discarded sprints as Markdown. Exports protect the
  original archive against accidental replacement.
- JSON mirrors retain the archive's version information and active sprints.
- You can use a Spark you kept from a discarded sprint as a new intention.

## Compatibility

Sprint Drift requires an Apple silicon Mac running macOS 15 or later.
Your existing records stay on your Mac. No archive migration is needed.

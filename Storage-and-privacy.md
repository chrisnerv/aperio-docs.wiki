# Working files and privacy

> **Preview documentation. APERIO has not been released publicly. No public application download is available.**

APERIO decodes audio, analyzes tracks and prepares intermediate files on your PC. These files allow subsequent previews and exports to reuse calculations. A working-files total is space used by APERIO, not an indication that the disk is full.

## Cleanup

The storage panel separates audio copies, previews, technical files, reclaimable space and free disk space. Manual cleanup deletes recognized unused working audio. It preserves originals, saved exports, the current track and the latest preview. Files needed to recover a missing source may also be protected.

Automatic cleanup is optional and initially disabled. When enabled, it runs after a treatment or at startup to approach the selected storage target. The target is soft: protected files may prevent reaching it. Cleanup is unavailable while a treatment is active.

Deleting working files can make a later operation slower because they need to be recalculated. It does not undo an exported audio file. Do not manually delete unknown files while APERIO is processing.

## Privacy boundaries

The app processes audio locally and has no account, cloud catalog or enabled updater. Source paths, session choices, measurements and diagnostics can remain in local working data. Exported metadata can contain artist, title or other tags from the source.

Review diagnostics before attaching them to an issue, especially local paths and metadata. Do not upload private songs or recordings without permission. This public documentation contains no songs, personal test reports or application source code.

Dependency installation and GitHub operations require a network connection. That is separate from the audio processing workflow.

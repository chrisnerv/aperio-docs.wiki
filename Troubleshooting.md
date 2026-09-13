# Troubleshooting and known limitations

> **Preview documentation. APERIO has not been released publicly. No public application download is available.**

## The app does not start

A public installer is not available yet. The current development build requires a configured Windows environment. If you are testing a build supplied by the developer, report the error and version rather than downloading unofficial replacement files.

## A file will not import

Confirm that it exists, is not empty, and is an MP3, WAV or FLAC with one or two audio channels. An extension alone does not guarantee valid audio. Extremely short files, unknown durations and unsupported channel layouts can be rejected. Check disk space and file access.

## I cannot hear a difference

Check that Processed is selected, the relevant effect is enabled and its amount is above zero. Compare several passages. Smooth and Bass respond dynamically, so they may do little in a passage without the corresponding excess. Width has no useful effect on a mono source. Level controls export loudness rather than preview volume.

## Export is slow

The first export may calculate effects over the whole track, then adjust loudness, encode and measure the result. The final measurements are part of the export, not just the file writing step. Repeated exports with reusable settings can be faster. Progress is an estimate of stages, not a remaining-time guarantee.

## The exported LUFS value is lower than requested

The target may require too much limiting. Read the warning and actual measurements. The app prioritizes its peak ceiling and bounded peak reduction over blindly reaching every requested loudness.

## Current boundaries

- Windows desktop is the supported implementation. MacOS and Linux builds are not validated.
- General-purpose installer, signing and automatic updates are pending.
- No stem separation, multitrack editing, effect automation or recovery of missing detail.
- The current guide and synthetic tests do not replace listening tests or a clean-PC installation test.
- Translation and screen-reader review by independent users remains useful before a public release.

If you have access to a development build, include the app version, Windows version, steps and expected/actual behavior when reporting a problem to the developer. Remove personal information from diagnostics.

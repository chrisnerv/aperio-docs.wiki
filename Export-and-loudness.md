# Export formats and loudness

> **Preview documentation. APERIO has not been released publicly. No public application download is available.**

## Which format should I choose?

| Format | Typical use |
| --- | --- |
| WAV · 48 kHz / 24-bit | Default for a high-quality file and further delivery |
| WAV · 44.1 kHz / 24-bit | A destination or project specifically requiring 44.1 kHz |
| WAV · 44.1 kHz / 16-bit | CD-resolution audio and broad compatibility |
| WAV · 48 kHz / 32-bit float | Further work in software supporting floating-point audio |
| FLAC · 48 kHz / 24-bit | Lossless compression, usually smaller than WAV |
| MP3 · 320 kb/s | Convenient sharing with lossy compression |

Increasing the bit depth does not recreate information missing from the source. A 32-bit float export still has APERIO's Level and peak ceiling applied. It is not an unlimited-headroom recording of the original session. Internal processing uses 48 kHz.

## LUFS and dBTP answer different questions

LUFS describes overall perceived loudness. More negative values are quieter. Level defaults to −14 LUFS and can be changed from −18 to −8 LUFS.

dBTP describes reconstructed signal peaks, including peaks between stored samples. APERIO targets a ceiling of **−1 dBTP**, and checks the encoded output, including MP3. This leaves room for later conversions. A result below the ceiling is normal.

The requested LUFS target is not guaranteed. If it would require excessive peak reduction, APERIO can export more quietly to preserve dynamics. Its indicative ceiling is an estimate, not a promise about the processed track. Review the final measurements and any warning.

## Listening is separate

Original/Processed comparison has its own automatic listening-level compensation. Level changes the output target, not the monitor volume. Mono listening does not force a mono export.

An optional measurements file can be saved beside the audio. Compatible text tags are retained, but artwork and ReplayGain are not copied. Canceling an export removes its incomplete temporary output.

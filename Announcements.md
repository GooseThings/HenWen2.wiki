# Announcements

**Manager → Announcements** (Admin and above).

Schedule audio to play on a node. The audio can be an uploaded file (mp3, wav, ogg, flac, m4a) or typed text spoken by a text-to-speech voice. Either way, `ffmpeg` converts it to 8 kHz mono µ-law.

Each announcement has:
- **A time window** and **repeat interval.**
- **An idle-settle period:** it waits for the node to be quiet before playing.
- **A playback mode:** local only, or all links. See [[Node ID#playback-mode]] for what the two modes reach. While the [[DMR Bridge]] is linked, all links plays as local only.

## Text-to-speech

Choose **Type Text** instead of **Upload File**, pick a voice, and type the message (up to 800 characters).

- **Voices:** each voice is downloaded once before first use, about 60-115 MB each, from the [Piper voices](https://huggingface.co/rhasspy/piper-voices) project. The picker shows which voices are already on the box.
- **Preview** plays the message on the node before you save it.
- **Editing the text** re-creates the audio in place.

Severe weather alerts create their own text-to-speech announcements automatically. See [[Weather Alerts]].

# scribe
A speech transcription tool

Scribe is a browser-based speech transcription tool for creating time-aligned CLAN-compliant CHAT transcripts from uploaded audio files. It is intended for researchers, clinicians, and educators who require a lightweight, portable solution for transcribing and annotating spoken language samples with utterance-level timing information. The tool runs as a single HTML file and requires no installation, server infrastructure, or internet connection during use. All audio processing and file export are performed locally within the browser; no participant data is transmitted to any external system at any point.
 
Scribe was developed as a companion tool to Elicit, and is designed to work with WAV audio files exported from Elicit. It can also be used with any audio recording in WAV format. On export, Scribe produces a CLAN-compatible CHAT file with `•onset_offset•` bullet annotations on each utterance tier, enabling direct playback synchronisation in CLAN and submission to cross-linguistic databases that require time-aligned transcripts.
 
---
 
## System requirements
 
A standards-compliant browser with support for the Web Audio API (Chrome or Edge version 90 or later is recommended; Firefox and Safari are also supported). The file must be opened as a local file or served over HTTPS.
 
---
 
## Procedure
 
**Session details (Button 1).** Before transcription, session metadata is entered via the Session Details panel. Fields include: session ID, corpus name, participant ID, age, L1, elicitor ID, and stimulus set. A session ID is generated automatically in the format SES-{timestamp}-{random} and may be edited by the researcher. All metadata fields are optional but are recommended for research use, as they populate the CHAT header on export.
 
**Load audio (Button 2).** A WAV audio file is loaded from the local file system. The waveform is drawn automatically on loading. Clicking anywhere on the waveform seeks playback to that position.
 
**Playback.** The Play button (or spacebar) initiates playback from the current position. The Stop button returns to the start. The playhead tracks the current position in real time against the waveform.
 
**Marking utterances.** Pressing the Mark onset button (or Enter) at the moment an utterance begins sets the onset timestamp and creates a new utterance row automatically. The button relabels to Mark offset and turns purple. Pressing again at the end of the utterance sets the offset. The transcript input for that row is focused immediately after offset is marked, allowing the researcher to type the transcription without moving away from the keyboard. Enter may also be pressed from within the transcript input to mark the next utterance boundary, enabling continuous transcription without mouse interaction.
 
**Transcript entry.** Each utterance row contains a speaker code field (free text, defaults to the previous row's speaker, auto-uppercased), a transcript text field, and editable onset and offset fields in milliseconds. Timestamps set by marking may be fine-corrected by typing directly into the onset and offset fields. Rows may be reordered using the ▲ and ▼ controls.
 
**Playback of individual segments.** The ▶ button on any fully timestamped row plays just that utterance's audio segment, enabling quality checking of individual alignments.
 
**Export.** The Export .cha button exports a CLAN-compatible CHAT file. Utterances are sorted by onset time before export regardless of the order in which they were created. The autosave state is cleared following a successful export.
 
---
 
## Output
 
One file is exported per session.
 
**CHAT transcript file** (`{ParticipantID}.cha`). A transcript file in CLAN CHAT format pre-populated with `@Languages`, `@Corpus`, `@Participants`, `@ID` lines for both the child participant (CHI) and the investigator (INV), `@Media`, `@Date`, and `@Situation`. Each utterance tier is formatted as:
 
```
*CHI:   the monkey gave the fruit to the crocodile . •8250_12400•
```
 
The numbers in the bullet annotation are onset and offset in milliseconds. Utterances without timestamps are exported without bullet annotations. The file is ready to open in CLAN for playback-synchronised analysis and language sample scoring.
 
---
 
## Utterance counter
 
The add bar displays a running count of total utterances and the number with complete timestamp pairs (e.g. `12 utterances — 8 aligned`). A `✓ 50+` marker appears when the sample reaches 50 utterances, consistent with the SUGAR language sample analysis protocol.
 
---
 
## Autosave and session restore
 
Scribe saves session metadata and utterance data to the browser's localStorage after every change. If the browser tab is closed accidentally, the data is recoverable on next load via a restore prompt. As audio files cannot be stored in localStorage, the researcher is prompted to reload the audio file after restoring a session. Autosave is cleared following a successful export.
 
---
 
## Data handling and privacy
 
Scribe does not transmit data. All audio processing and export are performed locally within the browser on the researcher's device. The tool does not retain audio between sessions. Utterance text and timestamps are stored temporarily in localStorage for crash recovery only and are cleared after export.
 
Researchers are responsible for obtaining appropriate ethical approval and informed consent from participants or their guardians prior to use.
 
---
 
## Relationship to Elicit
 
Scribe is designed as the second step in a two-tool pipeline:
 
1. **Elicit** — elicit and record spoken language samples using pictorial stimuli; export WAV audio files and a partially-populated CHAT header.
2. **Scribe** — load the exported WAV, mark utterance boundaries, enter the transcript, and export a time-aligned CHAT file with CLAN bullet annotations.
 
Together, the two tools provide a complete browser-based workflow from elicitation to time-aligned transcript, with no installation, no server, and no data transmission.
 
---
 
## Citation
 
Prithiviraj, P. (2026). *Scribe: A speech transcription tool* (Version 1.0) [Computer software]. https://priyaprithiviraj.github.io/scribe
 
---
 
## License
 
MIT License © 2026 Priya Prithiviraj. See `LICENSE` for full terms.

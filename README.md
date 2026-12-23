# Pitch Craft — Offline Vocal Pitch Correction Software & Melodyne Alternative

<div align="center">

<h3>Edit individual vocal notes, tame drift, sculpt vibrato and formants, and stack diatonic harmonies — 100% offline on Windows, macOS, and Linux with zero iLok or cloud upload.</h3>

![Community Edition — Free / No Account](https://img.shields.io/badge/Community%20Edition-Free%20%E2%80%A2%20No%20Account-10b981?style=for-the-badge)
![Local SwiftF0 Pitch Engine — Offline](https://img.shields.io/badge/Engine-Local%20SwiftF0%20%E2%80%A2%20Offline-8b5cf6?style=for-the-badge)
![Note Blobs + Vibrato + Formants](https://img.shields.io/badge/Editing-Notes%20%2B%20Vibrato%20%2B%20Formants-2563eb?style=for-the-badge)
![Scale Lock + Diatonic Harmonies](https://img.shields.io/badge/Pitch-Scale%20Lock%20%2B%20Harmonies-d97706?style=for-the-badge)
![24-Bit WAV / FLAC / MIDI Export](https://img.shields.io/badge/Export-24--Bit%20WAV%20%2F%20FLAC%20%2F%20MIDI-0f766e?style=for-the-badge)
![Zero iLok — Zero Cloud Upload](https://img.shields.io/badge/Privacy-Zero%20iLok%20%E2%80%A2%20Zero%20Cloud-475569?style=for-the-badge)

[![Community Edition: Free](https://img.shields.io/badge/Community_Edition-Free-16a34a?style=for-the-badge)](https://hannes-software.com/pitch-craft/download/) [![Linux](https://img.shields.io/badge/Linux-Desktop-f59e0b?style=flat-square&logo=linux)](https://hannes-software.com/pitch-craft/download/) [![Windows](https://img.shields.io/badge/Windows-Desktop-2563eb?style=flat-square&logo=windows)](https://hannes-software.com/pitch-craft/download/) [![macOS](https://img.shields.io/badge/macOS-Desktop-64748b?style=flat-square&logo=apple)](https://hannes-software.com/pitch-craft/download/)

**[Download Community Edition](https://hannes-software.com/pitch-craft/download/)** · [Watch demo](https://hannes-software.com/watch/pitch-craft/) · **[Hear 28-Cent Vocal Demo](https://hannes-software.com/pitch-craft/#media-samples)** · **[Test Mic Pitch Online](https://hannes-software.com/tools/vocal-pitch-monitor/)**

[Why Pitch Craft](#why-pitch-craft) · [Comparison](#how-pitch-craft-compares) · [Pipeline](#local-vocal-pitch-pipeline) · [Tuning Playbook](#transparent-vocal-tuning-playbook) · [Harmonies + Export](#harmonies-guides-and-daw-export) · [Editions](#community-edition-vs-optional-licensed-scope) · [Downloads](#downloads) · [FAQ](#frequently-asked-questions)

![Pitch Craft dark workbench displaying the Starlight Vocal Take waveform, SwiftF0 pitch blobs with a selected E4 note at minus 32 cents, Global Tuning knobs, Selected Note controls, Quick Harmony Stacks, and the Gain expression lane.](https://images.hannes-software.com/assets/pitch-craft/screenshots/pitch-workbench-dark-01-17709e89d2.webp)

<sub><strong>Pitch Craft</strong> dark workbench on <em>Starlight Vocal Take</em> — local <strong>SwiftF0</strong> pitch tracing displays the live pitch contour inside each vocal note blob, with <strong>Scale Lock</strong> in <code>G Major</code>, eight <strong>Global Tuning</strong> controls, per-note <code>1¢</code>/<code>10¢</code> nudges, <strong>Quick Harmony Stacks</strong>, and the <strong>Expression Lane</strong> below.</sub>

</div>

---

> [!TIP]
> **Fix one off-pitch note in 10 seconds:** Open a dry vocal stem via **File → Open Vocal Audio…** (or click **Record**), loop the phrase with **one note on each side**, select the drifted blob, and nudge its center with the **1¢** and **10¢** buttons in **Selected Note**. Flip between **Original** and **Edited** while the loop runs to confirm the natural approach into the syllable stays intact — or **[hear a real 28-cent E4 vocal correction right now](https://hannes-software.com/pitch-craft/#media-samples)**.

---

## Why Pitch Craft?

Singers, songwriters, and home-studio engineers searching for **vocal pitch correction software** or a practical **Melodyne alternative** usually hit three frustrating walls: flagship note-blob editors locked behind steep commercial tiers and hardware iLok/cloud activation with no native Linux build, real-time auto-tuners that flatten subtle vibrato and expressive slides into plastic robotic phrasing, or browser-based vocal processors that force unreleased stems onto remote servers.

**Pitch Craft** gives you precision note-by-note **vocal pitch correction** directly on your own computer:

- **Local SwiftF0 pitch analysis — zero cloud upload:** Open `WAV`, `FLAC`, `AIFF`, `MP3`, or `OGG` stems — or record straight from your microphone — and trace individual vocal notes locally on CPU with bundled ONNX Runtime. Your dry vocals never leave your drive.
- **Note-by-note pitch blobs that respect human phrasing:** See the singer's real pitch contour inside every waveform blob. Drag vertically (hold `Shift` for fine adjustment), micro-tune in `1¢` or `10¢` steps, **Split** two-pitch slides cleanly, or **Glue** breathy vowel fragments without flattening the surrounding line.
- **Separate pitch center, drift, vibrato, and formants:** Fix a sustained vowel that sags at the tail using **Drift Fix** while keeping **Vibrato Keep** at `100%`, and reshape vowel brightness per syllable via the **Expression Lane** (`Gain`, `Formant`, `Vibrato`, `Drift`, `Fine ¢`).
- **Native Windows, macOS, and Linux support (no iLok, no Electron):** Built in native Rust + `egui` with crisp dark and light themes, **10 desktop UI languages**, and a genuine **Melodyne Linux alternative** shipped as a portable x64 AppImage alongside signed macOS Universal and Windows x64 installers.
- **Try the complete note editor free in Community Edition:** Record, analyze, tune pitch, sculpt vibrato and formants, lock scales, and audition looped **Original / Edited** comparisons free with no account. Optional licensing adds `.pitchcraft` project saving, harmony stacks, guide alignment, and `24-bit WAV` / `FLAC` / `MIDI` / stem export.

---

## How Pitch Craft Compares

Choosing between a note-blob offline pitch editor, a real-time DAW vocal tuner, and stock DAW pitch utilities comes down to how much control you want over individual notes, operating system support, and licensing overhead:

| Tool | Note Blobs | Vibrato + Drift | Offline Local | Linux | Free Scope | Licensing |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Pitch Craft** | ✅ SwiftF0 | ✅ Independent | ✅ 100% Local | ✅ AppImage | ✅ Full Edit + A/B | ✅ Zero iLok / Sub |
| **Celemony Melodyne** | ✅ Studio DNA | ✅ Yes | ✅ Local | ❌ Win / Mac | ⚠️ Trial | ⚠️ Tiered / Activation |
| **Antares Auto-Tune Pro** | ⚠️ Top Tier | ✅ Yes | ⚠️ Client | ❌ Win / Mac | ⚠️ Trial | ❌ Sub / CodeMeter |
| **Cockos ReaTune** | ⚠️ Line Draw | ❌ Combined | ✅ Local | ✅ REAPER | ✅ Bundled | ✅ REAPER License |
| **Auburn Sounds Graillon** | ❌ Real-Time | ❌ Pitch Only | ✅ Local | ✅ VST / LV2 | ✅ Real-Time | ⚠️ Commercial Pro |
| **Logic Pro Flex Pitch** | ✅ Built-In | ✅ Yes | ✅ Local | ❌ macOS | ❌ Logic Only | ⚠️ macOS / Logic |

> [!NOTE]
> **Honest scope boundary:** Pitch Craft is a **standalone offline monophonic vocal pitch editor** for lead vocals, spoken/sung lines, and single-voice melodies. It is **not** a polyphonic chord-note editor (like Melodyne DNA on recorded piano/guitar chords) and is **not** a real-time DAW insert plugin for live tracking latency monitoring. Need a real-time DAW vocal chain with VST3/AU hosting, de-essing, opto compression, and live tuning? See **[Vocal Forge](https://hannes-software.com/vocal-forge/)**. Need to separate a vocal stem out of a full stereo mix before tuning? Use **[Session Craft](https://hannes-software.com/session-craft/)**.

[Read the full offline vocal pitch editor comparison on hannes-software.com →](https://hannes-software.com/pitch-craft/help/compare-offline-vocal-pitch-editors/)

---

## Local Vocal Pitch Pipeline

Every analysis, pitch-blob edit, formant synthesis pass, and export stays completely on your local workstation:

```text
+------------------------+
|  Dry Vocal / Mic Take  |
| WAV FLAC AIFF MP3 OGG  |
+-----------+------------+
            |
            v
+------------------------+
|  Local SwiftF0 Engine  |
| 100% Offline, No Cloud |
+-----------+------------+
            |
            v
+------------------------+
|  Pitch Blobs & Curves  |
| 1c/10c | Split | Glue  |
| Scale Lock | Time/Rpl  |
+-----------+------------+
            |
            v
+------------------------+
| Expression & Harmonies |
| Vibrato | Drift | Form |
| +3rd / -3rd / Choir    |
+-----------+------------+
            |
            v
+------------------------+
| A/B Loop or DAW Export |
| 24-bit WAV / FLAC / MID|
+------------------------+
```

---

## Transparent Vocal Tuning Playbook

Great **vocal tuning software** disappears in the final mix. The mistake that produces robotic vocals is applying heavy global correction across every syllable instead of targeting only the specific notes and sustained tails that actually drift.

### 1. Six Factory Presets & Eight Global Tuning Controls

All six factory presets and all eight **Global Tuning** knobs are unlocked in the free **Community Edition**. In **v0.1.5**, you can use your keyboard arrow keys to audition scales and presets while playback keeps running — without nudging your selected note or interrupting the loop.

| Global Control | Range | What It Changes | Practical Starting Point |
| --- | --- | --- | --- |
| **Center** | `0–100%` | Pulls the pitch center of each note toward its target semitone | `0%` for manual spot edits; `45–70%` for light global polish |
| **Retune** | `0–250 ms` | How fast pitch transitions settle onto a new note | `60–120 ms` preserves natural vocal scoops; `0–15 ms` for hard step effect |
| **Drift Fix** | `0–100%` | Straightens slow flat/sharp sag across sustained vowels | Raise per-note first before pushing globally |
| **Natural Flex** | `0–30¢` | Dead-zone window allowing expressive micro-pitch nuance through untouched | `10–18¢` keeps ballads breathing naturally |
| **Vibrato** | `0–200%` | Scales periodic pitch modulation around the note center (`100%` = unchanged) | Leave at `100%` for natural leads; `65–85%` to tame overly wide vibrato |
| **Formant** | `-12` to `+12 st` | Shifts vocal tract resonance brighter or darker at the same pitch | `0.0 st` on leads; subtle `±0.5` to `±1.5 st` to separate harmony doubles |
| **Humanize** | `0–100%` | Introduces natural micro-variation across repeated notes | `20–40%` when running tighter **Center** settings |
| **Leveling** | `0–100%` | Evens out volume swings between quiet and loud sung phrases | Try the **Leveling Only** preset when pitch is right but words drop in the mix |

**Built-in starting presets:** **Clean (No Tuning)** (spot-fix only), **Natural Vocal** (gentle singer-songwriter transparency), **Pop Balanced** (polished modern lead), **Tight Studio** (focused chorus hook), **Hard Tune** (deliberate stepped electronic pitch effect), and **Leveling Only** (dynamics without pitch movement).

### 2. Four Proven Spot-Tuning Recipes

| Vocal Problem | Exact Workflow in Pitch Craft | What to Listen For on A/B Loop |
| --- | --- | --- |
| **One sharp or flat note in an otherwise great take** | Keep **Clean (No Tuning)** active; loop the phrase with 1 note on each side; select only the problem blob and tap **-10¢** / **-1¢** (or **+10¢** / **+1¢**) until centered. | Toggle **Original** vs **Edited**: the slide into the note and exit consonant should feel identical, with only the pitch center settled. |
| **Long held vowel starts in tune, then sags flat at the tail** | Select the sustained note; keep **Vibrato Keep** at `100%`; raise per-note **Drift Fix** incrementally until the tail stops sinking. | Listen to the final half-second of the vowel against the next word — pitch stays anchored while natural shimmer stays alive. |
| **Two-note scoop or melisma detected as a single blob** | Zoom in until the white F0 curve is clear; click **Split** right where the voice arrives on the second pitch; tune only the landing blob. | Preserves the expressive approach slide without turning a grace note into a robotic jump. |
| **Breathy syllable splits into tiny jittery fragments** | Highlight the adjacent broken fragments and click **Glue** before touching pitch; then tighten timing with **Time** (enable **Ripple** if trailing words should move with the edit). | Eliminates glitches across soft consonants and keeps timing locked to the track grid. |

### 3. Scale Lock, Light Theme & Expression Lane

Confirm the automatically detected key in the status bar against your backing track, turn on **Scale Lock**, and pick your tonic and scale (**Major**, **Minor**, **Blues**, **Minor Pentatonic**, and more). Clicking **Snap** pulls selected blobs toward scale degrees, while vertical drags follow the locked scale. For expressive borrowed tones or blue notes outside the key, switch to **Chromatic** or toggle **Scale Lock** off for that single note.

![Pitch Craft in the Studio Ivory light theme showing Scale Lock in G Major, the selected E4 note inspector, Global Tuning knobs, and the Expression Lane below the pitch canvas.](https://images.hannes-software.com/assets/pitch-craft/screenshots/pitch-workbench-light-01-8b05da9218.webp)

<sub><strong>Studio Ivory</strong> light theme — inspect note pitch offset, <strong>Note Gain</strong> (<code>-24</code> to <code>+12 dB</code>), <strong>Formant</strong>, <strong>Vibrato Keep</strong>, and <strong>Drift Fix</strong> in <strong>Selected Note</strong>, or switch tabs in the bottom <strong>Expression Lane</strong> (<code>Gain</code>, <code>Formant</code>, <code>Vibrato</code>, <code>Drift</code>, <code>Fine ¢</code>) to spot-fix a single loud word or dark vowel.</sub>

[Read the Vocal Pitch Blob Editing & Scale Lock Guide →](https://hannes-software.com/pitch-craft/help/vocal-pitch-blob-editing-and-scale-lock/) · [Read the Vibrato, Formant & Expression Lane Guide →](https://hannes-software.com/pitch-craft/help/vibrato-formant-and-expression-lane-sculpting/)

---

## Harmonies, Guides and DAW Export

### Direct Recording, MIDI/Vocal Guides & Multi-Voice Harmonies

Click **Record** to capture a dry vocal take straight into Pitch Craft — SwiftF0 traces the performance locally the moment you click **Stop**. With optional licensing (**Professional** or **Team**), you can also load a reference melody via **MIDI Guide…** or a reference lead via **Vocal Guide…** to check slides and phrasing against your arrangement, then layer instant backing vocals in **Quick Harmony Stacks**:

- **`+3rd Above` & `-3rd Below`:** Diatonic third harmonies locked to your active song scale. Start with one voice, solo it against the lead across chord changes, and nudge its **Formant** slightly so it never sounds like a chipmunk clone.
- **`Warm Double` & `Wide Choir`:** Thick unison doubling or wide stereo chorus layering with independent per-voice **Gain**, **Pan**, and **Formant** controls.
- **Built-in Vocal FX hosting:** Standalone Pitch Craft hosts installed **[Vocal Forge](https://hannes-software.com/vocal-forge/)** presets directly so you can audition compression, de-essing, and room space while tuning (free Vocal Forge presets work out of the box; licensed Vocal Forge modules require their own license).

![Pitch Craft recording a live vocal take with the red Stop Rec timer active alongside the Quick Harmony Stacks buttons for plus 3rd Above, minus 3rd Below, Warm Double, and Wide Choir.](https://images.hannes-software.com/assets/pitch-craft/screenshots/pitch-recording-harmony-01-d54e209cbe.webp)

<sub>Direct microphone capture (red <strong>Stop Rec</strong> counter) paired with <strong>Quick Harmony Stacks</strong> — record and tune your lead in <strong>Community Edition</strong>, then stack diatonic harmonies and save <code>.pitchcraft</code> sessions with optional licensing.</sub>

[Read the Multi-Voice Harmony Stacks & Guide Alignment Guide →](https://hannes-software.com/pitch-craft/help/multi-voice-harmony-stacks-and-vocal-forge-fx/)

### Clean DAW Round-Trip & Lossless 24-Bit Export

When your lead and harmonies sound tight on the A/B loop, open **File → Export Audio…** (or **File → Export MIDI…**) in **Professional** or **Team** to drop sample-aligned tracks straight back into REAPER, Ableton Live, Logic Pro, FL Studio, Cubase, Bitwig, or Ardour:

| Export Option | Best Use Case | Technical Details |
| --- | --- | --- |
| **WAV · PCM 24** | Standard DAW vocal stems & mixing handoff | Lossless `24-bit` PCM (`Project rate` or `44.1 / 48 / 88.2 / 96 / 192 kHz`) + optional **TPDF Dither** |
| **WAV · 32-Bit Float** | Maximum headroom before heavy DAW chain processing | Floating-point PCM keeps exact unclipped levels (**TPDF Dither** automatically off) |
| **WAV · PCM 16** | Player delivery specs requesting 16-bit audio | Integer PCM with optional **TPDF Dither** |
| **FLAC (16-Bit / 24-Bit)** | Compact lossless vocal archives & collaboration | Lossless compression with optional **TPDF Dither** |
| **Lead and harmony stems** | Full mixing control over lead vs backing vocals | Writes separate aligned audio files for lead and each harmony so you can pan and send longer reverb to harmonies alone |
| **Full mix with vocal effects** | Instant stereo reference bounce | In **v0.1.5**, automatically lowers both stereo channels together if integer `16-`/`24-bit` output would clip (stems, selected ranges, and float WAV retain exact levels) |
| **Standard MIDI (`.mid`)** | Doubling the sung melody on a synth, strings, or vocoder | Exports the traced melody notes; pair with the WAV/FLAC audio stem on a parallel DAW track |

![Pitch Craft Export Vocal Audio dialog with Full mix with vocal effects selected, WAV PCM 24 format, Project rate 44.1 kHz, and TPDF Dither toggle.](https://images.hannes-software.com/assets/pitch-craft/screenshots/pitch-export-modal-01-e1dfe3e08d.webp)

<sub><strong>Export Vocal Audio</strong> — select <strong>Lead Vocal Only</strong>, <strong>Lead and harmony stems</strong>, or <strong>Full mix with vocal effects</strong>, choose <code>16-bit</code> / <code>24-bit</code> / <code>32-bit float WAV</code> or <code>FLAC</code>, match your DAW sample rate, and enable <strong>TPDF Dither</strong> for integer exports.</sub>

[Read the 24-Bit WAV, FLAC, MIDI & Harmony Stems Export Guide →](https://hannes-software.com/pitch-craft/help/export-24bit-wav-flac-midi-and-harmony-stems/)

---

## Community Edition vs Optional Licensed Scope

**Pitch Craft Community Edition is free to download and use** with no account and no time limit, letting you test real vocal pitch correction on your own recordings before ever deciding whether you need saving or export:

| Capability | Free Community Edition | Pro / Team |
| --- | :---: | :---: |
| Windows, macOS (Universal) & Linux (AppImage) editor | ✅ Included | ✅ Included |
| Local **SwiftF0** pitch detection & direct mic recording | ✅ Included | ✅ Included |
| Audio import (`WAV`, `FLAC`, `AIFF`, `MP3`, `OGG`) | ✅ Included | ✅ Included |
| Pitch blobs, `1¢`/`10¢`/st nudges, `Split`, `Glue`, `Time` & `Ripple` | ✅ Included | ✅ Included |
| All 6 factory presets, 8 Global Tuning controls & Expression Lane | ✅ Included | ✅ Included |
| **Scale Lock**, key detection & looped **Original / Edited** A/B | ✅ Included | ✅ Included |
| Hosted free **[Vocal Forge](https://hannes-software.com/vocal-forge/)** presets in standalone mode | ✅ Included | ✅ Included |
| `.pitchcraft` project saving & custom tuning presets | — | ✅ Included |
| **Quick Harmony Stacks** & **MIDI / Vocal Guide** alignment | — | ✅ Included |
| `16-/24-bit` / `32-bit float WAV`, `FLAC`, stems & `MIDI` export | — | ✅ Included |
| Device seats (Pro: 1 seat · Team: 3 seats; also Microsoft Store) | Unlimited | 1 or 3 seats |

[Compare desktop licensing details on hannes-software.com →](https://hannes-software.com/pitch-craft/license/)

---

<div id="downloads"></div>

## Download Pitch Craft 0.1.7

Pitch Craft Community Edition is free to download and use.

- **Linux x64 (AppImage)** [pitch-craft-0.1.7-linux-x64.AppImage](https://github.com/hannes-wan/pitch-craft-official/releases/download/v0.1.7/pitch-craft-0.1.7-linux-x64.AppImage) · 47.2 MiB
- **macOS universal** [pitch-craft-0.1.7-macos-universal.dmg](https://github.com/hannes-wan/pitch-craft-official/releases/download/v0.1.7/pitch-craft-0.1.7-macos-universal.dmg) · 79.5 MiB
- **Windows x64** [pitch-craft-0.1.7-windows-x64-setup.exe](https://github.com/hannes-wan/pitch-craft-official/releases/download/v0.1.7/pitch-craft-0.1.7-windows-x64-setup.exe) · 60.8 MiB

[SHA-256 checksums](SHA256SUMS) · [Installation help](https://hannes-software.com/pitch-craft/download/)

<details>
<summary><strong>Platform Installation Notes & SHA-256 Checksum Verification (Click to Expand)</strong></summary>

<br>

Every official release publishes a verified [`SHA256SUMS`](SHA256SUMS) manifest so you can confirm file integrity before installing:

- **Windows (`x64` `.exe`):** Direct NSIS installer (`Windows 10` / `11`; also on Microsoft Store) with bundled static-CRT ONNX Runtime so SwiftF0 runs with no extra Visual C++ install. Verify in PowerShell:
  `Get-FileHash .\pitch-craft-*-windows-x64-setup.exe -Algorithm SHA256`
- **macOS (`Universal` `.dmg` — Apple Silicon & Intel):** Developer ID signed, notarized, and stapled (`macOS 13.0+`). Drag **Pitch Craft** to **Applications** and verify in Terminal:
  `shasum -a 256 -c SHA256SUMS --ignore-missing`
- **Linux (`x64` `.AppImage`):** Portable bundle (`glibc 2.35+`, PipeWire / PulseAudio / ALSA). Verify and launch:
  `sha256sum -c SHA256SUMS --ignore-missing && chmod +x pitch-craft-*.AppImage && ./pitch-craft-*.AppImage` (add `--appimage-extract-and-run` if FUSE 2 is absent).

</details>

---

## Troubleshooting & Under the Hood

<details>
<summary><strong>Troubleshooting Matrix — Pitch Detection, Natural Sound, Recording & Export (Click to Expand)</strong></summary>

<br>

| Symptom | What to Check First | Exact Fix |
| --- | --- | --- |
| **Tuned vocal sounds flat or robotic** | Global **Center**, **Retune**, and **Vibrato Keep** | Reset to **Clean (No Tuning)** or **Natural Vocal**, raise **Retune** (`60–120 ms`), keep **Vibrato Keep** near `100%`, and spot-edit only off-pitch notes instead of slamming **Center** to `100%`. |
| **Two sung pitches merge into one blob** | Pitch curve contour inside the syllable | Zoom in until the white F0 curve shows the pitch step, click **Split** right where the second note starts, and tune only the target landing pitch. |
| **A breathy word breaks into tiny note fragments** | Detected note boundaries | Select the broken fragments and click **Glue** before moving pitch so the formant synthesizer treats the syllable smoothly. |
| **Harmony voices double up consonants noticeably** | Separate harmony stem alignment & gain | Export **Lead and harmony stems**, lower harmony levels slightly behind the lead, and nudge formant/EQ on backing tracks in your DAW. |
| **Microphone records nothing or audio output is silent** | OS input permissions & audio device selector | Confirm microphone access is granted in OS privacy settings (macOS *Privacy & Security → Microphone*, Windows *Sound Settings*) and pick your active interface in Pitch Craft audio settings. |
| **Full-mix integer WAV export reports gain reduction** | Peak headroom on `16-bit` / `24-bit` full mix | Version `0.1.5` protects `16-`/`24-bit` full-mix renders from digital clipping by lowering both stereo channels together. Switch to **32-bit float WAV** or **Lead and harmony stems** when you want exact unscaled track levels. |

</details>

<details>
<summary><strong>Architecture, Local Privacy & Audio Engine Details (Click to Expand)</strong></summary>

<br>

- **Native Rust + `egui` desktop app:** Zero Electron, zero Chromium WebView, crisp HiDPI scaling, dark and **Studio Ivory** light themes, and **10 built-in UI languages**.
- **Local SwiftF0 + period-aware formant synthesis:** Pitch tracing runs completely offline via local SwiftF0 (with bundled static-CRT ONNX Runtime on Windows), paired with period-aware SIMD formant synthesis to preserve vocal tone when shifting pitch or building harmonies.
- **Non-destructive workflow:** Your original vocal recording is never overwritten; edits render on demand during A/B playback or export.
- **Privacy-first operation:** Audio files, microphone takes, and edits stay strictly on your local computer with zero telemetry upload. **Community Edition** requires no account or internet connection after download; website-activated **Professional** and **Team** keys activate online and work offline between periodic license checks.

</details>

---

## Frequently Asked Questions

<details open>
<summary><strong>1. Is Pitch Craft a free Melodyne alternative for vocal pitch correction?</strong></summary>

<br>

Yes — **Pitch Craft Community Edition is free to download and use** across Windows, macOS, and Linux with no account or trial countdown. You can analyze vocal stems offline with local **SwiftF0**, drag individual pitch blobs, micro-tune in `1¢` and `10¢` increments, sculpt vibrato, pitch drift, and formants, lock scales, and compare **Original** vs **Edited** in a loop. Optional licensing (**Professional** or **Team**) adds `.pitchcraft` project saving, multi-voice harmony stacks, MIDI/Vocal guide alignment, and `24-bit WAV` / `FLAC` / `MIDI` / stem export.

</details>

<details open>
<summary><strong>2. How does Pitch Craft compare to Celemony Melodyne and Antares Auto-Tune?</strong></summary>

<br>

**Antares Auto-Tune** is centered around real-time live pitch correction inside a DAW (with graphical note editing reserved for higher tiers and subscription/CodeMeter licensing), while **Celemony Melodyne** excels at studio graphical editing (including polyphonic DNA chord editing on Windows and macOS) with tiered licensing and no native Linux build. **Pitch Craft** focuses on fast, offline monophonic note-blob editing across **Windows, macOS, and Linux** with zero iLok, zero subscription, and full free editing/auditioning in Community Edition. If you need a real-time DAW vocal rack and plugin, see **[Vocal Forge](https://hannes-software.com/vocal-forge/)**.

</details>

<details open>
<summary><strong>3. Is Pitch Craft a native Melodyne Linux alternative?</strong></summary>

<br>

Yes. Pitch Craft ships an official native **Linux x64 AppImage** alongside Windows x64 and macOS Universal builds, giving Linux producers in REAPER, Ardour, Bitwig Studio, and LMMS a native graphical note-blob **vocal pitch correction software** workflow without Wine bridges or Windows VST wrappers.

</details>

<details>
<summary><strong>4. Is Pitch Craft a VST3/AU DAW plugin or a standalone desktop editor?</strong></summary>

<br>

Pitch Craft is a **standalone desktop vocal editor**. Export or bounce your dry vocal stem from any DAW (`WAV`, `FLAC`, `AIFF`, `MP3`, or `OGG`), tune notes and build harmonies cleanly offline in Pitch Craft, and export sample-aligned `24-bit` or `32-bit float WAV` / `FLAC` stems (or `MIDI`) straight back onto your DAW tracks. For a real-time VST3/AU vocal processing chain inside your DAW, use **[Vocal Forge](https://hannes-software.com/vocal-forge/)**.

</details>

<details>
<summary><strong>5. How do I tune an off-pitch note without ruining natural vibrato or vocal slides?</strong></summary>

<br>

Leave **Global Tuning** on **Clean (No Tuning)** or **Natural Vocal**, loop the phrase including one note before and after the problem word, select only the drifted blob, and nudge pitch with **1¢** / **10¢** controls. If a held vowel sags toward the end, keep **Vibrato Keep** at `100%` and raise **Drift Fix** instead of flattening vibrato. [Listen to the 28-cent single-note correction example](https://hannes-software.com/pitch-craft/#media-samples) to hear how the singer's natural approach slide stays intact.

</details>

<details>
<summary><strong>6. Does Pitch Craft upload my vocal recordings to the cloud?</strong></summary>

<br>

No. **SwiftF0** pitch detection, graphical editing, formant synthesis, harmony rendering, and audio/MIDI exports run 100% locally on your computer. Your vocal tracks are never transmitted to remote servers.

</details>

<details>
<summary><strong>7. Which audio and export file formats are supported?</strong></summary>

<br>

You can import `WAV`, `FLAC`, `AIFF`, `MP3`, and `OGG`, or record directly from your microphone inside Pitch Craft. With **Professional** or **Team**, you can export `16-bit`, `24-bit`, and `32-bit float WAV`, `16-bit` and `24-bit FLAC` (at project sample rate or `44.1 / 48 / 88.2 / 96 / 192 kHz` with optional **TPDF Dither**), separated lead and harmony audio stems, and Standard `MIDI` (`.mid`) melody files.

</details>

<details>
<summary><strong>8. Do I need Vocal Forge to tune vocals in Pitch Craft?</strong></summary>

<br>

No. Pitch Craft handles all pitch detection, note editing, vibrato/drift/formant sculpting, and harmony generation on its own. If you also install **[Vocal Forge](https://hannes-software.com/vocal-forge/)**, standalone Pitch Craft can host Vocal Forge presets directly so you can hear de-essing, compression, and space while tuning (free Vocal Forge presets work immediately; licensed Vocal Forge modules require their own license).

</details>

<details>
<summary><strong>9. Can Pitch Craft edit individual notes inside a recorded guitar or piano chord?</strong></summary>

<br>

No — Pitch Craft is purpose-built for **monophonic solo vocals** and single-voice melodies. If you need to separate a vocal out of a mixed backing track first, split the song offline with **[Session Craft](https://hannes-software.com/session-craft/)**, then open the dry vocal stem in Pitch Craft.

</details>

<details>
<summary><strong>10. Can I align a vocal take to a melody track from my DAW?</strong></summary>

<br>

Yes. With **Professional** or **Team**, export your synth or guide melody from your DAW as a `.mid` file and load it via **MIDI Guide…** (or load a reference lead via **Vocal Guide…**). Pitch Craft overlays the guide against the singer's traced F0 contour so you can inspect pitch targets and timing transitions accurately.

</details>

<details>
<summary><strong>11. Does Pitch Craft require a subscription or an iLok USB dongle?</strong></summary>

<br>

No. **Community Edition** is completely free with no account. Optional **Professional** (1 computer) and **Team** (3 computers) website licenses have no recurring subscription and require zero iLok hardware or third-party DRM daemons — activate your key online, and work offline between periodic license checks.

</details>

<details>
<summary><strong>12. Are there free browser tools for checking vocal pitch or recording quick takes first?</strong></summary>

<br>

Yes — Hannes Software runs zero-login, ad-free web utilities right alongside Pitch Craft: check live singing intonation in your browser with **[Vocal Pitch Monitor](https://hannes-software.com/tools/vocal-pitch-monitor/)**, capture quick ideas with **[Voice Recorder](https://hannes-software.com/tools/voice-recorder/)**, check note frequencies on the **[Note Frequency Chart](https://hannes-software.com/tools/note-frequency-chart/)**, or test pitch/tempo shifts with **[Audio Speed & Pitch Changer](https://hannes-software.com/tools/audio-speed-pitch-changer/)**.

</details>

---

## Explore More Offline Music Apps & Free Web Tools

Every app in the Hannes Software suite runs **100% locally** on Windows, macOS, and Linux with zero subscription lock-in:

| Tool | What It Does | Link |
| --- | --- | --- |
| **Vocal Forge** | Real-time vocal chain & VST3/AU plugin (EQ, de-esser, opto comp, Pitch Tune) | [hannes-software.com/vocal-forge/](https://hannes-software.com/vocal-forge/) |
| **Session Craft** | Local 6-stem audio splitter, speed/pitch slowdowner & A-B looper | [hannes-software.com/session-craft/](https://hannes-software.com/session-craft/) |
| **Key Weave** | Chord-driven piano accompaniment plugin (VST3, AU & standalone) | [hannes-software.com/key-weave/](https://hannes-software.com/key-weave/) |
| **Guitar Weave** | Chord-driven rhythm guitar strumming plugin (VST3, AU & standalone) | [hannes-software.com/guitar-weave/](https://hannes-software.com/guitar-weave/) |
| **Keys Forge** | Offline AI piano audio-to-sheet-music & MIDI transcription | [hannes-software.com/keys-forge/](https://hannes-software.com/keys-forge/) |
| **Free Browser Vocal Tools** | [Vocal Pitch Monitor](https://hannes-software.com/tools/vocal-pitch-monitor/) · [Voice Recorder](https://hannes-software.com/tools/voice-recorder/) · [Chromatic Tuner](https://hannes-software.com/tools/chromatic-tuner/) · [Note Frequency Chart](https://hannes-software.com/tools/note-frequency-chart/) · [Audio Speed & Pitch Changer](https://hannes-software.com/tools/audio-speed-pitch-changer/) · [Audio to MIDI](https://hannes-software.com/tools/audio-to-midi/) | [All Web Tools](https://hannes-software.com/tools/) |

---

## System requirements

- **Windows:** Windows 10 or Windows 11 on x64.
- **Linux:** a mainstream x64 distribution with glibc 2.35 or newer, such as Ubuntu 22.04+, Debian 12+, Fedora, or openSUSE. New releases ship as AppImage.
- **macOS:** a current 64-bit macOS release.

## Community, Support & Legal

[Pitch Craft help](https://hannes-software.com/pitch-craft/help/) · [Report a bug](https://github.com/hannes-wan/pitch-craft-official/issues/new?template=bug_report.yml) · [Private support](mailto:support@hannes-software.com) · [Security reports](SECURITY.md)

Hannes Software publishes Pitch Craft installers here. The [software license](LICENSE.md) covers use and redistribution.

# The Signpost Workshop

## How these tools relate, and how a composition moves through them

The tools on [The Signpost](https://signpost.egs3.dev/) are not fifteen
separate gadgets. They are benches in one workshop, arranged in the order a
piece of music usually needs them: **find a scale, hear it, find its chords,
compose with it, then finish the recording** in Rosegarden, VCV Rack, or
Audacity. Every tool speaks the same language — a scale is a step pattern in
an EDO (equal divisions of the octave), a note is a degree of that scale, and
harmony is built either *intrinsically* (intervals counted in scale degrees,
staying inside the scale) or *standard* (fixed pitch distances in semitones,
EDO steps, or cents). Learn that one idea and every bench makes sense.

You do not have to use them in order, and you do not have to use them all.
Most songs touch four or five. This guide explains what each bench is for,
what it hands to the next one, and three complete workflows from first idea
to finished recording.

## The benches

### Play a scale

- **Explorer 6** (explorer6.egs3.dev) — a tunable QWERTY keyboard for any
  scale. Type a step pattern and EDO, and the four keyboard rows become four
  octaves of that scale. This is where you *meet* a scale: play it, find
  where it wants to resolve, learn its character by ear. It records and
  exports, so a phrase you stumble on is never lost.
- **Chords 7** (chords7.egs3.dev) — everything in Explorer 6, plus a chord
  keyboard: a palette of chords in four rows that you play and record as
  chords, not single notes. Use it when the harmony is the idea and the
  melody will come later.
- **Composer** (composer.egs3.dev) — record a phrase, harmonize it with chord
  shapes and strategies, export MIDI or MusicXML. A fast sketchpad for
  "what does this melody sound like with chords under it?"
- **Stack** (stack.egs3.dev) — the full composing bench. Record a melody,
  stack up to twelve voices by explicit interval-from-the-voice-below, edit
  any chord note by note or range by range, arrange with copy/paste/delete,
  and export a finished song as WAV, MIDI, MusicXML, or a JSON project file.
  Its chord chart explains every chord — root degree, formula, nearest
  standard name — while you work. Most finished songs are made here.

### Work it out

- **Chart** (chart.egs3.dev) — intrinsic and standard intervals side by side
  for your scale. When you are building harmony by hand in a DAW and need to
  know "what is a third in this scale, in cents?", Chart answers it.
- **MOS 2** (mos2.egs3.dev) — moments of symmetry and mode stretching. MOS
  scales are built by stacking one generator interval and folding it into the
  octave; this bench explores those scales and stretches familiar modes into
  new temperaments. A scale-finding bench, upstream of Explorer 6.
- **Modes** (modes.ruidoso.pictures) — a calculator for building unusual
  scales by step pattern: rotations, mirrors, and relatives of a pattern, so
  you can see every mode of a scale before you commit to one.
- **Tempo** (tempo.egs3.dev) — a calculator for scaling recorded tracks:
  when a take needs to be stretched or squeezed to fit another track's
  length or tempo, Tempo does the arithmetic.
- **7-Hole** (7hole.ruidoso.pictures) and **Flute** (flute.egs3.dev) — the
  physical bench. Tone-hole calculators for making a real flute in your
  scale from PVC pipe and a tone box, with hole-size sliders anchored to
  measured corrections. A scale you can hold in your hands teaches your ear
  things a keyboard cannot.

### Hear it in other voices

- **Simple Synth, Sine Synth, Square Synth, Triangle Synth** — one waveform
  each, nothing else. Use them to hear what a scale or interval sounds like
  stripped of decoration: beating, roughness, and consonance are easiest to
  judge on a plain wave.
- **3 to 11** — a synth tuned to the lower equal temperaments, for hearing
  3-EDO through 11-EDO as playable instruments rather than abstractions.

## The three finishing rooms

The Signpost tools compose; these three finish. Each takes over where the
browser benches stop, and each has a distinct job:

- **Rosegarden** is the *score and arrangement* room. Import Stack's MIDI and
  every voice arrives on its own track, ready for real instruments, octave
  shifts, notation, and detailed editing. Choose Rosegarden when the song
  needs orchestration or a printed score. One caution: notation quantization
  is for the printed page — keep your performance MIDI as the master, or the
  rhythm you played will be ironed flat.
- **VCV Rack** is the *modular* room. Load Stack's MIDI into a MIDI player
  module and the song plays through any patch you build — oscillators,
  filters, effects, generative accompaniment. Choose Rack when the song is
  material for synthesis rather than a fixed arrangement. Microtonal pitch
  bends in the MIDI carry the exact pitches through.
- **Audacity** is the *recording* room. Import Stack's WAV stems — one file
  per voice — and mix them like a multitrack recording: levels, panning,
  reverb, layering takes, editing out clicks, and final export to WAV or
  MP3. Choose Audacity when the song is done composing and needs to become a
  recording. Paste Stack's chord summary into the MP3 comment tag so the
  scale and chords travel with the file forever.

## What passes between benches

- **A step pattern** (for example `7-7-5-7-5-7-9` in 47-EDO) is the scale's
  name everywhere. Modes and MOS 2 produce patterns; Explorer 6, Chords 7,
  Composer, and Stack all accept them; the flute calculators turn them into
  hole positions.
- **JSON** is the project file. Stack saves everything — scale, melody,
  recipe, edits, track label — and reloads it exactly. Keep the JSON with
  every song; it is the only file that can reopen the workbench.
- **MIDI** (with pitch bends) carries exact microtonal pitches to Rosegarden
  and VCV Rack. Per-voice MIDI keeps voices on separate tracks.
- **WAV stems** carry finished audio, one voice per file, to Audacity.
- **The chord summary** — key, scale, and each chord once — is text for tags,
  notes, and liner copy. Copy it from Stack before you export anything else.
- **The track label** you set in Stack becomes part of every exported
  filename, so a folder of stems, MIDI, and JSON sorts itself by song.

## Workflow 1: a finished song, browser to MP3

1. **Modes or MOS 2** — find a scale worth an afternoon. Note its pattern.
2. **Explorer 6** — play it until a melody suggests itself. Notice where it
   resolves; that is your home degree.
3. **Stack** — set the scale and bell note, record the melody in takes
   (resume recording builds the song section by section), stack voices in
   thirds, then edit the interesting chords by interval. Arrange with
   copy/paste. Read the chord chart as you go; it is teaching you the scale's
   harmony while you compose.
4. **Stack export** — JSON project, WAV stems, chord summary copied.
5. **Audacity** — import stems, mix, add reverb, trim, export MP3 with the
   chord summary in the comment tag.

Rosegarden and Rack are not needed. This workflow alone makes complete songs.

## Workflow 2: orchestration and score

1. Steps 1–3 as above, but compose in **Stack** with voices you intend as
   instruments — bass voices low, melody clear, harmony in the middle.
2. **Stack export** — per-voice MIDI, plus the JSON as master.
3. **Rosegarden** — import MIDI, assign instruments, shift octaves to fit
   instrument ranges, fix notation for the score. Export audio from
   Rosegarden, or export MIDI back out for Rack.
4. **Audacity** — final mix and master of the Rosegarden audio, or layer it
   with Stack's own WAV stems for a hybrid sound.

Keep the Stack JSON and the performance MIDI untouched by notation
quantization; they are your way back.

## Workflow 3: modular and generative

1. **Chords 7 or Stack** — compose the harmonic skeleton: a chord progression
   or a short song with strong voices.
2. **Stack export** — MIDI with pitch bends.
3. **VCV Rack** — MIDI player module into polyphonic oscillators, or one
   voice per oscillator for full control. Add sequencers, random modulation,
   and effects; record the patch's output.
4. **Audacity** — edit the Rack recording, layer it with the original Stack
   stems, mix, and export. **Tempo** helps if the Rack take and the stems
   need their lengths reconciled.

## Workflow 4: the physical loop

1. **Modes / MOS 2** — choose a scale with seven or fewer notes.
2. **Flute / 7-Hole** — get hole positions for your pipe and tone box, make
   the flute, tune it by ear.
3. Play it for a week. Record phrases into **Stack** by ear — re-play them on
   the QWERTY keyboard in the same scale — or record the flute itself in
   **Audacity** and layer it over Stack harmony.
4. What your fingers learn on the flute feeds back into what you compose on
   the keyboard. The scale stops being a pattern and becomes a place.

## Habits that keep the workshop tidy

- **Label every song in Stack before exporting.** Filenames, tags, and the
  chord summary all inherit it.
- **Save the JSON with the audio.** Stems can be re-rendered; a lost recipe
  cannot.
- **One scale per song, written down.** Pattern, EDO, and bell note go in the
  chord summary and the MP3 tag. Future you will not remember.
- **Intrinsic first, standard on purpose.** Degree intervals keep you inside
  the scale; reach for semitones and cents when you mean to leave it.
- **The ear is the final bench.** Every calculator here is a suggestion.
  If it sounds right, it is right; the chart will explain afterward.

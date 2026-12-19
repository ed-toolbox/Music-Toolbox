# Ed's Toolbox

A browser-based toolbox for guitar and bass practice, accompaniment, songwriting and music theory.

**Current version: 1.13.3**

## About

Ed's Toolbox is a personal project, built as a tool for my own playing, practice and songwriting. I have a lot of apps, of which I use bits, and I was struggling to find what I wanted in one place. This brings together a collection of (hopefully) practical tools in one place. Rather than structured lessons or formal music education (there are apps for that), it takes a Swiss Army knife approach: utilities for timing, finger independence, tuning, accompaniment, musical ideas and the theory behind them.

It is shared as-is in case it is useful to anyone else, but it is shaped around how I play and write, and features are added as I need them.

The app is designed with mobile use in mind.

## Navigation

The interface is organised into four sections, chosen from the bar at the bottom. The tools within a section are chosen from the bar at the top. A small dot on a tab shows which tools are currently playing.

- Practice: Metronome, Finger Independence Training, On-device FIT
- Sound: Drone, Chord Accompaniment, Bass Accompaniment, Percussion
- Instruments: the bottom tab shows the current instrument (Guitar, Bass or Ukulele). Tap it again to switch instrument.
  - Guitar: Alt Tuning, Transpose & Optimise, Fretboard Visualiser
  - Bass: Alt Tuning, Optimise, Fretboard Visualiser
  - Ukulele: planned (not built yet)
- Theory: Circle of Fifths, Chord Progressions

## Features

### Practice

Tools for developing timing, coordination and finger independence.

#### Metronome

- Adjustable tempo (30–240 BPM), using the slider or the −5 / −1 / +1 / +5 buttons.
- 3/4 and 4/4 time signatures, with an accented first beat.
- Subtle, adjustable click volume. No pitched tones.
- Visual beat indicator: a large beat number plus beat dots.

#### Finger Independence Training

An exercise generator for practising finger independence and coordination. It is designed to be used with individual finger exercisers, your guitar, tapping on a table, etc.

Each step shows the finger (or fingers) to use, with the next few shown ahead so you can prepare.

- Random finger combinations using fingers 1–4.
- Optional thumb inclusion (shown as T or 0).
- Single-finger, multiple-finger and mixed combinations.
- Optional thumb-and-finger combinations.
- Straight beats, eighth notes, triplets and mixed rhythms.
- Configurable random rests (none, some, lots).
- Optional no-repeat mode.
- Optional metronome tick.
- Optional early cues, with upcoming combinations displayed ahead.
- Optional individual audio tones for finger cues. Each finger has its own pitch, and "Cue early" sounds the tone for the next target a step ahead.
- 3/4 and 4/4 time signatures.
- Adjustable tempo and audio levels.
- Keeps the screen awake while running, where the browser allows it.

#### On-device Finger Independence Training (FIT)

An interactive version of the finger independence trainer, using on-screen pads to respond to prompts.

- Left- and right-hand layouts.
- Adjustable pad width, height and spacing.
- Single- and multi-finger targets, with multi-touch support.
- Optional thumb inclusion and thumb combinations.
- Straight, subdivided and mixed rhythms.
- Random rests and optional no-repeat mode.
- Optional audio cues and metronome clicks.
- Free-play mode: pads flash to show whether a tap matched the target. Nothing is scored.
- Timing mode: shows how early or late each tap was, plus hits, misses and the average timing deviation.
- Cue early, finger cue tones and the volume sliders are shared with Finger Independence Training.

This tool uses the full screen width. In landscape, the finger display sits beside the pads; in portrait it sits above them.

### Sound

Synthesised sounds and accompaniment for playing and writing alongside.

#### Playing together

Chord Accompaniment, Bass Accompaniment and Percussion run on one shared clock, so they always stay in time with each other.

- Tempo, time signature, swing (off, light, medium, shuffle), click and count-in are shared. Change them on any of the three tabs and the others follow.
- A slim bar at the top of each of these tabs shows which parts are playing (Chords, Bass, Drums). Tap one to start or stop it from any of the three tabs.
- The first part started starts the clock, with the count-in if it is switched on (Percussion on its own has no count-in). A part started while others are playing comes in on the next bar.
- Chords keep the song: with "Link to Chords" on, the bass follows the chord progression. If you stop the chords, the bass and drums carry on.

#### Drone

A sustained reference note or chord, useful for playing, improvising and exploring sounds against a tonal centre.

- All 12 chromatic notes.
- Octaves 2–5.
- Single notes, fifths, major and minor chords.
- Synthesised sound types:
  - Clarinet
  - Flute
  - Strings
  - Bass
  - Sine
  - Saw
- Optional breath noise.
- Adjustable volume.
- Changes to the note, octave, chord or sound apply live while it plays.

#### Chord Accompaniment

A programmable chord progression player, intended as the backbone for songwriting: the chords to write to, with or without bass and drums.

- Major and minor keys, in any of the 12 keys.
- Chord names or Roman numeral display.
- Optional sevenths. Blues presets use dominant 7ths on the I and IV chords, as blues players do.
- Progressions of up to eight chords.
- Adjustable chord durations: half a bar, one bar, two bars or four bars.
- Reorder, edit and delete individual chords.
- Common progression presets:
  - Major: I–V–vi–IV, I–vi–IV–V, vi–IV–I–V, I–IV–V, ii–V–I, 12-bar blues
  - Minor: i–VI–III–VII, i–VII–VI–VII, i–iv–v, i–iv–VII–III, ii°–v–i, 12-bar minor blues
- Sustained chords and pre-set picked accompaniment patterns, which can be combined:
  - Sustained
  - Up and down
  - Alternating mix
  - Alternating bass
  - Trebles
- Sound types: clarinet, flute, strings, piano, sine, saw and pluck.
- Optional metronome click and one-bar count-in.
- The chord currently playing is highlighted.
- Adjustable volume.

#### Bass Accompaniment

A programmable bassline player, designed to accompany the chord progression or to provide a standalone backing part.

- Major and minor keys, with chord names or Roman numerals.
- Common progression presets and adjustable chord durations.
- Styles:
  - Sustained
  - Root notes
  - Driving 8ths
  - Root and fifth
  - Root, fifth, octave
  - Octaves
  - Arpeggio 1–3–5–3
  - Arpeggio 1–3–5–8
  - Walking
  - Blues boogie (1–3–5–6–♭7–6–5–3)
  - One drop
  - Americana
- Approach note into the next chord: chord tone, scale step or chromatic. Most styles lead into a chord change with it.
- Sound types: double bass, cello, flute, strings, bass, sine and piano.
- Optional inversions and lower-octave playback.
- Optional "Link to Chords": the bass follows the Chord Accompaniment's key, progression and sevenths, and joins on the next bar.
- Optional metronome click and count-in.
- Adjustable volume.

#### Percussion

A drum sequencer with synthesised kits and ready-made grooves.

- Kits: Soft (aimed at folk, Americana and blues, with a brush snare), 808, Heavy (harder rock and punk) and EDM.
- Instruments: kick, snare, hi-hat, open hat, crash, ride, cowbell and high, mid and low toms.
- Patterns of 1, 2, 4, 8 or 12 bars, edited one bar at a time.
- Tap a step to cycle its level: off, 70%, 100%, ghost (40%).
- Ready-made grooves for each kit (for example Boom-chick, Train beat, Brush shuffle, Waltz, Rock beat, Punk, Half-time, Boom bap, Trap, Offbeat house, Breakbeat). Only grooves in the current time signature are listed. Loading one fills every bar and sets its swing, and can be undone.
- Double time, for patterns that use the in-between steps.
- Optional humanise, for a less mechanical feel.
- Optional automatic fills at the end of each cycle.
- Adjustable volume.

### Instruments

Reference and planning tools for each instrument. The bottom tab shows the current instrument; tap it again to switch between Guitar, Bass and Ukulele.

#### Alt Tuning (Guitar and Bass)

A reference for alternate tunings on 6-string guitar, 4-string bass and 5-string bass. Each instrument shows only its own tunings.

- Built-in presets:
  - Guitar: Standard E, Eb Standard, D Standard, C Standard, Drop D, Drop C, Open D, Open G, DADGAD, Double Drop D, Open C, FACGCE
  - Bass 4: Standard E, Eb Standard, D Standard, Drop D, Drop C♯, Drop C, BEAD
  - Bass 5: Standard B
- Shows each string's note name, its target frequency in Hz and how many semitones it sits above or below standard.
- Tap a string to hear a plucked reference tone at that frequency.
- Adjustable reference pitch (A4, 400–480 Hz, default 440), with a reset button.
- Custom tunings:
  - Start from a preset ("Customise") or from scratch ("+ New").
  - Name the tuning and set the note and octave of each string.
  - Edit or delete later (delete asks for a second tap to confirm).
  - Up to 50 saved tunings.
- Saved tunings can also be used in the Fretboard Visualisers and Bass Optimise.

This is a reference only. There is no microphone or pitch detection, so it is not a tuner.

#### Transpose & Optimise (Guitar)

Enter a chord progression, move it to another key, and see which shapes to play on your guitar with your chosen tuning and capo. Try different capo positions and tunings to find the easiest shapes for a key.

- Type or paste chords separated by spaces, commas, bars or dashes. Slash chords and extensions are kept, such as C/E, Am7 and Dsus4. Up to 64 chords.
- Supported chord types: major, m, 5, 6, m6, 7, maj7, m7, mmaj7, m7b5, 9, maj9, m9, add9, madd9, sus2, sus4, 7sus4, dim, dim7, aug and aug7, each with an optional slash bass.
- Chords can be entered as:
  - Sounding chords: the chords you hear, whatever guitar or capo is used.
  - Chord shapes: the fingerings you play. Say which guitar tuning and capo they were played with, and the tool shows what they really sound like.
- Optional original key. If it isn't set, the tool guesses from the first chord. (Moving to a chosen key needs the original key to be set.)
- Transpose by semitones (−11 to +11), or to a chosen key. When moving to a key, it shows the direction and distance, and the alternative way round.
- Choose the guitar to play on (Standard, Eb Standard, D Standard or C Standard) and a capo from 0 to 12.
- Results table: original chords, transposed chords (what you hear) and the shapes to play. Sharps and flats are spelled to suit the key.
- Tap any chord to hear it.
- Copy the result as text.
- Progressions can be sent here from the Fretboard Visualiser.

#### Fretboard Visualiser (Guitar)

Finds playable guitar voicings for a chord, ranks them, and shows them as fretboard diagrams. There are two modes.

##### Single chord

- Type a chord such as G, Am7, Dsus4 or C/E (the same chord types as Transpose & Optimise).
- Say whether the name is the chord you want to hear ("Sounds as") or the shape you finger ("Shape"). Shape names are only offered for tunings that are a uniform shift of standard.
- Choose a tuning (the guitar presets or your own saved 6-string tunings) and a capo from 0 to 12.
- Voicings are ranked easiest first. The ranking is an estimate of playing difficulty (fingers, stretch, barres and muted strings), so check it against your own hands.
- Voicings fit within a four-fret reach, up to the 15th fret, using no more than four fingers. Barres are included.
- Step through voicings with the arrows, or pick from the strip of all voicings (the easiest 60 are shown).
- Filter by Any, Open, Barre or Higher up.
- Bass note: as named, or allow any chord tone (inversions).
- Label strings with note names, intervals or nothing.
- Tap the diagram or Play to hear the voicing.

##### Progression

- Choose a key (major or minor), tap the chords of that key to add them, pick a common progression, or type any chords. Up to 12 chords, and they don't have to belong to the key.
- Shows a diagram for each chord, picking voicings that keep your hand close together all the way round the loop, including the move from the last chord back to the first. Or switch to "Easiest shapes" to take the easiest voicing of each chord on its own.
- Summarises how far your hand moves and how many open-to-barre changes there are.
- Choose a different voicing for any chord and the others re-fit around it.
- Play the whole progression, with the current chord highlighted.
- "Send to Transpose" passes the progression to Transpose & Optimise.
- Tuning, capo, filter, bass note and label settings are shared with Single chord mode.

#### Optimise (Bass)

Checks a progression against your bass's range, and shows what to play where a chord's ideal bass note is lower than your tuning allows.

- Type or paste chords. Enter them as sounding chords, or as chord shapes with the guitar's tuning (Standard, Eb, D or C Standard) and capo, and the tool works out what they sound like.
- Choose your bass tuning (the bass presets or your own saved bass tunings).
- Each chord's bass note (its root, or the bass of a slash chord) is aimed at the bass's natural bottom octave. Where that is below your lowest string, the chord is flagged.
- "For roots lower than tuning": switch between Octave up and Fifth up to compare the two, for example against a recording.
- Results show each chord's bass note and where to play it, such as "Open A · E 5". Tap a row to hear the note.
- Suggests the smallest retune from the presets that would avoid every move, for example "Drop D would avoid all of these (E down to D)".
- Copy the result as text.

#### Fretboard Visualiser (Bass)

A vertical bass neck (frets 0–20) for seeing chords, positions and bass lines, in any of your bass tunings. Notes are coloured by role: root amber, 3rd blue, 5th white, other chord tones grey. Labels can show note names or intervals, and tapping any note plays it.

- Chord: type a chord and see every chord tone on the neck.
- Progression: choose a key, tap its chords, pick a common progression, or type chords (up to 16 bars). Each chord gets a suggested 4-fret box, chosen to keep hand movement small, with position shifts marked. Optional scale or pentatonic overlay for the key.
- Line: the same chords played as a bass line in a chosen style (root notes, driving 8ths, root and fifth, root–fifth–octave, octaves, arpeggios, walking, blues boogie or one drop), with its own approach-note setting. The line is placed in playing positions on the neck and written out as tab (which can be hidden).
- Play the line with its own tempo and time signature, with the current note highlighted. If the Sound parts are playing at the same tempo and time signature, it starts on their next bar.

#### Ukulele

Planned. The tabs are placeholders.

### Theory

#### Circle of Fifths

An interactive circle of fifths with a reference for the selected key.

- Tap a key on the circle to select it, major or minor.
- Shows the key signature (drawn on a treble staff), scale, diatonic chords and related keys (including closely related keys), with a short "How it works" explanation.
- Spelling: Sheet music (textbook spelling, such as C♭ where theory calls for it) or Chord chart (the names usually seen on chord charts).
- Links to explore the key in Chord Progressions, see voicings on the Fretboard, or play it with Chord Accompaniment.

#### Chord Progressions

A reference of common progressions in any key, with guitar and piano voicings.

- 12 major and 6 minor progressions, including the '50s progression, pop progressions, the three-chord trick, turnarounds, the jazz cadence and 12-bar blues.
- Any key, stepped through with ◀ ▶ in circle-of-fifths or chromatic order.
- Flavours: Standard, Sevenths, or Added & suspended.
- Guitar view: chord diagrams in standard tuning, by position or with least movement between chords.
- Piano view: keyboard voicings, smoothest or root position, with a left-hand bass note.
- Play the progression, with the current chord highlighted.

## Good to Know

- Sliders are locked until tapped. Sliders are dimmed until you tap them once, which stops accidental changes while you scroll. The +/− buttons are quicker for exact tempo changes.
- Tools can run together. The Drone and the three Sound parts can play at the same time as each other and as one of the Practice tools. The Metronome, Finger Independence Training and On-device FIT share one timing engine, so only one of those three runs at a time.
- Only Practice and Sound keep playing when you move to another tab. Playback in the Instruments and Theory tools stops when you leave that tool.
- Playback stops in the background. If you switch apps, switch tabs or lock the screen, everything stops. The screen is kept awake while anything is playing, where the browser allows it, so it won't time out mid-practice.
- iPhone and iPad have not been tested yet. Safari can mute web audio while the silent switch is on, so if there's no sound, check that first.
- If something goes wrong while playing, playback stops and a short message says so. Press Start to carry on.
- Reference pitch. The A4 setting in Alt Tuning affects the tap-to-hear notes in Alt Tuning, Transpose & Optimise and the guitar Fretboard Visualiser. The Drone, the Sound parts and the bass tools always use A = 440 Hz.
- Estimates, not rules. Voicing rankings, suggested positions and hand-movement figures are a guide to difficulty, not a verdict.

## Privacy and Storage

- No account, backend or analytics. The app makes no network requests once you have the file, so it also works offline.
- No microphone access.
- The only thing stored is your custom tunings, kept in the browser's local storage on that device. They don't sync to other devices or browsers. If the browser blocks storage, the app says so, and tunings last only until the page is closed. Other settings reset when the page is reloaded.

## Technical Details

Ed's Toolbox is implemented as a single, standalone HTML file.

- HTML, CSS and vanilla JavaScript.
- Web Audio API for sound generation and playback. All sounds, including the drum kits, are synthesised in the browser, with no audio files.
- No backend or account required.
- No external JavaScript frameworks or build process.
- Dark, flat, responsive mobile interface.
- Designed to work in a modern browser.

**Audio engine notes**

- Output passes through a safety limiter and soft clipper so peaks stay clean.
- Each tool plays through its own bus, so Stop fades out in a few milliseconds instead of cutting notes dead.
- Chords, bass and drums are scheduled from one shared clock, ahead of time, so they stay locked together.
- Notes used by the accompaniment players are pre-rendered in the background and replayed as recordings, which is lighter on the audio thread. Until a recording is ready, the note is synthesised live.
- One shared scheduler timer and one screen-update loop run only while something is playing.

## Running the App

1. Download or obtain the HTML file.
2. Open it in a modern web browser.
3. Navigate between sections using the bottom navigation, then tools with the top navigation.
4. Select Start (or Play) to activate the chosen tool.

## Development Status

The app is under development. The Practice, Sound, Guitar, Bass and Theory tools are implemented. The Ukulele tools are planned.

The intention is to keep developing the toolbox as a collection of focused, practical utilities, keeping the interface lightweight and the individual tools useful without requiring a structured learning programme, or alongside one.

This is a personal project and tool. It has been built iteratively, with ideas, features and refinements developed through a combination of human direction, experimentation and AI-generated code.

While the functionality is tested during development, the code has not undergone formal review, comprehensive testing or professional software engineering processes. As such, occasional bugs, inconsistencies or unexpected behaviour should be expected.

This is an evolving personal project, built to explore ideas and create useful tools for my own use rather than as a professionally engineered software product.

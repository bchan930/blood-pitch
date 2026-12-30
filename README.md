# blood-pitch

[![BloodPkg](https://bloodpkg.org/badge/bchan930/blood-pitch.svg)](https://bloodpkg.org/pkg/bchan930/blood-pitch/)

Pitch detection and note maths for [Blood](https://github.com/anomalyco/blood): which note is in this sound, how far out of tune is it, and when did it begin and end. It is for tuners, music games, practice tools and audio-to-MIDI. The package is called `pitch`. It is pure Blood with no FFI and no host access (`caps: []`), so it has no platform code. It has been run natively on Windows and as WebAssembly (`wasm32-wasi`). Bring your own samples: a microphone, a file or a socket.

## Install

```blood
deps: [
    Dep { name: "pitch", source: .Git { url: "https://github.com/bchan930/blood-pitch", tag: "v0.1.0" }, caps: [] }
]
```

Then run `blood pkg lock`. Inside a workspace, use `source: .Path { path: "../blood-pitch" }` instead. Written with Blood v0.0.25.

## Example: a guitar tuner

```blood
namespace tuner

/// What a tuner shows for one window of microphone samples, best 2,048 of them.
fn advice(samples: [f32], sample_rate: f64) -> str {
    let .Some(heard) = pitch.detect(samples, sample_rate, .{}) else { return "play a string" }
    let tuning: pitch.Tuning = pitch.Tuning.guitar()
    let .Some(near) = pitch.nearest_string(heard.hz, tuning) else { return "" }
    let .Some(note) = pitch.Note.from_hz(near.hz, .{}) else { return "" }
    if std.f64.abs(near.cents) < 5.0 { return "${note.full_name()} is in tune" }
    let turn: str = if near.cents < 0.0 { "tighten" } else { "loosen" }
    "${note.full_name()}: $turn, ${std.f64.round(near.cents).to_i64()} cents off"
}
```

For notes over time, feed a `Tracker`:

```blood
let tracker: pitch.Tracker = pitch.Tracker.new(48000.0, .{})
for e in tracker.push(block) {
    match e {
        .NoteOn { at, hz } => note_began(at, hz),
        .NoteOff { at, .. } => note_ended(at),
    }
}
```

`examples/wav_notes` prints the notes in a 16-bit mono WAV file. From this folder: `blood run --release wav_notes.main -- FILE.wav`.

## API

| Item | What it does |
|---|---|
| `detect(samples, sample_rate, options) -> Option<Pitch>` | Pitch of one window of `f32` samples |
| `Options { min_hz, max_hz, threshold, gate }` | Defaults: 60, 1200, 0.15, 0.005 |
| `Pitch { hz, clarity, rms }` | Result. `clarity` is 0 to 1 |
| `window_size(sample_rate, options) -> u64` | Fewest samples `detect` needs |
| `from_pcm16(samples) -> Vec<f32>` | Converts `i16` samples |
| `Tracker.new(sample_rate, TrackerOptions)` | Follows a stream |
| `tracker.push(samples) -> Vec<Event>` | Takes a block of any size, returns `NoteOn` and `NoteOff` |
| `tracker.pitch() -> Option<Pitch>` | The sounding note, smoothed |
| `tracker.finish() -> Option<Event>` | Ends the stream and resets |
| `hz_to_midi(hz, a4)`, `midi_to_hz(midi, a4)` | MIDI numbers with fractions. `A4` is 440 |
| `cents_between(a, b)` | How far `b` is above `a` |
| `Note.from_hz(hz, NoteOptions { a4, flats }) -> Option<Note>` | `Note { midi, name, octave, cents }` |
| `note.full_name()` | Such as `F#3` |
| `Tuning.guitar()`, `drop_d()`, `bass()`, `ukulele()` | Open strings. Make others with `Tuning { name, strings, a4 }` |
| `nearest_string(hz, tuning) -> Option<StringMatch>` | `StringMatch { string, hz, cents }`. `string` counts from 0, the thick E on a guitar |
| `fret_to_hz(tuning, string, fret) -> Option<f64>` | Frequency of a fretted note |

## Accuracy and speed

Worst error over 70 to 1,000 Hz in steps of 37 cents, at 44.1 and 48 kHz, with 2,048 samples. All signals are synthetic. The tests print these numbers (`blood test --show-output`) and fail above 5 cents.

| Signal | Worst error |
|---|---|
| Sine | 0.014 cents |
| Six decaying overtones, like a plucked string | 0.77 cents |
| Fundamental missing | 0.11 cents |
| Second harmonic three times as strong as the fundamental | 0.05 cents |

100 windows of white noise gave no pitch.

One `detect` call on 2,048 samples at 48 kHz took about 0.46 ms for a low E and 0.64 ms for noise, the slowest case (`--release`, one desktop PC). Without `--release` it takes about 3 to 5 ms.

## Limits

- One note at a time. Chords give no pitch or a wrong one.
- Not yet measured on recordings of real instruments. Real strings are slightly inharmonic, which these tests do not cover.
- Striking the same note again without a gap does not start a new note.
- A slide or bend beyond `change_cents` (80) starts a new note.
- For a bass, set `min_hz` to about 38. Lower limits need a longer window, so they respond more slowly. `Tracker` lengthens its window by itself.
- `at` in an event is the end of the analysis window in which the change was first seen, so it can lag the sound by some tens of milliseconds.

## License

MIT

## Related

Blood's official `pkg/audio` lists a `YinDetector` of its own. This package was written without having tried it; what it adds is the streaming tracker with note-on and note-off events, note names and cents, and instrument tunings, with no file-access permission needed (`caps: []`).

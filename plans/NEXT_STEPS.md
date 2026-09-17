# Next Steps

Recommendations following a review of the library and a design discussion about
using just intonation (JI) instead of 12-ET for existing songs.

Two threads run in parallel:

1. **Correctness + hygiene** — the current code has a few bugs and a
   conceptual conflation that will mislead anyone who keeps building on it.
2. **Direction** — the interesting product is not "pure Ptolemaic scale" but
   **adaptive JI**: per-chord retuning that produces per-note cent offsets.
   The library is maybe 30% of the way to being the engine for that.

Priorities below are ordered. P0 items are small and should land first because
everything else builds on them.

---

## Findings from the review (verified against the current code)

### F1. `Temperament(system: :commas)` is not just intonation

`lib/tuning_phreak/temperament.rb` computes `a4 * 2 ** (commas / 53)`. That is
**53-EDO**, an *equal* temperament — 53 equal steps per octave. It is not JI.
It is chosen because 53 is an unusually good 5-limit approximation:

| Interval | Just ¢ | 53-EDO ¢ | Error |
|---|---|---|---|
| 3/2 | 701.955 | 701.887 (31 steps) | −0.07 |
| 5/4 | 386.314 | 384.906 (17 steps) | −1.41 |
| 6/5 | 315.641 | 316.981 (14 steps) | +1.34 |
| 9/8 | 203.910 | 203.774 (9 steps) | −0.14 |
| 7/4 | 968.826 | 973.585 (43 steps) | +4.76 |

The actual JI in this repo lives in `lib/tuning_phreak/diatonic.rb` (rational
ratios). The demo compares 53-EDO vs 12-EDO and scores both against JI, which
is a legitimate thing to do — but the naming invites the reader to believe
`system: :commas` means "pure". It does not.

**Recommendation:** rename to make the distinction explicit
(`:edo53` / `:edo12`, or keep `:commas` as an alias), and add a comment plus a
test asserting that `:commas` and `Diatonic` disagree by design.

### F2. Which diatonic triads are pure in the current tables

Generated from the repo's own `Diatonic::C` and `Diatonic::A` hashes:

```
=== C major ===
I    c e g   5/4   3/2    pure
ii   d f a   32/27 40/27  WOLF
iii  e g b   6/5   3/2    pure
IV   f a c   5/4   3/2    pure
V    g b d   5/4   3/2    pure
vi   a c e   6/5   3/2    pure
vii° b d f   6/5   64/45  wolf-ish

=== A minor ===
i    a c e   6/5   3/2    pure
ii°  b d f   32/27 64/45  WOLF
III  c e g   5/4   3/2    pure
iv   d f a   6/5   3/2    pure
v    e g b   6/5   3/2    pure
VI   f a c   5/4   3/2    pure
VII  g b d   5/4   40/27  WOLF
```

The sole obstruction is the **second scale degree**, which wants to be 9/8 as
the fifth of the dominant and 10/9 as the root of a pure supertonic triad.
That gap is the syntonic comma, 81/80 ≈ 21.5¢.

Consequence worth encoding as documentation: the axis progression
(I–V–vi–IV and rotations) is a subset of the triads that avoid the wolf, which
is a large part of why fixed Ptolemaic works for a lot of pop and then falls
apart on ii, ♭VII, secondary dominants, and chromatic melody.

### F3. Code-level issues

- **Inconsistent return types.** `Diatonic#frequency` returns `Rational`
  (`330/1`) in some paths and `Float` in others, depending on `a4`. Coerce at
  the boundary.
- **Float equality in control flow.** `Diatonic#frequency` branches on
  `@root == @a4`. It works only because `@root` is literally assigned `@a4` in
  the constructor. Replace with an explicit flag or an offset.
- **Load-time mutation of constants.** `C[:e_flat] = MINOR_THIRD` etc. mutate a
  frozen-looking constant hash at require time. Build the merged hash once and
  freeze it.
- **API asymmetry.** Three entry points with no clear rule:
  `Temperament.frequency(note, oct, a4:, system:)` (class),
  `#frequency(note, oct)`, `#freq(note_str)`.
- **Dead code.** `lib/tuning_phreak/tone.rb` is a self-described spike, unused.
- **Vacuous tests.** `test/temperament.rb` has three `it` blocks with empty
  bodies. They pass without asserting anything.
- **No packaging.** No gemspec, LICENSE, CI, or version constant.
- **Ad hoc error metric.** `demo/temperament.rb` sums
  `|percent − percent|`, which is linear in Hz, weights every interval equally,
  and `rescue`s failed lookups to `0`, silently corrupting the sum.

---

## P0 — Correctness and hygiene

Small, mechanical, unblocks everything else.

- [ ] Add a **cents** helper: `cents(ratio) = 1200 * log2(ratio)`, and
      `cent_error(a, b)`.
- [ ] Coerce `Diatonic#frequency` to `Float` before returning.
- [ ] Remove the `@root == @a4` branch; store an explicit
      `@octave_shift_for_root` or equivalent.
- [ ] Build `C`/`A` as fully-populated, frozen hashes at load time; stop
      mutating constants after definition.
- [ ] Delete `lib/tuning_phreak/tone.rb` (or move it to `plans/` as a sketch).
- [ ] Fill in or delete the three empty `it` blocks in `test/temperament.rb`.
- [ ] Rename `:commas` → `:edo53` (keep `:commas` as an alias); add a README
      note explaining that this is an equal temperament approximating 5-limit
      JI, not JI itself.
- [ ] Add `lib/tuning_phreak/version.rb`, a gemspec, and a LICENSE.

**Acceptance:** `rake test` green; `Diatonic#freq` always returns `Float`; the
`C` and `A` hashes in `diatonic.rb` are each constructed in a single literal
or a single `freeze`d build step, with no `Constant[...] = ...` assignments
after their definition.

---

## P1 — Make the theory honest and testable

- [ ] Replace the demo's error metric with a **cents** metric. Report per
      interval: just ¢, candidate ¢, and signed error in ¢.
- [ ] Add `TuningPhreak::Lattice` (or extend `Temperament`) with an explicit
      notion of a **prime limit** and a rational pitch store, so JI and EDOs
      share one interface. Something like:

      ```ruby
      j = Lattice.new(limit: 5)        # rational, exact
      e = Lattice.edo(53)              # equal, approximate
      j.cents_between(:c, :e)          # => 386.313...
      e.cents_between(:c, :e)          # => 384.906...
      ```

- [ ] Add a triad-purity report as a first-class function, not a demo script:
      `Diatonic.purity_table(:c)` returning the F2 table as data.
- [ ] Test the F2 table explicitly. Each pure triad asserts its ratios; ii and
      vii° assert their wolf ratios. This is the repo's central claim and
      currently has no test.
- [ ] Add `TuningPhreak.comma(cents)` and name the constants (`SYNTONIC_COMMA
      = 81/80r`, `PYTHAGOREAN_COMMA`, `SCHISMA = 32805/32768r`).

**Acceptance:** the F2 table is reproduced by a test; the demo prints cents,
not percentages.

---

## P2 — Output formats (make it usable)

The point of computing pitches is to get them into an instrument.

- [ ] **Scala `.scl` writer.** One scale per key/periodicity block:
      `Diatonic.new(scale: :c).to_scl`. This immediately works with Surge XT,
      Pianoteq, Csound, ZynAddSubFX, xenpaper, and everything else that eats
      Scala files.
- [ ] **Cent-offset table**, keyed by note name, for MTS-ESP / MPE / MIDI 2.0
      tuning. Format: `note<TAB>cents` or `note<TAB>hz`.
- [ ] Optional: `.kbm` keyboard mapping writer so the scale lands on the right
      keys.

**Acceptance:** a generated `.scl` loads in at least one real synth and the
resulting C–E third beats at ~0 Hz.

---

## P3 — Adaptive JI (the actual interesting feature)

This is the thing that makes a whole *song* sound sweeter rather than just one
key. Design sketch:

Input: a chord progression with voicings and a target key/tonic.
Output: a per-note-event cent offset, minimizing two competing costs.

- [ ] Define the **purity cost** for a sonority: sum over intervals of
      `cent_error(actual, nearest_just_ratio_in_limit)`.
- [ ] Define the **movement cost**: sum of `|Δcents|` for each voice between
      consecutive events. This is the term the current design is missing, and
      it is what separates "sweeter" from "seasick".
- [ ] Search per event over candidate rotations of the JI lattice for the
      current chord root (a handful of candidates, not a big space).
- [ ] **Anchor the bass** to a fixed grid by default. Pure intervals above a
      fixed bass give most of the sweetness with no global drift.
- [ ] Emit a `tuning_track`: `[time, note, cents_offset]`.
- [ ] Add a `--freeze-melody` mode that holds the melody's pitches fixed and
      retunes only sustained inner voices. This is the safest "sweetening"
      preset and probably the default for pop.

**Acceptance:** given a fixed MIDI file, the tool emits offsets for both an
adaptive-JI pass and a fixed-Ptolemaic pass; every note's total movement stays
under a configurable threshold (start at ~15¢); no voice drifts more than a
comma from its starting pitch over a full song.

---

## P4 — The empirical question

The discussion produced one falsifiable claim worth testing rather than
asserting.

> "A wide swathe of pop reduces to I/IV/V/vi, so fixed Ptolemaic covers most
> of it."

Test it:

- [ ] Build a small corpus of chord charts + melody lines (10–50 songs is
      enough to see the shape).
- [ ] For each note event, classify it as **covered** (falls on a pure-triad
      pitch of the local tonic, ±2¢) or **uncovered**.
- [ ] Report separately for (a) chord tones and (b) melody notes. Prediction:
      chords score high, melody scores materially lower, and the gap is
      concentrated on the second degree.
- [ ] Report the wolf-rate: fraction of events on ii, ♭VII, secondary
      dominants, and chromatic tones.

This turns the conversation into a number. If the melody gap is small, fixed
Ptolemaic is genuinely sufficient and P3 is optional. If it's large, P3 is the
product.

---

## Non-goals

- Not a synthesizer, not a DAW plugin. Output formats, not audio.
- Not a general music-theory library. Scope is pitch and tuning.
- Not attempting to model every historical temperament. Meantone and a
  well-temperament or two would be nice; the full RTT engine is a different
  project.
- Not chasing "maximum purity". Pure chords and a pure *melody* can conflict,
  and ET's compromise is sometimes the better perceptual result.

---

## Open questions

1. Should `Diatonic` become a special case of a general `Lattice`, or stay a
   separate, simpler class? (Leaning: general `Lattice` with a JI constructor
   and an EDO constructor.)
2. For P3, can the per-event search be solved greedily, or does it need a
   global pass to avoid end-of-song drift? (Leaning: greedy with a drift
   penalty plus a final relaxation pass.)
3. Is the target audience "Ruby users who want Scala files" or "anyone who
   wants adaptive JI"? The latter argues for a CLI and a file format as the
   primary surface, with the Ruby API as the library underneath.
4. Does 7-limit deserve first-class support given how much blues, barbershop,
   and ♭VII rock depend on 7/4? Current tables are 5-limit only, and 7/4 is
   left unrepresented.

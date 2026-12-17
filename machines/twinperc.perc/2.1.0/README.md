# TPFM 2.1.0

A two-oscillator percussion voice laid out like a semi-modular drum synth: VCO 1 and VCO 2 (triangle or square, VCO 1
into VCO 2's pitch, optional hard sync), each with its own level, plus noise, into a 4-pole ladder (low-pass or
high-pass) and a VCA. Three decays fire on every trig: the VCO pitch envelope, the filter envelope and the amp envelope.

- Id: `twinperc.perc`, kind: machine (user slots U1..U5)
- Boards: Pi 4 and Pi 5 (the same RMPA package; one file per board here)
- Plugin API: 2
- Licence: MIT
- Author: amnmkkr

**2.x is a rebuild.** It was rewritten from scratch to be easy to play: version 1.0.0's filter flipped between
high-pass and low-pass in the middle of a knob, and many settings went silent. 2.x keeps the id, so projects saved with
1.0.0 load and play it (`compatible_from` 1.0.0), but **the knobs mean different things, so 1.0.0 sounds will sound
different**: re-dial them, starting from the defaults (a kick).

Mono, one voice a track. Each hit runs its decays (note off is ignored). A retrigger rises from the level that is
sounding (0.6 ms), so fast rolls do not click. The note sets the pitch two octaves down (C3 plays C1, a kick), so
p-locked notes give tuned toms. Velocity sets the level (55..100 %); above 100 it also adds a little filter accent.

## Knobs

| P | Short | Long | What it does |
|---|---|---|---|
| 1 | EG1 | VCO1 EG Amt | VCO 1 pitch sweep at the strike, 0 .. +4 octaves |
| 2 | FM | FM 1>2 | VCO 1 into VCO 2's pitch, up to 4 octaves |
| 3 | PDEC | VCO Decay | the pitch sweep's decay, 4 ms .. 2 s |
| 4 | CUT | Cutoff | LP: from an octave over VCO 1 (dark, never silent) to 16 kHz; HP: from an octave under VCO 1 to 4 octaves over |
| 5 | RES | Resonance | rings near the top |
| 6 | FEG | VCF EG Amt | filter sweep at the strike, 0 .. +7 octaves |
| 7 | FDEC | VCF Decay | 15 ms .. 2.5 s |
| 8 | ADEC | VCA Decay | 30 ms .. 4 s |
| 9 | FRQ1 | VCO1 Freq | +-24 semitones |
| 10 | FRQ2 | VCO2 Freq | +-24 semitones |
| 11 | EG2 | VCO2 EG Amt | VCO 2 pitch sweep, 0 .. +4 octaves |
| 12 | LEV1 | VCO1 Level | mixer |
| 13 | LEV2 | VCO2 Level | mixer |
| 14 | NOIS | Noise Level | mixer |
| 15 | WAVE | Waves/Sync | TRI TRI, TRI SQR, SQR TRI, SQR SQR, then the same four with VCO 2 synced to VCO 1 |
| 16 | MODE | VCF Mode | LP or HP |

Page 1 (P1..P8) holds what is played; page 2 (P9..P16) the set-up. The mixer keeps the level steady (a quiet mix is
made up), the filter follows the note, and the pitch never goes below 30 Hz.

Starting points: kick: the defaults. Toms: the defaults, play notes C4..G4. Snare: EG1 24, FM 40, FRQ2 83, LEV1 70,
LEV2 70, NOIS 110, FEG 0, WAVE SYNC QQ. Clang: EG1 10, FM 92, CUT 92, RES 70, FRQ2 97, LEV2 110. Hats: MODE HP, NOIS 127,
LEV1 20, LEV2 20, CUT 90, ADEC 30, FM 70, WAVE SYNC QQ. The previews play these.

## Cost

State 124 B a voice, image 8 KB, no allocation and no host calls in render. Declared `cpu_permille` 90; measured about
the same as `sc_acid` on a desktop build.

## Testing

Played on a Sidecar (Pi 5) with a Rytm by the author.

Checked on a desktop build: 1,500 random settings (no NaN, no clipping, 1.6 % quiet); 2,100 two-knob moves of page 1 on
kick, tom and snare patches with none silent (measured above 45 Hz); 32nd-note rolls without clicks; resonance at full
bounded. Built with `aarch64-linux-gnu-gcc` and packed by the Sidecar repository's `tools/rmp_pack.py`.

## Credits and licence

Written from scratch for the Sidecar; no code taken from elsewhere. MIT, Copyright 2026 amnmkkr. Inspired by the
layout of two-VCO semi-modular percussion synths; not affiliated with or endorsed by any manufacturer.

The registry's trust notes in CONTRIBUTING.md apply: a machine is native code with no sandbox.

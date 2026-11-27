# The generated bank's full set, version 2026-11-26

Speech made by Piper from public voices, played through simulated rooms, for screening a change to Emet's listening path. Anyone may rebuild it and replay it, and hold it to the goldens in the Emet repository's `tools/bank/golden/generated/` on a platform that has them (below). It holds no recording of a person: every speaker is a generated voice, an id starting `g`, whose record in `voices/` stands where a person's consent file stands. Each voice is a model trained on recordings of real readers, and `ATTRIBUTION.md` credits each voice's dataset.

## What it may decide

- It may flag a regression: a golden that moved says look here, and the pull request says why.
- It may find a counterexample to a rule, which then goes to the real bank.
- It may exercise code paths no person recorded: every first sound, numbers, long turns, near misses.
- It may screen a candidate threshold or rule before the real bank is spent on it.

## What it may not decide

- It may not set or move a default.
- It may not give a recall or false-wake rate for a real room: a simulated room's numbers lean easy.
- It may not fire the roadmap's wake-threshold trigger: a synthetic voice is no second voice, and a simulated room is no second room.
- It may not count as a run on a body (RELEASING.md section 6).
- It may not stand in for the enrolled voices of 0.7.

## What it holds

- 100 recordings, 1500 takes, 181.0 minutes of 16 kHz mono 16-bit audio.
- The `full` set, by the rule `every-cell`, for the weekly run. Every set comes from the same lists by `tools/bank/generate.py`'s `plan`, never by hand; the small set's recordings are each one of the full set's, byte for byte.
- Each recording opens with 5 s of the room's noise alone, so the wake decoder's mean settles before the first take, then one take a slot. A take starts 0.5 s into its slot, moved on by up to 0.5 s more by the seed, so the takes fall on many phases of the wake engine's 80 ms frame: 894 of its 1,280 sample phases in this set.

| Take kind | Takes | Should wake |
|---|---|---|
| wake_pause | 300 | 300 |
| one_breath | 500 | 500 |
| number | 120 | 120 |
| short | 120 | 120 |
| long | 20 | 20 |
| decoy | 280 | 0 |
| talk | 100 | 0 |
| pause | 60 | 60 |

Every text is already in the Emet repository, at the source its group in `tools/bank/generated/phrases.json` names; none comes from a private recording. Decoys and talk should not wake it; the decoys include near misses of the name.

### Voices

| Id | Voice | Speaks as | Licence, as its card states it | Dataset, as its card states it |
|---|---|---|---|---|
| g01 | en_US-ljspeech-medium | a woman, United States English | public domain | https://keithito.com/LJ-Speech-Dataset/ |
| g02 | en_US-norman-medium | a man, United States English | public domain | https://librivox.org |
| g03 | en_GB-alba-medium | a woman, Scottish English | https://creativecommons.org/licenses/by/4.0/ | https://datashare.ed.ac.uk/handle/10283/3270 |
| g04 | en_US-joe-medium | a man, United States English | CC0 | https://github.com/OHF-Voice/voice-datasets |

Each voice is pinned by the sha256 of its model, its config and its MODEL_CARD, at revision `5ec43b186ef915a195d3ddbcfd9916e76c503c3f` of https://huggingface.co/rhasspy/piper-voices, and was taken only because piper1-gpl's COMMERCIAL_USE.md (commit `badc92002421986fcb0aa34e34fc4d5cc4e8c601`) lists it and its card's Training section names the base that list gives. The cards were read on 2026-11-26. `ATTRIBUTION.md` credits each one.

### Rooms

| Condition | Room | Size (m) | Absorption | Talker to microphone | Decay, read from the response | Noise |
|---|---|---|---|---|---|---|
| 3m | sim-living | 5.3 x 4.1 x 2.6 | 0.3 | 2.995 m (about 3 m) | 446 ms | pink noise at -55 dBFS |
| 3m-hall | sim-hall | 7.3 x 5.4 x 2.9 | 0.23 | 2.995 m (about 3 m) | 804 ms | pink noise at -55 dBFS |
| 3m-noise | sim-living | 5.3 x 4.1 x 2.6 | 0.3 | 2.995 m (about 3 m) | 446 ms | pink noise at -40 dBFS |
| 5m-hall | sim-hall | 7.3 x 5.4 x 2.9 | 0.23 | 4.997 m (about 5 m) | 812 ms | pink noise at -55 dBFS |
| near | sim-study | 3.9 x 3.1 x 2.5 | 0.36 | 0.5 m (near) | 287 ms | pink noise at -55 dBFS |

A room is a box with one absorption on every wall, simulated by the image method of Allen and Berkley (1979). The decay is read from the response the builder made, by Schroeder's backward integral (1965). The noise is pink, by the Voss algorithm as Gardner described it (1978), from SplitMix64 (Steele, Lea and Flood, 2014) and the seed. No outside noise corpus is used.

## How it was made

- Speech: piper-tts 1.8.0 (GPL-3.0-or-later, run as a tool in a venv of its own, never imported), onnxruntime 1.31.1, with `--length-scale L --noise-scale 0 --noise-w-scale 0 --sentence-silence 0.2`. Both noise scales at 0: with Piper's own noise two runs of one sentence gave different samples, with none the same.
- Everything after the voice, in whole numbers: a 64-tap windowed-sinc resampler to 16 kHz, the room, the noise, the mix. Arithmetic: numpy. Python 3.13.2, numpy 2.5.5, on win32-amd64.
- Seed 56. Each recording's noise and each take's place come from it by sha256, so one recording can be made without the others.
- The builder: `tools/bank/generate.py`, builder_sha256 `3d25655a478ad585b69364fca9a81e814568e6488b573cb6549e1dce63f4e1b6`, its line ends read as LF. Each manifest gives the same hash, and the sha256 of each list it read.
- Each manifest's `generated` field holds what made the recording: the voice and its hashes, the engine, the room and its response's sha256, the noise and its seed, the sha256 of the lists and of the builder, and per take what was said and the sha256 of what the voice gave back. `check.py` refuses a recording without it.

## Rebuild it

```sh
# From the Emet repository's emet/ folder, at a commit whose
# tools/bank/generate.py hashes to the builder_sha256 above. On Windows the
# venvs' programs are under Scripts\ in place of bin/.
# BANK is this set's folder, the one that holds this datasheet (genbank-full-2026-11-26 once --fetch unpacks it).
python -m venv ../genbank-piper && ../genbank-piper/bin/python -m pip install piper-tts==1.8.0 onnxruntime==1.31.1
python -m venv ../genbank-tools && ../genbank-tools/bin/python -m pip install numpy==2.5.5
../genbank-tools/bin/python tools/bank/generate.py --fetch-voices ../genbank-voices
../genbank-tools/bin/python tools/bank/generate.py ../genbank-rebuilt/full --set full --voices ../genbank-voices --piper ../genbank-piper/bin/python
python tools/bank/generate.py --compare BANK ../genbank-rebuilt/full
```

`--compare` reads both banks' manifests and says, recording by recording, whether the audio has the same sha256. Where it does not, because another machine's onnxruntime gave the voice other samples, no tool yet holds the rebuild to this bank: the published files with their hashes are the bank, and a rebuild with other bytes is unverified.

## Replay it

```sh
# BANK is this set's folder, the one that holds this datasheet (genbank-full-2026-11-26 once --fetch unpacks it).
python tools/bank/check.py BANK
python tools/bank/replay.py BANK --golden tools/bank/golden/generated
# On a platform with no goldens yet: write them, and return them in a pull request.
python tools/bank/replay.py BANK --golden tools/bank/golden/generated --update --platform PLATFORM
```

The goldens are per platform, in `tools/bank/golden/generated/<platform>/` (`win32-amd64`, `linux-x86_64`, `linux-aarch64`), and a platform has them only once a replay there has written them. On a platform with none, every recording prints `NO GOLDEN` and the replay exits 1: the bank is held to nothing there until the goldens the last command writes come back to the repository in a pull request.

## Licence

The project takes the audio to carry each voice's dataset licence, as its card states it. Whether a trained model's output is a derivative work of its recordings is unsettled, and piper1-gpl's COMMERCIAL_USE.md takes no position on it. A CC BY dataset asks for credit, and `ATTRIBUTION.md` gives it, with any term a dataset adds to its licence. Piper's GPL-3.0-or-later covers Piper; nothing of Piper is in this bank.

- en_GB-alba-medium's dataset adds to its licence: "Any use derogatory to the voice talent is prohibited." (https://datashare.ed.ac.uk/bitstream/handle/10283/3270/license_text.txt, read 2026-11-26).

Questions to the Emet project, wake.up.emet@gmail.com.

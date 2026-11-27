# emet-testaudio

Generated speech in simulated rooms, for screening Emet's listening path.

[Emet](https://github.com/alexander-wang03/emet) is an open engine that gives
any small companion robot a portable soul. This repository holds no code.
Each release is one version of Emet's generated bank: speech made by Piper
from public voices, played through simulated rooms, as two archives, the
small set that every pull request replays and the full set that the weekly
run replays, each with its `.sha256` line.

Every speaker is a generated voice. No recording of a person is here, and
the bank never sets one of Emet's defaults: it screens a change, and the
voice bank recorded in a real room decides it. `DATASHEET-small.md` and
`DATASHEET-full.md` say what each set is, what it is for and not for, how it
was made, and the commands that rebuild and replay it. The tools are in
Emet's repository, under `tools/bank/`.

## Licence

The audio and the records in this repository's releases are licensed under
the Creative Commons Attribution 4.0 International licence (CC BY 4.0), in
`LICENSE`. Credit them as "Emet's generated bank" with a link to this
repository, and keep the credits in `ATTRIBUTION.md`: each voice is a model
trained on recordings of real readers, and that file credits each voice's
dataset with its licence. The Alba corpus's own licence text, which
`ATTRIBUTION.md` quotes, adds that any use derogatory to its voice talent is
prohibited.

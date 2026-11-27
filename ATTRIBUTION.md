# Attribution

The speech in this bank was made by piper-tts 1.8.0 (GPL-3.0-or-later, https://github.com/OHF-Voice/piper1-gpl) from the voices below, each at revision `5ec43b186ef915a195d3ddbcfd9916e76c503c3f` of https://huggingface.co/rhasspy/piper-voices. Each voice's MODEL_CARD is in `voices/` beside its record: piper1-gpl's COMMERCIAL_USE.md asks that a voice travel with its card.

## g01: en_US-ljspeech-medium

- Credit: The LJ Speech Dataset, Keith Ito and Linda Johnson, https://keithito.com/LJ-Speech-Dataset/, public domain. The voice was trained by Bryce Beattie, https://brycebeattie.com/files/tts/.
- Dataset: https://keithito.com/LJ-Speech-Dataset/
- Licence: public domain
- Training: See: https://brycebeattie.com/files/tts/ US English female voice. Single speaker. Trained from scratch for 1000 epochs on medium quality settings using the LJ Speech dataset. I reencoded the recordings to a bit rate of 22500 Hz so it would match other voices released for Piper TTS.
- Listed in COMMERCIAL_USE.md as: Voices trained from scratch: Public domain
- Model: https://huggingface.co/rhasspy/piper-voices/resolve/5ec43b186ef915a195d3ddbcfd9916e76c503c3f/en/en_US/ljspeech/medium/en_US-ljspeech-medium.onnx, sha256 6f52a751e2349abe7a76735eb09dc1875298c77ea2342ffd2fef79ff81b87f22

## g02: en_US-norman-medium

- Credit: Recordings from LibriVox, https://librivox.org, public domain. The voice was trained by Bryce Beattie, https://brycebeattie.com/files/tts/.
- Dataset: https://librivox.org
- Licence: public domain
- Training: See: https://brycebeattie.com/files/tts/ US English male voice. Single Speaker. Trained from scratch on medium quality settings for 1200 epochs. I put together the dataset, which ended up with about 15.5 hours of recordings. All recordings came from LibriVox.org. I forgot to save the ckpt file on this one, sorry.
- Listed in COMMERCIAL_USE.md as: Voices trained from scratch: Public domain
- Model: https://huggingface.co/rhasspy/piper-voices/resolve/5ec43b186ef915a195d3ddbcfd9916e76c503c3f/en/en_US/norman/medium/en_US-norman-medium.onnx, sha256 b9739443232a80a59c7d18810dd856899bf16a7964725f5ab81ea49b1351cb71

## g03: en_GB-alba-medium

- Credit: Alba speech corpus, Cassia Valentini-Botinhao and Junichi Yamagishi, University of Edinburgh, 2019, https://doi.org/10.7488/ds/2506, CC BY 4.0. Fine-tuned from a base trained on the Hi-Fi Multi-Speaker English TTS Dataset (see the base's credit).
- Dataset: https://datashare.ed.ac.uk/handle/10283/3270
- Licence: https://creativecommons.org/licenses/by/4.0/
- Its dataset adds: "Any use derogatory to the voice talent is prohibited." (https://datashare.ed.ac.uk/bitstream/handle/10283/3270/license_text.txt, read 2026-11-26)
- Training: Finetuned from the U.S. English hifi_tts_92 base model (medium quality; the voice of Cori Samuel, Hi-Fi TTS reader 92), with MRD and SDP. Default inference settings are noise_scale 0.5 and noise_w 0.333. Requires Piper 1.5 or higher.
- Listed in COMMERCIAL_USE.md as: Voices fine-tuned from hifi_tts_92: CC BY 4.0
- Model: https://huggingface.co/rhasspy/piper-voices/resolve/5ec43b186ef915a195d3ddbcfd9916e76c503c3f/en/en_GB/alba/medium/en_GB-alba-medium.onnx, sha256 1f9da809b6da1ef4190bb5dd6cce4f4af803274539e9cf9e0693085150bac3d7

## g04: en_US-joe-medium

- Credit: Recordings from https://github.com/OHF-Voice/voice-datasets, CC0. Fine-tuned from the rdh base (see the base's credit).
- Dataset: https://github.com/OHF-Voice/voice-datasets
- Licence: CC0
- Training: Finetuned from the rdh base model (medium quality; nl_BE, one Flemish speaker, CC0), with MRD and SDP. Default inference settings are noise_scale 0.5 and noise_w 0.333. Requires Piper 1.5 or higher.
- Listed in COMMERCIAL_USE.md as: Voices fine-tuned from rdh: CC0
- Model: https://huggingface.co/rhasspy/piper-voices/resolve/5ec43b186ef915a195d3ddbcfd9916e76c503c3f/en/en_US/joe/medium/en_US-joe-medium.onnx, sha256 abf4b998e34045cbd00eaf050de2de620f81ded6eb8b85a24b022a1c2b3f08d2

## The base hifi_tts_92: en_US-hifi_tts_92-medium

- Credit: Hi-Fi Multi-Speaker English TTS Dataset, Bakhturina, Lavrukhin, Ginsburg and Zhang, Interspeech 2021, https://arxiv.org/abs/2104.01497, https://www.openslr.org/109/, CC BY 4.0. Reader 92 is Cori Samuel, a volunteer reader for LibriVox.
- Dataset: https://www.openslr.org/109/
- Licence: CC BY 4.0 (Hi-Fi Multi-Speaker English TTS Dataset, NVIDIA Corporation)
- Card: https://huggingface.co/rhasspy/piper-voices/resolve/5ec43b186ef915a195d3ddbcfd9916e76c503c3f/en/en_US/hifi_tts_92/medium/MODEL_CARD, sha256 62cafa98605100626d876aadcfd3dfa961cac263fa338b1fe17fe0989545e700

## The base rdh: nl_BE-rdh-medium

- Credit: dutch-vl-tts, https://github.com/r-dh/dutch-vl-tts, CC0 1.0 Universal.
- Dataset: https://github.com/r-dh/dutch-vl-tts
- Licence: CC0 1.0 Universal
- Card: https://huggingface.co/rhasspy/piper-voices/resolve/5ec43b186ef915a195d3ddbcfd9916e76c503c3f/nl/nl_BE/rdh/medium/MODEL_CARD, sha256 f1d4eccf1292d42057550d5261e4d39959c02a7c509d8516da9f2ffd661ab8d6

Built by the Emet project's `tools/bank/generate.py`. Questions to wake.up.emet@gmail.com.

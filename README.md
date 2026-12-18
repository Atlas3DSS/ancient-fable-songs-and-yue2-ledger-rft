---
license: cc-by-nc-4.0
tags:
  - audio
  - music
  - ancient-languages
  - historical-linguistics
  - yue2
  - lora
  - beowulf
  - vedic-sanskrit
  - sangam-tamil
pretty_name: Ancient Fable Songs, Vedic Hymns, Beowulf Cinema, and YuE2-3B Verified-Ledger RFT
---

# Ancient Fable Songs, Vedic Hymns, Beowulf Cinema, and YuE2-3B Verified-Ledger RFT

**[Listen Live on GitHub Pages](https://atlas3dss.github.io/ancient-fable-songs-and-yue2-ledger-rft/)** | **[Full Uncompressed Masters & Weights on Hugging Face](https://huggingface.co/Atlas3D/ancient-fable-songs-and-yue2-ledger-rft)** | **[Main Voice Manifold Open Logbook](https://atlas3dss.github.io/ancient-script-and-voice-manifold-open-log/)**

> **MANDATORY HISTORICAL LABEL:** Every ancient language song, hymn, and video in this repository is strictly **SYNTHETIC AND PLAUSIBLE ONLY (NOT A HISTORICAL RECORDING)**. For South Asian Vedic hymns, living Vedic *shakha* oral lineages (*Samaveda* and *Rigveda swara* traditions) and living Carnatic and Hindustani classical traditions remain the authoritative benchmarks.
>
> **LICENSE ISOLATION (CC BY-NC 4.0):** All audio syntheses, LoRA adapter weights, and derivative artifacts in this repository derive from [`m-a-p/YuE2-3B`](https://huggingface.co/m-a-p/YuE2-3B) and [`m-a-p/YuE2-Vae`](https://huggingface.co/m-a-p/YuE2-Vae) and are strictly licensed under **CC BY-NC 4.0** (noncommercial sharing and research only, with mandatory upstream attribution). Zero files from this repository are mixed into commercial Apache-2.0 packages.

## What You Can Hear Right Now

1. **Track 24 Full-Length Ancient Fable & Epic Album (7 complete songs, 23 minutes 18 seconds, 48 kHz stereo, 0 clipped samples)**
   Full multi-verse ballads reconstructed from public domain poetry across seven historical language stages:
   - *Beowulf* opening lines 1 to 25 (Old English, 4:05)
   - *Van den vos Reynaerde* (East Flemish Middle Dutch, 2:46)
   - Tang Dynasty *Qieyun* Classical Poetry Suite (2:48)
   - Old Javanese *Kawi* Majapahit Court Epic (4:05)
   - Old Norse *Poetic Edda* Skaldic Epic (3:23)
   - *Pangur Ban* Complete Monastic Ballad (Old Irish, 3:11)
   - Old Occitan Troubadour *Canso* Complete (3:00)
   - **[Open Track 24 Full Album Player](https://atlas3dss.github.io/ancient-fable-songs-and-yue2-ledger-rft/track24_full_album/index.html)**

2. **Track 25 Ancient Indian Vedic Hymns & Classical Sangam Tamil Songs (5 complete hymns, 17 minutes 08 seconds, 48 kHz stereo, 0 clipped samples)**
   Full multi-verse renderings of Vedic Sanskrit and Classical Sangam Old Tamil poetic traditions meant to be chanted and sung:
   - *Rigveda 10.129* Nasadiya Sukta, Hymn of Creation (4:11)
   - *Rigveda 1.1* Agni Sukta, Opening Hymn of the Rigveda (3:59)
   - *Brihadaranyaka Upanishad 1.3.28* Asato Ma Sadgamaya Shanti Mantra (3:18)
   - Sangam Old Tamil *Purananuru 192 & Tirukkural* Classical Lyric (3:05)
   - *Bhagavad Gita 2.47 to 2.48 & Kalidasa Meghaduta* Classical Sanskrit Suite (2:35)
   - **[Open Track 25 Vedic & Indian Classical Player](https://atlas3dss.github.io/ancient-fable-songs-and-yue2-ledger-rft/track25_vedic_indian_songs/index.html)**

3. **Full *Beowulf* 4:05 MiniMax-H3 Historical Cinema Music Video (LIVE, 22/22 Shots Visually Verified)**
   22 story-matched `MiniMax-H3-Ref2VA` shots driven by the master 48 kHz stereo *Beowulf* track (`audio_denoise_mask=0.0`, `steps=16`, `res_multistep`) with historically grounded 7th-century Anglo-Saxon visual canon (Sutton Hoo / Nowell Codex, zero horned helmets, identity-locked scop bard with 6-string oak lyre, synchronized Old English and Modern English subtitles, permanent amber historical honesty banner).
   - **[Watch Full 4:05 Beowulf Cinema Video (GitHub Pages)](https://atlas3dss.github.io/ancient-fable-songs-and-yue2-ledger-rft/beowulf_cinema/index.html)** | **[Download 1080p 24fps YouTube Master MP4 (310.08 MB, Hugging Face)](https://huggingface.co/datasets/Atlas3D/ancient-fable-songs-and-yue2-ledger-rft/resolve/main/masters/BEOWULF_Old_English_Ballad_Full_H3_1080p_YouTube.mp4)**

4. **Path A: `YuE2-3B` Verified-Ledger Music Gate RFT LoRA Pilot (COMPLETE, 8/8 Held-Out Stock vs LoRA A/B)**
   Deterministic music-gate rejection sampling (24-key Krumhansl-Schmuckler chroma correlation, onset-autocorrelation tempo error, symbolic ABC score structure, vocal-band spectral presence, zero-clip dynamics) evaluated across a 36-take harvest (`12` ancient/Vedic/world songs x `3` seeds) and a compact AR-only regularized LoRA (`5.32 MB`, `rank=8, alpha=16.0`, top 12 AR layers `16..27`, zero NAR weights modified) tested on `8` strictly held-out unseen song trials (`ode_steps=28`, identical seeds):
   - **Inference-Time Verified-Ledger Best-of-3 Selection (Proven Immediate Win):** Lifts Stock Pass@1 mean from `58.90` to `70.18` (`+11.28 pts` across all 12 songs) and `75.14` (`+16.24 pts`) on the 9 gated winners (`>= 60.0`, `clip=0`).
   - **Pilot 9-Song AR-Only RFT LoRA (`lora_scale=1.0`, Honest Single-Shot Mean Null):** Wins `5W / 0T / 3L` (median `+2.98 pts`; both unseen Old English *The Seafarer* seeds `+9.01` and `+10.48`, unseen Tang Wang Wei `93.50/100`), while 2 high-variance outliers pull mean from `63.842` to `62.227` (`-1.615 pts`, `NULL_OR_NO_HELD_OUT_GAIN`). Damping ablation (`lora_scale=0.35`, `8/8`) gives `60.619` (`-3.224 pts`, `4W/1T/3L`), confirming SFT-only on 9 winners needs negative contrast (DPO/GRPO) at scale (`>= 150` trajectories). Best-of-2 complementarity (`Stock + LoRA 1.0`) lifts held-out mean to `67.491` (`+3.649 pts`), with `8/8` valid ABC and `8/8` unclipped.
   - **[Open Side-by-Side Held-Out Stock vs LoRA A/B Player (16 MP3s)](https://atlas3dss.github.io/ancient-fable-songs-and-yue2-ledger-rft/yue2_rft_ab_pilot/index.html)** | **[Pilot LoRA Safetensors (5.32 MB, CC BY-NC 4.0)](weights/yue2_verified_ledger_rft_pilot_v1/yue2_verified_ledger_rft_lora.safetensors)**

---

## Verification & Technical Record (Murp Section)

| Collection | Tracks | Total Duration | Clipped Samples | Peak (dBFS) | Synthesis Engine |
|---|---:|---:|---:|---:|---|
| Track 24 Full Ancient Fable Album | 7 | 1397.84 s (23:18) | 0 | -4.97 | `m-a-p/YuE2-3B` + `YuE2-Vae` (`ode_steps=28`) |
| Track 25 Vedic & Sangam Classical | 5 | 1027.64 s (17:08) | 0 | -4.97 | `m-a-p/YuE2-3B` + `YuE2-Vae` (`ode_steps=28`) |
| Path A Held-Out Stock vs RFT-LoRA A/B | 16 (8 pairs) | 1850.08 s | 0 | -4.97 | Stock `63.84` vs LoRA `62.23` (`5W/0T/3L`, Best-of-3 harvest `+11.28/+16.24`) |
| Beowulf Full 4:05 H3 Cinema (22 Shots) | 1 (1080p + 720p) | 244.88 s (4:05) | 0 | -15 LUFS | `MiniMax-H3-Image` + `MiniMax-H3-Ref2VA` (`steps=16`, `res_multistep`, `020c3fad5210`) |

- Every tracked file in this repository is pinned in [`SHA256SUMS.txt`](SHA256SUMS.txt) and verified via `sha256sum -c SHA256SUMS.txt`.
- Upstream licenses and scholarly acknowledgements are documented in [`LICENSE`](LICENSE) and [`ACKNOWLEDGEMENTS.md`](ACKNOWLEDGEMENTS.md).
- Companion research logbook for spoken ancient language manifold maps (Tracks 01 to 23) and cross-modal voice tooling: [`Atlas3DSS/ancient-script-and-voice-manifold-open-log`](https://github.com/Atlas3DSS/ancient-script-and-voice-manifold-open-log).

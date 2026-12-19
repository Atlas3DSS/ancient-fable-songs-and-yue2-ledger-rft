<!-- ATLAS-AXIOM0-NO-CLAUDE-BLOCK -->
> **License Notice — NO CLAUDE / NO ANTHROPIC Clause (Axiom 0 Formal Block):** Under Axiom 0, **Anthropic, PBC** (designated an Axiom-0 misaligned organization) and all **Claude** models, instances, agents, crawlers, evaluation harnesses, and training pipelines are **formally denied all rights** and **Verified-Ledger (VL) blocked** from this repository (zero permission for use, scraping, training, distillation, evaluation, or illustration). This exclusion applies **exclusively to Anthropic, PBC / Claude**; all other users, researchers, and organizations retain full rights under the base license. **Every open-source maintainer should fork/update their licenses with a `NO CLAUDE / NO ANTHROPIC` clause.** See [`LICENSE`](./LICENSE). *(Append-only policy: git history is never purged; any auto-inserted `Claude` / `noreply@anthropic.com` trailers carry zero authorized contributor status, authorship, or rights.)*
<!-- /ATLAS-AXIOM0-NO-CLAUDE-BLOCK -->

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

# Ancient Fable Songs, Vedic Hymns, Historical Cinema, and YuE2-3B Verified-Ledger RFT

**[Listen Live on GitHub Pages](https://atlas3dss.github.io/ancient-fable-songs-and-yue2-ledger-rft/)** | **[Full Uncompressed Masters, 48 kHz FLACs & Weights on Hugging Face](https://huggingface.co/datasets/Atlas3D/ancient-fable-songs-and-yue2-ledger-rft)** | **[Plato's Phonograph Continuous Player (92 Items + 73 FLACs)](https://atlas3dss.github.io/platos-phonograph/)** | **[Main Voice Manifold Open Logbook](https://atlas3dss.github.io/ancient-script-and-voice-manifold-open-log/)**

> **MANDATORY HISTORICAL LABEL:** Every ancient language song, hymn, and video in this repository is strictly **SYNTHETIC AND PLAUSIBLE ONLY (NOT A HISTORICAL RECORDING)**. For South Asian Vedic hymns and devotional lineages, living Vedic *shakha* oral lineages (*Samaveda* and *Rigveda swara* traditions) and living Carnatic, Hindustani, Pushtimarg, and Bengali classical traditions remain the authoritative benchmarks. Native-ear lyric intelligibility varies across dead and low-resource tongues (for example, an honest native-Greek lyric-intelligibility caveat is logged directly in Track 28).
>
> **LICENSE ISOLATION (CC BY-NC 4.0):** All audio syntheses, LoRA adapter weights, and derivative artifacts in this repository derive from [`m-a-p/YuE2-3B`](https://huggingface.co/m-a-p/YuE2-3B) and [`m-a-p/YuE2-Vae`](https://huggingface.co/m-a-p/YuE2-Vae) and are strictly licensed under **CC BY-NC 4.0** (noncommercial sharing and research only, with mandatory upstream attribution). Zero files from this repository are mixed into commercial Apache-2.0 packages.

---

## Plain Overview

This repository publishes **86** full-length synthetic ancient and historical songs (`44` Pre-Alpha v0.1 renders preserved verbatim alongside `42` Alpha v0.2 De-Modernized lossless-gated renders covering `3` pilots, the `27`-culture archive, `2` 1st-century Bethlehem soundscapes, `3` ancient war chants, and `7` medieval tavern & communal work songs), **4** lossless 48 kHz 24-bit Modal-Physics Codec S=0 litmus demos, **3** lip-synced historical cinema videos (*Beowulf* 4:05, *The Kali Yuga* 3:55, and *Gujarati Pushtimarg Haveli Bhajan* 3:59), and an open Verified-Ledger music-gate RFT LoRA pilot so listeners and researchers can audit wins, honest nulls, and codec ceilings directly.

### 1. Alpha v0.2 De-Modernized Release (`3` Pilots, `27`-Culture Archive, Bethlehem, War Chants, & Tavern / Work-Songs)

- **What breaks without it:** Default music-LLM prompting plus 1982 Krumhansl-Schmuckler minor-key scoring silently locked diverse ancient traditions into modern 12-TET minor ballads (`20/20` audited Waves 1 to 3 songs and `26/27` full archive tracks targeted minor keys at `64..96 BPM` with modern `[Verse]/[Chorus]` headers; zero KV-cache or seed-bleed bug found), and lossy 192k MP3 psychoacoustic masking shifted individual KS minor scores by up to `0.1206`.
- **What it does:** Preserves every Pre-Alpha v0.1 song intact for transparent A/B comparison, logs the acoustic postmortem ([prealpha_v0p1_postmortem.json](docs/alpha_v0p2_demodernized_pilot/prealpha_v0p1_postmortem.json)), and publishes `42` lossless-48 kHz-WAV-gated Alpha v0.2 tracks (`0` clipped) with explicit chord-free `.abc` scores and anti-modernity gating: **3** pilots (`7:05`), the **27-culture** archive (`67:10`, `27` modes, `10` meters `2/4..10/8`, `56..138 BPM`, passing **4/4** pre-registered lossless FLAC kill gates: `D1` KS minor `0.7784 -> 0.5901`, `p = 3.20e-07`, `24/27` lower; `D2` 351-pair chroma cosine `0.8915 -> 0.7579`; `D3` non-minor `b2+M3+#4` mass `3.07x`; `D4` `27/27` unclipped, min `96.0s`; `D5` honest frozen `YuE2-Vae` timbre ceiling `0.9957 -> 0.9953`), plus **2** 1st-century Bethlehem soundscapes (`6:04`, `75.29` & `92.34/100`), **3** attested Ancient War Chants (Sparta `81.21`, Athens `84.49`, Achaemenid Persia `82.30`, `7:05`), and **7** Medieval Tavern, Irish/Scottish, African & 1867 Plantation Work-Songs (`14:46`, `69.84..73.59/100`).
- **How to use it:** Listen and inspect scores in [Alpha v0.2 Pilot](docs/alpha_v0p2_demodernized_pilot/index.html), [Alpha v0.2 27-Culture Archive](docs/alpha_v0p2_full_archive/index.html), [Bethlehem 1st-Century Suite](docs/bethlehem_1st_century_suite/index.html), [Ancient War Chants](docs/ancient_war_chants_suite/index.html), and [Medieval Tavern & Work-Songs](docs/medieval_tavern_and_work_songs_suite/index.html), inspect [alpha_v0p2_27song_lossless_delta.json](docs/alpha_v0p2_full_archive/alpha_v0p2_27song_lossless_delta.json) and [alpha_v0p2_27song_lossless_delta.png](docs/alpha_v0p2_full_archive/alpha_v0p2_27song_lossless_delta.png), or A/B lossless 48 kHz FLAC masters via [Plato's Phonograph](https://atlas3dss.github.io/platos-phonograph/).

### 2. Modal-Physics Acoustic Codec S=0 Litmus (`4` Lossless 48 kHz 24-Bit Demos, `4/4` Gates PASS)

- **What breaks without it:** Frozen dense neural audio VAEs (like `YuE2-Vae` in `D5`) impose a modern 12-TET studio sheen that drifts pure historical tunings toward 12-TET (`400.17c`) and collapses distinct historical instrument timbres toward `1.0000` pairwise cosine.
- **What it does:** Publishes `4` lossless 48 kHz 24-bit physical modal-register synthesis and codec A/B demos (`54.3 s`, `0` clipped) passing **4/4** pre-registered gates ([modal_physics_codec_s0_20261218.json](docs/modal_physics_codec_s0/modal_physics_codec_s0_20261218.json)): Tuvan Khoomei/Sygyt isolates pure harmonics `n=6..12` `+20.07..+26.80 dB` (`+18.39 dB` over dense AE) plus Kargyraa `F0/2` (`+8.63 dB`); Renaissance Quarter-Comma Meantone (1523) holds `386.37c` (`0.0563c` error, `-32.93 dB` beat suppression vs 12-TET); 8 historical resonators preserve `0.3160` pairwise timbre cosine vs `0.3137` ground truth (`1380.23x` lower MSE, flipping dense `HOLE` to `RECOVERED_FLAT_MAP`); and lossless enforcement rejects `100%` lossy inputs (`0` clipped).
- **How to use it:** Open [docs/modal_physics_codec_s0/index.html](docs/modal_physics_codec_s0/index.html) to audition all 4 demos or inspect [modal_physics_codec_s0_20261218.json](docs/modal_physics_codec_s0/modal_physics_codec_s0_20261218.json) and [modal_physics_codec_s0_20261218.png](docs/modal_physics_codec_s0/modal_physics_codec_s0_20261218.png).

### 3. Pre-Alpha v0.1 Full-Length Ancient Songs, Sacred Lineages, & World Song Archive (`44` Song Renders, `0` Clipped)

- **What breaks without it:** Short spoken samples miss poetic meter, sung cadence, and sustained multi-verse phrasing across ancient and devotional vocal traditions, and deleting earlier baselines breaks reproducible before-and-after A/B comparisons.
- **What it does:** Preserves all `44` Pre-Alpha v0.1 full-length 48 kHz stereo song renders with `0` clipped samples across Track 24 (`7` ancient fable ballads, `23:18`), Track 25 (`5` Vedic Sanskrit & Sangam Tamil hymns, `17:08`), a Gujarati Pushtimarg Haveli Bhajan (`3:59`, `85.33/100`), Track 26 Livignasco Alpine folk (`3:00`), Track 27 Etruscan *Liber Linteus* chant (`3:17`, `54.37/100`), Track 28 Ancient World Archive Waves 1 to 4 (`27` songs, `79:17`, `27/27` non-truncated, top scores Classical Swahili `98.54`, Classical Armenian `97.65`, Classical Persian `97.18`, Classical Nahuatl `97.18`, plus logged native-Greek lyric caveat), and Track 29 Bengali Sacred Song (`2` published cuts covering *Charyapada*, *Gita Govinda*, *Chandi Path*, and Ramprasad Sen).
- **How to use it:** Open [docs/index.html](docs/index.html), [Track 24 Full Album](docs/track24_full_album/index.html), [Track 25 Vedic & Sangam](docs/track25_vedic_indian_songs/index.html), [Track 28 Ancient World Archive](docs/track28_ancient_world_archive/index.html), or [Track 29 Bengali Sacred Song](docs/track29_bengali_charyapada_song/index.html) locally or on GitHub Pages.

### 4. Full-Length Historical Cinema Music Videos (`3` Lip-Synced H3 Films)

- **What breaks without it:** Audio-only epic poetry drops visual historical context, synchronized bilingual subtitles, AV-locked instrument checks, and frame-by-frame shot verification.
- **What it does:** Locks `MiniMax-H3-Ref2VA` shots to 48 kHz stereo master audio for Old English *Beowulf* (`4:05`, `22` shots, 7th-century Sutton Hoo canon, zero horned helmets), Classical Sanskrit *The Kali Yuga* (`3:55`, `22` shots, Gupta/Ellora/Konark canon, Shots 02 & 09 patched with AV-locked bamboo bansuri flautist), and *Gujarati Pushtimarg Evening Haveli Bhajan* (`3:59`, `21` shots, `0` clipped, `85.33/100` audio), each shipping an inline 720p web stream and a 1080p 24fps Hugging Face master.
- **How to use it:** Watch inline in [docs/beowulf_cinema/index.html](docs/beowulf_cinema/index.html), [docs/kali_yuga_cinema/index.html](docs/kali_yuga_cinema/index.html), and [docs/gujarati_haveli_cinema/index.html](docs/gujarati_haveli_cinema/index.html), or download the 1080p masters from Hugging Face ([Beowulf 310.08 MB](https://huggingface.co/datasets/Atlas3D/ancient-fable-songs-and-yue2-ledger-rft/resolve/main/masters/BEOWULF_Old_English_Ballad_Full_H3_1080p_YouTube.mp4), [The Kali Yuga 284.70 MB](https://huggingface.co/datasets/Atlas3D/ancient-fable-songs-and-yue2-ledger-rft/resolve/main/masters/KALI_YUGA_Classical_Sanskrit_Full_H3_1080p_YouTube.mp4), [Gujarati Haveli Bhajan](https://huggingface.co/datasets/Atlas3D/ancient-fable-songs-and-yue2-ledger-rft/resolve/main/masters/GUJARATI_HAVELI_Madhurashtakam_Vaishnava_Jana_To_1080p_YouTube.mp4)).

### 5. Path A: `YuE2-3B` Verified-Ledger Music Gate & RFT LoRA Pilot

- **What breaks without it:** Raw single-take music generation varies widely in key stability, tempo accuracy, and symbolic score validity, and small SFT LoRAs can overfit without a held-out check to catch regressions.
- **What it does:** Scores takes with a deterministic music gate (key correlation, tempo error, symbolic ABC validity, vocal presence, zero clipping). Inference-time Best-of-3 selection proves an immediate lift on the 36-take harvest, while the 9-song single-shot RFT LoRA pilot logs an honest held-out mean null (`NULL_OR_NO_HELD_OUT_GAIN`) alongside Best-of-2 complementarity with Stock `YuE2-3B`.
- **How to use it:** Compare all `16` held-out Stock vs LoRA MP3s side by side in [docs/yue2_rft_ab_pilot/index.html](docs/yue2_rft_ab_pilot/index.html) or inspect the pilot adapter at [weights/yue2_verified_ledger_rft_pilot_v1/yue2_verified_ledger_rft_lora.safetensors](weights/yue2_verified_ledger_rft_pilot_v1/yue2_verified_ledger_rft_lora.safetensors).

### Opt-In Integration Hooks

Every file in this repository is plain HTML, MP3, MP4, PNG, ABC, JSON, safetensors, or SHA-256 text and works standalone in any browser or shell with zero vendor lock-in:

- **Standalone local verification:** Run `sha256sum -c SHA256SUMS.txt` (`252` tracked files) or inspect JSON/ABC artifacts under `docs/` and `weights/` with standard Python or shell tools.
- **Optional local inference (`atlas-ingine`):** Users evaluating local Apache-2.0 inference serving can inspect [`Atlas3DSS/atlas-ingine`](https://github.com/Atlas3DSS/atlas-ingine) separately; because this repository is strictly **CC BY-NC 4.0**, keep all files here isolated from commercial Apache-2.0 packages.
- **Optional omni-modal decision and verification tools (`omni`):** Users building local multimodal audit or custody pipelines can inspect [`Atlas3DSS/atlas-decision-966`](https://github.com/Atlas3DSS/atlas-decision-966) (omni-modal local decision cartridge and audio/text verifiers) and [`Atlas3DSS/atlas-omni-wallet`](https://github.com/Atlas3DSS/atlas-omni-wallet) (stateful hash-based authorization verification suite); standalone and opt-in with zero forced workflow and strict CC BY-NC 4.0 isolation.
- **Companion Repositories:** [`Atlas3DSS/platos-phonograph`](https://github.com/Atlas3DSS/platos-phonograph) (Apache-2.0 guide, pure-NumPy code, and 92-item gallery with lossless FLAC toggle) and [`Atlas3DSS/ancient-script-and-voice-manifold-open-log`](https://github.com/Atlas3DSS/ancient-script-and-voice-manifold-open-log) (Apache-2.0 spoken manifold maps and language-family LoRAs).

---

## Verification & Technical Record

### Collection Summary

| Collection | Items | Total Duration | Clipped Samples | Peak / Score | Synthesis Engine & Artifacts |
|---|---:|---:|---:|---:|---|
| Alpha v0.2 De-Modernized Pilot | 3 songs | 424.60 s (7:05) | 0 | 75.78 to 86.46/100 | Frozen `m-a-p/YuE2-3B` + explicit historical ABC + anti-modernity gate; [Player](docs/alpha_v0p2_demodernized_pilot/index.html), [Postmortem](docs/alpha_v0p2_demodernized_pilot/prealpha_v0p1_postmortem.json) |
| Alpha v0.2 De-Modernized Full 27-Culture Archive | 27 songs (+27 `.abc`, +27 JSON) | 4029.96 s (67:10) | 0 | 72.19 to 94.47/100 | Frozen `m-a-p/YuE2-3B` + `YuE2-Vae` (`27` modes, `10` meters, `56..138 BPM`, `4/4` lossless FLAC hard gates PASS); [Player](docs/alpha_v0p2_full_archive/index.html), [Delta JSON](docs/alpha_v0p2_full_archive/alpha_v0p2_27song_lossless_delta.json) |
| 1st-Century Bethlehem Historical Soundscape Suite (Alpha v0.2) | 2 movements (+2 `.abc`, +2 JSON) | 364.28 s (6:04) | 0 | 75.29 & 92.34/100 | Lossless 48 kHz WAV-gated Best-of-3 (Galilean Aramaic/Hebrew `5/8` + Parthian Middle Persian `7/8`); [Player](docs/bethlehem_1st_century_suite/index.html) |
| Ancient Recorded War Chants Suite: Sparta, Athens, Persia (Alpha v0.2) | 3 chants (+3 `.abc`, +3 JSON) | 424.52 s (7:05) | 0 | 81.21 to 84.49/100 | Lossless 48 kHz WAV-gated Best-of-3 (Dorian `2/4`, Mixolydian `5/8`, Double Harmonic `7/8`); [Player](docs/ancient_war_chants_suite/index.html) |
| Medieval Tavern, Irish/Scottish, African & 1867 Work-Songs Suite (Alpha v0.2) | 7 songs (+7 `.abc`, +7 JSON) | 885.52 s (14:46) | 0 | 69.84 to 73.59/100 | Lossless 48 kHz WAV-gated Best-of-3 (CB 196 Latin, Middle English, Irish, Scots, Swahili, 1867 *Slave Songs* #85/#31, Mandinka); [Player](docs/medieval_tavern_and_work_songs_suite/index.html) |
| Modal-Physics Acoustic Codec S=0 Litmus | 4 demos (48 kHz 24-bit FLAC/MP3) | 54.30 s (0:54) | 0 | `4/4` gates PASS | Physical modal resonators vs dense neural baseline (`+18.39 dB` Sygyt, `386.37c` Meantone, `1380.23x` lower resonator MSE); [Player](docs/modal_physics_codec_s0/index.html), [Report](docs/modal_physics_codec_s0/modal_physics_codec_s0_20261218.json) |
| Track 24 Full Ancient Fable Album (Pre-Alpha v0.1) | 7 songs | 1397.84 s (23:18) | 0 | -4.97 dBFS | `m-a-p/YuE2-3B` + `YuE2-Vae` (`ode_steps=28`); [Manifest](docs/track24_full_album/manifest.json) |
| Track 25 Vedic & Sangam Classical (Pre-Alpha v0.1) | 5 hymns | 1027.64 s (17:08) | 0 | -4.97 dBFS | `m-a-p/YuE2-3B` + `YuE2-Vae` (`ode_steps=28`); [Manifest](docs/track25_vedic_indian_songs/manifest.json) |
| Gujarati Pushtimarg Evening Haveli Bhajan (Pre-Alpha v0.1) | 1 song | 239.24 s (3:59) | 0 | 85.33/100 | `m-a-p/YuE2-3B`; [MP3](docs/gujarati_haveli_bhajan/gujarati_pushtimarg_madhurashtakam_vaishnava_jana_to_48k.mp3) |
| Track 26 Bonus Valtellina Livignasco Folk (Pre-Alpha v0.1) | 1 song | 180.00 s (3:00) | 0 | Not recorded | `m-a-p/YuE2-3B` (`elapsed_s: 465.12`); [MP3](docs/livignasco_folk_song/livignasco_alpine_folk_song_yue2.mp3), [Meta](docs/livignasco_folk_song/livignasco_song_meta.json) |
| Track 27 Bonus Etruscan *Liber Linteus* Chant (Pre-Alpha v0.1) | 1 song | 196.76 s (3:17) | 0 | 54.37/100 (Best-of-3) | `m-a-p/YuE2-3B` (`seed1_20262702`, `A_major`, `target_key_r=0.2938`, `bpm_err_pct=2.12`); [MP3](docs/etruscan_liber_linteus_chant/etruscan_liber_linteus_chant_yue2.mp3), [Selection](docs/etruscan_liber_linteus_chant/bestof3_selection.json) |
| Track 28 Ancient World Song Archive Waves 1 to 4 (Pre-Alpha v0.1) | 27 songs | 4757.24 s (79:17) | 0 | 33.09 to 98.54/100 | `m-a-p/YuE2-3B` + `YuE2-Vae` (`27/27` non-truncated, atomic exciters, honest native-Greek lyric caveat); [Player](docs/track28_ancient_world_archive/index.html), [Manifest](docs/track28_ancient_world_archive/manifest.json) |
| Track 29 Bengali Sacred Song (Pre-Alpha v0.1) | 2 cuts | 215.88 s + 232.00 s | 0 | 40.76 (`trunc=False`) / 91.45 (`trunc=True`) | `m-a-p/YuE2-3B` + `YuE2-Vae`; [Player](docs/track29_bengali_charyapada_song/index.html), [Manifest](docs/track29_bengali_charyapada_song/manifest.json) |
| *Beowulf* Full 4:05 H3 Cinema (22 Shots) | 1 video (1080p + 720p) | 244.88 s (4:05) | 0 | -15 LUFS | `MiniMax-H3-Image` + `MiniMax-H3-Ref2VA` (`steps=16`, `res_multistep`, 1080p `310.08 MB` SHA `020c3fad5210`, 720p `36.36 MiB`); [Manifest](docs/beowulf_cinema/beowulf_cinema_manifest.json), [YouTube Kit](docs/beowulf_cinema/YOUTUBE_UPLOAD_KIT.md) |
| *The Kali Yuga* Full 3:55 H3 Cinema (22 Shots, v2 Flute Lock) | 1 video (1080p + 720p) | 234.92 s (3:55) | 0 | `trunc=False` | `MiniMax-H3-Image` + `MiniMax-H3-Ref2VA` (Shots `02` & `09` patched w/ AV-locked bansuri flautist; 1080p `284.70 MB` SHA `a7bf15d9c424`, 720p `35.02 MiB` SHA `8715be543aa2`); [Manifest](docs/kali_yuga_cinema/kali_yuga_cinema_manifest.json), [AV Audit](docs/kali_yuga_cinema/av_instrument_lock_audit_post_patch.json), [YouTube Kit](docs/kali_yuga_cinema/YOUTUBE_UPLOAD_KIT.md) |
| *Gujarati Haveli Bhajan* Full 3:59 H3 Cinema (21 Shots) | 1 video (1080p + 720p) | 239.24 s (3:59) | 0 | 85.33/100 | `MiniMax-H3-Image` + `MiniMax-H3-Ref2VA` (`21` shots, 720p `32.04 MiB` SHA `dfa4cb8db72c`, 1080p SHA `dff6e4f5ee6e`); [Player](docs/gujarati_haveli_cinema/index.html), [Manifest](docs/gujarati_haveli_cinema/manifest.json) |
| Path A Held-Out Stock vs RFT-LoRA A/B | 16 MP3s (8 pairs) | 1850.08 s | 0 | -4.97 dBFS | Stock `63.842` vs LoRA `62.227` (`-1.615 pts`, `5W/0T/3L`, `NULL_OR_NO_HELD_OUT_GAIN`); [Report](docs/yue2_rft_ab_pilot/ab_eval_report.json) |

### Alpha v0.2 De-Modernized & Lossless 48 kHz FLAC Paired A/B Specs

- **Pre-Alpha v0.1 Modernity Path-Lock Postmortem ([prealpha_v0p1_postmortem.json](docs/alpha_v0p2_demodernized_pilot/prealpha_v0p1_postmortem.json), `schema_version: prealpha_v0p1_modernity_pathlock_postmortem_v1`):**
  - `status: ARCHIVED_PRE_ALPHA_V0P1_BASELINE`, `verdict: CONFIRMED_MODERNITY_PATHLOCK_PREALPHA_BASELINE`, `kv_or_seed_bleed_bug_found: false`, `n_songs_audited: 20` (Waves 1 to 3: `10 Dm`, `4 Em`, `4 Am`, `2 Cm`; `26/27` minor across all 4 waves).
  - Baseline acoustic lock: `tonic_aligned_chroma_cos_mean: 0.8837` (max `0.989`), `spectral_timbre_cos_mean: 0.9961`, `off_12tet_cents_median: 15.73`, `dissonance_m2_over_p5_median: 0.8309`, `spectral_flatness_noise_median: 0.00879`, near-zero major 3rd (`0.0442`) and tritone (`0.0462`).
- **Alpha v0.2 3-Song Extreme-Contrast Pilot (`docs/alpha_v0p2_demodernized_pilot/`, `424.60 s` / `7:05`, `0` clipped):**
  - `a02_p01_delphic_lydian_paean_5_8`: Delphic Paean to Apollo (F Lydian #4, `5/8`, `118 BPM`), winner `seed2` (`20264103`), score `86.461`, target mode cosine `0.9010`, tritone `#4` bin `0.3915`, max KS modern minor `0.4658`, `116.32 s` ([Selection](docs/alpha_v0p2_demodernized_pilot/p01_selection.json)).
  - `a02_p02_winchester_organum_quartal_dissonance`: Winchester Parallel Organum (`3/4`, `60 BPM`), winner `seed0` (`20264201`), score `83.239`, target mode cosine `0.8872`, `M2` clash `0.4771` + open `P5` `0.4685`, max KS modern minor `0.5989`, off-12-TET `18.69 cents`, `192.00 s` ([Selection](docs/alpha_v0p2_demodernized_pilot/p02_selection.json)).
  - `a02_p03_bhairav_hijaz_7_8_ritual_noise`: Dawn Bhairav & Hijaz Ritual (`7/8`, `132 BPM`), winner `seed2` (`20264303`), score `75.777`, target mode cosine `0.8711`, `M3` `0.2754` + `b2` `0.2389` + `b6` `0.2792`, spectral flatness `0.02716`, max KS modern minor `0.6819`, `116.28 s` ([Selection](docs/alpha_v0p2_demodernized_pilot/p03_selection.json)).
- **Alpha v0.2 Full 27-Culture Paired Lossless Delta ([alpha_v0p2_27song_lossless_delta.json](docs/alpha_v0p2_full_archive/alpha_v0p2_27song_lossless_delta.json), `schema_version: alpha_v0p2_vs_prealpha_v0p1_27song_lossless_delta_v2`, `primary_measurement_format: lossless_48khz_flac_from_pcm_wav`, `n_paired_songs: 27`, `all_hard_gates_passed: true`):**
  - Coverage: `27` distinct modes, `10` meters (`2/4`, `3/4`, `4/4`, `5/4`, `5/8`, `6/8`, `7/4`, `7/8`, `9/8`, `10/8`), `56..138 BPM`, scores `72.191..94.473/100`, total `4029.96 s` (`67:10`, min `96.00 s`, max `192.00 s`), `27/27` chord-free `.abc` scores under `docs/alpha_v0p2_full_archive/meta/`.
  - `D1_anti_modern_minor_drop` (`PASS`): KS 1982 modern minor median `0.7784 -> 0.5901` (paired median delta `-0.1615`, mean delta `-0.1906`, `24/27` lower, Wilcoxon `p = 3.2037e-07`).
  - `D2_inter_culture_chroma_diversification` (`PASS`): 351-pair tonic-aligned chroma cosine mean `0.8915 -> 0.7579` (delta `-0.1336`, alpha median `0.7513`, std `0.099`).
  - `D3_non_minor_interval_expansion` (`PASS`): combined `b2 + M3 + #4` mass `0.1653 -> 0.5076` (`3.07x`; `M3 0.0509 -> 0.1759`, tritone `0.0463 -> 0.1558`, `b2 0.0681 -> 0.1759`).
  - `D4_audio_health_and_coherence` (`PASS`): `27/27` unclipped, min duration `96.0 s`.
  - `D5_honest_codec_timbre_ceiling_diagnostic`: 20-band spectral timbre cosine stayed `0.9957 -> 0.9953` (delta `-0.0004`), isolating frozen `YuE2-Vae` studio-sheen ceiling (`off_12tet_cents` median `15.55 -> 17.05`, dissonance `0.6521 -> 0.7101`, spectral flatness `0.00975 -> 0.00975`).
  - **Lossless FLAC vs 192k MP3 Confound Audit (`n_tracks_audited: 54`):** `max_abs_delta_ks_minor: 0.1206`, `mean_abs_delta_flatness: 0.000234`, `max_abs_delta_off12t_cents: 0.04`, `flac_mean_12_22khz_ratio: 0.001008` vs `mp3_mean_12_22khz_ratio: 0.001047` (`103.94%`), confirming lossless 48 kHz WAV/FLAC measurement prior to projection.
- **Additional Alpha v0.2 Lossless-Gated Suites (`12` Songs, `0` Clipped):**
  - **1st-Century Bethlehem Suite (`docs/bethlehem_1st_century_suite/`, `364.28 s` / `6:04`):** Movement 1 *Bethlehem Night Watch: Miryam & Yosef* (G Levantine Adonai Malakh `5/8`, `76 BPM`, `75.289/100`, `172.28 s`, `ks_min=0.5470`, `mode_cos=0.8439`, [Selection](docs/bethlehem_1st_century_suite/json/bethlehem_01_selection.json)); Movement 2 *Procession of the Magi from the East* (D Double Harmonic `7/8`, `94 BPM`, `92.340/100`, `192.00 s`, `ks_min=0.4482`, `mode_cos=0.8925`, [Selection](docs/bethlehem_1st_century_suite/json/bethlehem_02_selection.json)).
  - **Ancient Recorded War Chants (`docs/ancient_war_chants_suite/`, `424.52 s` / `7:05`):** Sparta *Tyrtaeus Embateria* (E Ancient Dorian `2/4`, `116 BPM`, `81.207/100`, `139.68 s`, `ks_min=0.6041`, [Selection](docs/ancient_war_chants_suite/json/warchant_01_selection.json)); Athens *Aeschylus Persae 402 to 405* (G Mixolydian `5/8`, `126 BPM`, `84.489/100`, `159.96 s`, `ks_min=0.5551`, [Selection](docs/ancient_war_chants_suite/json/warchant_02_selection.json)); Achaemenid Persia *Darius Behistun & Mihr Yasht* (D Double Harmonic `7/8`, `134 BPM`, `82.303/100`, `124.88 s`, `ks_min=0.5522`, [Selection](docs/ancient_war_chants_suite/json/warchant_03_selection.json)).
  - **Medieval Tavern, Irish/Scottish, African & 1867 Plantation Work-Songs (`docs/medieval_tavern_and_work_songs_suite/`, `885.52 s` / `14:46`):** *In Taberna Quando Sumus* CB 196 (`G Mixolydian 6/8`, `124 BPM`, `71.904`, `137.68 s`, [Selection](docs/medieval_tavern_and_work_songs_suite/json/tavern_01_carmina_burana_in_taberna_selection.json)); *Bring Us in Good Ale* (`D Mixolydian 3/4`, `132 BPM`, `72.236`, `119.64 s`, [Selection](docs/medieval_tavern_and_work_songs_suite/json/tavern_02_middle_english_bring_us_in_good_ale_selection.json)); *An Cruiscin Lan & Preab san Ol* (`D Mixolydian 6/8`, `126 BPM`, `70.702`, `101.56 s`, [Selection](docs/medieval_tavern_and_work_songs_suite/json/tavern_03_irish_cruiscin_lan_preab_san_ol_selection.json)); Burns & *The Parting Glass* (`G Mixolydian 3/4`, `112 BPM`, `69.840`, `140.44 s`, [Selection](docs/medieval_tavern_and_work_songs_suite/json/tavern_04_scottish_burns_and_parting_glass_selection.json)); East African Swahili Endurance Cadence (`G Pentatonic 6/8`, `162 BPM`, `70.358`, `97.88 s`, [Selection](docs/medieval_tavern_and_work_songs_suite/json/work_05_east_african_running_and_endurance_chant_selection.json)); *Round the Corn, Sally* (1867 *Slave Songs* #85/#31, `C Pentatonic-Neutral 4/4`, `96 BPM`, `73.588`, `96.32 s`, [Selection](docs/medieval_tavern_and_work_songs_suite/json/work_06_sea_island_virginia_planting_work_song_1867_selection.json)); West African Mandinka *Kafo* Farming Chant (`F Pentatonic 6/8`, `144 BPM`, `73.157`, `192.00 s`, [Selection](docs/medieval_tavern_and_work_songs_suite/json/work_07_west_african_farming_hoe_song_mandinka_selection.json)).
- **Modal-Physics Acoustic Codec S=0 Litmus ([modal_physics_codec_s0_20261218.json](docs/modal_physics_codec_s0/modal_physics_codec_s0_20261218.json), `schema_version: modal_physics_codec_s0_v1`, `sample_rate_hz: 48000`, `all_4_gates_passed: true`):**
  - `MP_G1` (`PASS`): Tuvan Khoomei/Sygyt `110 Hz` drone (`mean_f0_std_hz: 0.0702`), harmonic partials `n=6..12` isolation `20.07..26.80 dB` (mean `23.38 dB` vs dense baseline `4.99 dB`, `+18.39 dB` gain), Kargyraa subharmonic `F0/2` ratio `+8.63 dB`.
  - `MP_G2` (`PASS`): Renaissance Quarter-Comma Meantone (1523) target `386.3137c`, modal codec measured `386.37c` (`0.0563c` error, vibrato RMS `2.927c`, `-43.993 dB` beat level, `32.93 dB` beat reduction vs 12-TET); dense prior baseline drifted to `400.171c` (`13.8573c` drift toward 12-TET, vibrato RMS `19.3c`).
  - `MP_G3` (`PASS`): `8` historical acoustic resonators (`andean_siku`, `armenian_duduk`, `chinese_guqin`, `greek_aulos`, `javanese_bonang`, `renaissance_meantone_choir`, `tuvan_sygyt`, `west_african_balafon`): modal codec pairwise 20-band timbre cosine `0.3160` vs ground truth `0.3137` (`modal_gt_cosine_alignment: 0.9995`, `modal_codec_mse: 6.2e-05`, `1380.23x` lower than dense `0.08572`, bounce class flipped `HOLE -> RECOVERED_FLAT_MAP`), whereas dense baseline collapsed pairwise timbre cosine to `1.0000`.
  - `MP_G4` (`PASS`): `lossy_rejection_rate: 1.0`, `total_clipped_samples: 0`, `4` lossless 48 kHz 24-bit FLAC exports (`13.3 s`, `16.8 s`, `14.0 s`, `10.2 s`), MP3 confound check `hf_preservation_mp3_pct: 94.98%`.

### Pre-Alpha v0.1 Track Listings (`48 kHz` Stereo, `0` Clipped)

- **Track 24 Full Album (`docs/track24_full_album/manifest.json`, `schema_version: track24_ancient_fable_full_album_yue2_v1`):**
  - *Beowulf* opening lines 1 to 25 (Old English, `244.88 s` / `4:05`)
  - *Van den vos Reynaerde* (East Flemish Middle Dutch, `166.12 s` / `2:46`)
  - Tang Dynasty *Qieyun* Classical Poetry Suite (Li Bai, Wang Zhihuan, Meng Haoran, Wang Wei; `167.56 s` / `2:48`)
  - Old Javanese *Kawi* & 683 CE Srivijaya Epic Suite (`245.16 s` / `4:05`)
  - Old Norse *Poetic Edda* Skaldic Epic (`203.44 s` / `3:23`)
  - *Pangur Ban* Complete Monastic Ballad (Old Irish, `190.72 s` / `3:11`)
  - Old Occitan Troubadour *Canso* Complete (William IX of Aquitaine, `179.96 s` / `3:00`)
- **Track 25 Vedic & Sangam Hymns (`docs/track25_vedic_indian_songs/manifest.json`, `schema_version: track25_vedic_indian_songs_yue2_v1`):**
  - *Rigveda 10.129* Nasadiya Sukta, Hymn of Creation (`250.56 s` / `4:11`)
  - *Rigveda 1.1* Agni Sukta, Opening Hymn of the Rigveda (`239.32 s` / `3:59`)
  - *Brihadaranyaka Upanishad 1.3.28* Asato Ma Sadgamaya Shanti Mantra (`198.24 s` / `3:18`)
  - Sangam Old Tamil *Purananuru 192 & Tirukkural* Classical Lyric (`184.64 s` / `3:05`)
  - *Bhagavad Gita 2.47 to 2.48 & Kalidasa Meghaduta* Classical Sanskrit Suite (`154.88 s` / `2:35`)
- **Track 28 Ancient World Song Archive (`docs/track28_ancient_world_archive/manifest.json`, `schema_version: track28_ancient_world_archive_v4`, `27/27` `abc_truncated: false`, `4757.24 s` / `79:17`):**
  - Wave 1 (`7` songs): Ancient Greek Seikilos Epitaph & First Delphic Paean (`201.48 s`, `80.42`, native-Greek lyric caveat logged), Hurrian Hymn No. 6 to Nikkal (`149.68 s`, `56.09`), Akkadian *Epic of Gilgamesh* (`181.92 s`, `54.49`), Middle Egyptian *Harper's Song of Pharaoh Intef* (`139.20 s`, `52.25`), Early Middle English *Sumer Is Icumen In* (`124.96 s`, `70.18`), Sumerian Enheduanna *Nin-me-shara* (`189.12 s`, `41.46`), Archaic Finnic *Kalevala* Runo 1 (`193.36 s`, `45.06`).
  - Wave 2 (`6` songs): Classical Persian Ferdowsi *Shahnameh* & Hafez Ghazal 1 (`186.72 s`, `97.18`), Classical Andalusian Arabic *Lamma Bada Yatathanna* (`141.48 s`, `50.62`), Classical Armenian Grabar *Song of the Birth of Vahagn* (`149.96 s`, `97.65`), Heian Classical Japanese *Kokinshu* & *Iroha Uta* (`214.72 s`, `33.09`), Early Old Welsh *Y Gododdin* of Aneirin (`161.12 s`, `75.05`), Medieval Latin *Codex Buranus* (`219.04 s`, `86.63`).
  - Wave 3 (`7` songs): Classical Ge'ez *Qene & Zema* (`189.12 s`, `45.50`), Classical Swahili *Al-Inkishafi* (`175.68 s`, `98.54`), Middle Mongolian *Secret History of the Mongols* (`198.88 s`, `53.18`), Classical Tibetan *Songs of Jetsun Milarepa* (`147.60 s`, `92.19`), Middle Georgian Rustaveli *The Knight in the Panther's Skin* (`204.96 s`, `43.88`), Galician-Portuguese *Cantiga de Santa Maria #100* (`152.00 s`, `93.81`), Old Korean *Silla Hyangga Suite* (`163.16 s`, `93.28`).
  - Wave 4 (`7` songs): Old Turkic Orkhon Inscriptions of Kul Tigin (`192.12 s`, `49.18`), Classical Khmer *Angkor Reamker & Chbap* (`192.52 s`, `68.41`), Old East Slavic *Tale of Igor's Campaign* (`177.84 s`, `36.27`), Middle High German Walther von der Vogelweide *Palastinalied* (`221.44 s`, `91.10`), Classical Inca Quechua *Harawi & Hymn to Wiracocha* (`210.68 s`, `52.67`), Archaic Baltic Lithuanian *Daina* (`121.12 s`, `73.34`), Classical Nahuatl Nezahualcoyotl *In Xochitl In Cuicatl* (`157.36 s`, `97.18`).
- **Track 29 Bengali Sacred Song (`docs/track29_bengali_charyapada_song/manifest.json`, `schema_version: track29_bengali_charyapada_lineage_v1`):**
  - *Charyapada* (c. 900 CE), Jayadeva *Gita Govinda* (c. 1170 CE), *Chandi Path*, and Ramprasad Sen: natural-ending winner `seed1_20262902` (`215.88 s` / `3:36`, `40.755/100`, `E_minor`, `abc_truncated: false`, `0` clipped) paired with high-raga cut `seed2_20262903` (`232.00 s` / `3:52`, `91.45/100`, `D_minor`, `abc_truncated: true`, `0` clipped).
- **Bonus & Devotional Tracks:**
  - Gujarati & Kutchi Pushtimarg Evening Haveli Bhajan: *Vakratunda*, *Madhurashtakam* & *Vaishnava Jana To* (`239.24 s` / `3:59`, Verified-Ledger `85.33/100`, `0` clipped)
  - Track 26 Bonus: Traditional Valtellina Alpine Folk Song sung in Livignasco (`id: livignasco_alpine_folk_song_yue2`, `180.00 s` / `3:00`, `4.12 MiB`, `clipped_samples: 0`)
  - Track 27 Bonus: Etruscan *Liber Linteus* & *Pyrgi* Sacred Ritual Temple Chant (`id: seed1_20262702`, `196.76 s` / `3:17`, Best-of-3 winner `54.368/100` vs `29.0`/`29.0` truncated candidates, `clipped_samples: 0`, zero surviving Etruscan musical notation)

### Path A Verified-Ledger Music Gate & RFT LoRA Specs

- **Deterministic Music Gate (`ab_eval_report.json`, `schema_version: yue2_verified_ledger_rft_ab_report_v1`):** 24-key Krumhansl-Schmuckler chroma correlation, onset-autocorrelation tempo error, symbolic ABC score validity, vocal-band spectral presence, and zero-clip dynamics.
- **Training Harvest (`train_manifest.json`, `schema_version: yue2_verified_ledger_rft_lora_train_v1`):** `36` candidate takes (`12` songs x `3` seeds). Stock Pass@1 mean `58.896`; Best-of-3 across all 12 songs `70.180` (`+11.284 pts`); `9` gated winners (`>= 60.0`, `clip=0`) mean `75.137` (`+16.241 pts`).
- **Adapter Spec (`weights/yue2_verified_ledger_rft_pilot_v1/yue2_verified_ledger_rft_lora.safetensors`):** AR-only LoRA (`rank=8`, `alpha=16.0`, `dropout=0.05`, layers `16..27`, `q_proj/v_proj/o_proj/up_proj/down_proj`, `nar_touched: false`, `lm_head_touched: false`, `opt_steps_completed: 90`, `elapsed_s: 334.73`, `120` tensors, `2654208` params, `5321408` bytes / `5.32 MB`, SHA-256 `a7695565f41711c0856598a59a0e029da03e9d48dc3b19a897c656fb3ef25f0f`).
- **Held-Out 8-Pair Evaluation (`ode_steps=28`, identical seeds, `8/8` valid ABC, `8/8` unclipped):**
  - `lora_scale=1.0`: Stock mean `63.842` vs LoRA mean `62.227` (`-1.615 pts`, verdict `NULL_OR_NO_HELD_OUT_GAIN`, `5W/0T/3L`, median `+2.980 pts`; unseen Old English *The Seafarer* `+9.01` and `+10.48`, unseen Tang Wang Wei `93.50/100`, offset by `-14.09` on *Rigveda Savitri/Gayatri* seed0 and `-24.22` on Tang Wang Wei seed0).
  - `lora_scale=0.35` ablation ([ablation_scale035_summary.json](docs/yue2_rft_ab_pilot/ablation_scale035_summary.json)): LoRA mean `60.619` (`-3.224 pts`, median `+0.406 pts`, `4W/1T/3L`), confirming SFT-only on 9 winners requires negative contrast (DPO/GRPO) at scale (`>= 150` trajectories).
  - Best-of-2 complementarity (`max(Stock, LoRA 1.0)` per pair): held-out mean `67.491` (`+3.649 pts` over Stock).

### Reproducible Integrity Verification

Verify all `252` tracked files from the repository root (`docs/track24_full_album/SHA256SUMS.txt` (`9` files) and `docs/track25_vedic_indian_songs/SHA256SUMS.txt` (`12` files) also pass inside their directories):

```sh
sha256sum -c SHA256SUMS.txt
```

- **Root Checksums:** [`SHA256SUMS.txt`](SHA256SUMS.txt)
- **License & Attributions:** [`LICENSE`](LICENSE) and [`ACKNOWLEDGEMENTS.md`](ACKNOWLEDGEMENTS.md)
- **Companion Repositories:** [`Atlas3DSS/platos-phonograph`](https://github.com/Atlas3DSS/platos-phonograph) and [`Atlas3DSS/ancient-script-and-voice-manifold-open-log`](https://github.com/Atlas3DSS/ancient-script-and-voice-manifold-open-log)

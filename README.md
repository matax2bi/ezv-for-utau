# ezv_for_utau (ezresampler)

**English** | [한국어](README.ko.md)

A **neural-vocoder UTAU resampler** for OpenUtau's classic renderer.
Notes are rendered by the EZSing **pc-ansf-next** vocoder (the same
engine as [ezv_for_diffsinger](https://github.com/matax2bi/ezv-for-diffsinger)
v2.0) instead of WORLD-family synthesis — with ordinary UTAU voicebanks
(CV / VCV / CVVC), no retraining, no conversion.

> Part of the **EZSing** project.
> Freeware — **rendered audio is royalty-free, commercial use OK.**
> The resampler itself: no selling/bundling, no redistribution, no
> modification. See `LICENSE.txt`.

## What it does

- **Neural rendering for classic voicebanks**: analysis features are
  extracted from the voicebank wav (using the bank's own `.frq` for
  voicing when present) and re-synthesized by an additive-harmonic
  neural vocoder — true pitch control, clean high notes, natural
  breath component.
- **CPU realtime**: no GPU required. A resident render server keeps
  the model warm; per-source analysis is cached (`.ezv.npz`), so
  renders get fast from the second pass.
- **Sample-exact note lengths & phase-warmed note heads**: designed
  against the classic click/pop pitfalls of frame-grid vocoders at
  CVVC note boundaries.

## Install (OpenUtau)

1. Download `ezresampler_v1.0.zip` from
   [Releases](https://github.com/matax2bi/ezv-for-utau/releases) and
   unzip it.
2. Copy the whole `ezresampler` folder into OpenUtau's `Resamplers`
   folder: `OpenUtau/Resamplers/ezresampler/`
3. Restart OpenUtau → set the track renderer to **CLASSIC** and pick
   **ezresampler** as the resampler.
4. Render. On the first render a server console window opens and loads
   the model (tens of seconds, once). It stays resident afterwards —
   closing it is fine, it restarts on the next render.

## Flags

| Flag | Range | Default | Meaning |
|------|-------|---------|---------|
| `P`  | 0–100 | 86      | Normalize / peak compressor — wired to OpenUtau's built-in `norm` expression, same formula and default as the built-in worldline resampler. `P0` keeps the original sample level. |

## Tips

- `.frq` files (present in most banks) are used as-is for
  voiced/unvoiced decisions; without them an automatic analysis
  (harvest) fallback is used.
- Output sounds stale after updating? OpenUtau `Tools → Clear Cache`.
- Render fails? Check `ezresampler_server.log` in the `server` folder.

## Requirements

Windows x64. No GPU needed (realtime CPU rendering).

## Training data

The bundled vocoder was trained using the **"Multi-timbre Guide Vocal
Data"** and **"Multi-singer Singing Data"** datasets from
[AI Hub](https://www.aihub.or.kr) (aihub.or.kr), built with the support
of the Ministry of Science and ICT (MSIT) of Korea and the National
Information Society Agency (NIA).

## Known limitations · Roadmap

- Long sustained notes stretch the vowel linearly (no loop mode yet).
- Flag coverage is minimal (`P` only) — `g`-style flags are planned.
- Millisecond-scale plosive attack edges are still softened by frame
  resolution (shared with the DiffSinger edition; improvements planned).

---

(c) 2026 TABI — see LICENSE.txt. 한국어 안내는 README.ko.md 참고.

# Faltwerk — an MIT 4DGS streaming codec, assessed as our delivery layer

> Part of Research-docs v7. Research pass 2026-11-26, triggered by a LinkedIn post (owner's screenshot) showing a 4DGS stream of the N3DV "flame steak" scene next to QUEEN at 150.2 Mbit/s, captioned "non-commercial, research only" [registry FW-12, FW-14]. Read first-hand via the GitHub API: README, LICENSE, THIRD_PARTY, recipe and benchmark docs. Verdicts live in [CLAIMS_REGISTRY.md](CLAIMS_REGISTRY.md) section FW. **This is the first 4DGS compression path we have found whose code is commercially usable.** QUEEN and the Inria-derived codecs are not [registry LB2-4, LB2-5].

## 1. Answers to the owner's three questions

| Question | Answer |
|---|---|
| Is there code? | **Yes** — codec, trainer, recipe, WebGPU player, tests, all public [registry FW-1, FW-7] |
| Can we use it? | **Yes, commercially** — plain MIT [registry FW-2]. "Non-commercial" in the post is about the N3DV benchmark data, not the code [registry FW-14]. Two open points: method patents (counsel) and young code [registry FW-15, FW-16] |
| Are there weights? | **No, and none are needed** — Faltwerk optimises each scene and then encodes it; the "weights" are the trained scene itself [registry FW-3]. QUEEN also has no universal weights and its code is NC [registry FW-13] |

## 2. What it is

- Every splat attribute (position, rotation, scale, opacity, colour) is a curve with a few knots per 32-frame section; each section can be a key → seeking works [registry FW-4].
- Three inputs [registry FW-5, FW-6]: (a) forward-facing multi-camera video (N3DV style); (b) **matted multi-camera rig + one 3DGS PLY per frame as "teacher"** — our human-capture case; (c) animated meshes → splats with no training.
- `--rate-target` fits the stream to a delivery bitrate (web, headset) [registry FW-8].
- WebGPU player with comparison view and WebXR [registry FW-7].

## 3. Numbers (authors', not reproduced)

| | PSNR dB | Mbit/s | ≈ GB/min |
|---|---|---|---|
| Faltwerk v0.5, N3DV mean of 6 scenes [registry FW-9] | 32.33 | 41.93 | 0.31 |
| Faltwerk v0.5, flame_steak [registry FW-9] | 34.47 | 34.27 | 0.26 |
| QUEEN, ≈0.7 MB/frame [registry LB2-13a, FW-12] | — | ≈150–170 | ≈1.1–1.3 |
| Our landing promise "<1 GB/min" [registry FW-11] | — | ≈133 | 1.0 |

Sources: [registry FW-9, FW-11, FW-12, LB2-13a]. Rates are all bytes incl. key section. Cross-method comparison is the post author's, not a protocol-matched one [registry FW-12].

**Consequence for LANDING-SYNC:** the "<1 GB/min" target is now backed by a *commercially usable* open codec running ≈3× under it on a standard benchmark [estimate | 133 ÷ 41.93 ≈ 3.2]. Still a target for our content until E-09 measures it on a human take.

## 4. Where it plugs into Shramko-Human-4D

1. **Export node / delivery format.** Our 4DGS output (per-frame 3DGS PLY fitted to the matted rig) is exactly Faltwerk's "rig + teacher" input [registry FW-5]. Encode → `.falt` → stream. Replaces "PLY sequence", the heavy format we promised to beat.
2. **Visualization node and landing demo.** The TypeScript WebGPU player is MIT: embed it in the ComfyUI preview and on comfyui-4dgs-volumetric-node.eu; WebXR covers the "Meta Quest" promise in a browser [registry FW-7 | hypothesis: test on Quest 3 browser].
3. **Avatar path without training.** The mesh source turns an animated body mesh (e.g. an SMPL-X-driven avatar from Variant 2) into a stream directly [registry FW-6 | hypothesis: check that our avatars export as meshes].
4. **Rate tiers.** One take → several `--rate-target` streams (phone / desktop / headset) [registry FW-8].
5. **Collaboration.** Co-developer James Kane is the person already on our outreach list (section K, unmerged branch): the open question there — "how his player stores frames" — is answered by this repository [registry FW-1].

## 5. Risks

- **Young code:** one month old, 49 stars, one main author; Linux-tested; bitstream spec in German [registry FW-1, FW-10, FW-16]. Pin a commit, keep a fork.
- **Constants tuned on one scene per source** — the rig recipe has never seen our GoPro takes [registry FW-16].
- **No teacher → no rig recipe** [registry FW-5]: with 2 cameras we must first produce per-frame 3DGS ourselves (Variant 1 pipeline).
- **Methods from NC-coded papers** (3DGS, 3DGS-MCMC) re-implemented; copyright clean per authors, patents unchecked [registry FW-15].
- **N3DV streams** are NC — never use them in demos or marketing [registry FW-14].
- **Training time** ~3–5 h per 300 frames on consumer GPUs [registry FW-10]; on the RTX 6000 Pro unknown [hypothesis | E-09].

## 6. Next step

Experiment **E-09** in [MVP-0-EXPERIMENT.md](MVP-0-EXPERIMENT.md): one E-01 take → Faltwerk rig recipe → Mbit/s, PSNR on a held-out camera, playback on desktop and Quest browser.

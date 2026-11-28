# WorldLatent — one latent for RGB, depth and camera, assessed for the video → 4DGS human pipeline

> Part of Research-docs v7. Research pass 2026-11-28, five days after v1 appeared on arXiv [registry WL-1]. Read first-hand: the arXiv abstract page, the full arXiv HTML (downloaded and searched as text) and the project page. Verdicts live in [CLAIMS_REGISTRY.md](CLAIMS_REGISTRY.md) section WL. **WorldLatent is a video diffusion model that reads or writes RGB, depth and camera rays together. It outputs no Gaussians, was not built for people and takes one uncalibrated camera** [registry WL-10, WL-11]. **No code, no weights and no licence were found** [registry WL-2]. Its value for us is a design pattern on the backbone we already picked (Wan 2.1), not a component.

## 1. Verdict in one table

| Possible use | Verdict | Why |
|---|---|---|
| Use it today | **NO — nothing to run** | no repository, checkpoint or licence on the project page or in the paper [registry WL-2] |
| Depth and camera front-end for our takes | **NO** | it does not beat its own teacher DA3-Giant on pose, and trails VGGT on ScanNet [registry WL-8]; clips are 17 frames at 512 × 512 [registry WL-5]; for a fixed rig, board calibration stays the reference (E-07) |
| Fused RGB + depth + ray latent as the tokenizer of Variant 2 and 3 | **YES, as experiment E-10** | same backbone family as our plan (Wan 2.1 VAE and DiT, Apache-2.0) [registry WL-3, WL-5, LB2-11]; geometry comes at the token cost of RGB alone [registry WL-4] |
| Dataset format: ship per-camera depth and Plücker rays with every take | **YES, cheap, do it in the export spec** | this class of model trains on exactly that triple, and 79.4 % of WorldLatent's data had only pseudo-labels from a teacher [registry WL-6]; ours would be measured multi-view geometry [hypothesis | confirm with the E-01 take] |
| Depth-conditioned re-rendering (new clothes, new look, same motion) as a ComfyUI feature | **IDEA, not with this model** | the task exists and works in the authors' videos [registry WL-7]; nothing is released, so any build uses other open depth-control models [hypothesis | separate pass on open Wan depth-control weights and their licences] |
| Faithful replay product (Variant 1) | **NO** | a generator re-imagines pixels; the fused VAE alone loses 2.9 dB against the RGB-only VAE [registry WL-4] |
| Commercial track | **UNKNOWN for the model, CLEAN for a re-implementation on Wan 2.1** | paper text is under the plain arXiv licence, not CC BY [registry WL-1]; ideas may be re-implemented, text and figures may not be copied; patent status not checked [hypothesis | add to the single counsel review of LEGAL-LICENSING §4] |

## 2. What it is (authors' description)

- **Stage 1, WorldVAE.** Four copies of the Wan 2.1 VAE encode RGB, depth, ray directions and ray moments. Encoders stay frozen; decoders and a small fusion transformer (DPT) are trained [registry WL-3]. Result: one latent grid with 32 channels and the same token count as the RGB-only VAE [registry WL-4].
- **Stage 2, one diffusion model.** All parameters of Wan2.1-T2V-14B are fine-tuned to denoise that latent [registry WL-5]. What is given decides the task: RGB given → depth, point cloud, camera; nothing given but text → video with geometry; depth and text given → restyled video with the same structure [registry WL-7].
- **Missing inputs are masked tokens,** trained by random modality masking, so partial inputs work by construction [registry WL-7].
- **The latent splits linearly:** a ridge projection onto the original Wan RGB latent explains it with R² = 0.96 [registry WL-9]; the remaining half carries depth and camera. The evidence for "geometry half is style-invariant" is visual only [registry WL-9].

## 3. What the evidence supports — and what it does not

- **Perception is "comparable", not best.** Sintel: best δ1 of all methods, but worse AbsRel and rotation error than DA3-Giant [registry WL-8]. ScanNet: rotation error 2.66° against 1.07° for VGGT [registry WL-8]. The authors' own word is "comparably" [registry WL-8].
- **Depth is evaluated after scale-and-shift alignment** [registry WL-8]; the paper calls VAE round-trip depth "metric" in one sentence, and never shows metric output of the generator [registry WL-10]. Treat scale as unknown.
- **People:** no human benchmark, no human-centric training set named as such; people appear as scene content (egocentric and manipulation videos, one "multi-human tracking" figure) [registry WL-11]. Faces, hands, hair: no evidence at all.
- **Length and resolution:** 17 frames at 512 × 512 per clip [registry WL-5]. A 10-second take at 30 fps is 300 frames [estimate | 10 × 30] → 18+ windows with stitching, which the paper does not address [estimate | 300 ÷ 17 ≈ 17.6].
- **Cost of the fused latent:** PSNR 35.13 → 32.23 dB and LPIPS 0.126 → 0.184 against the RGB-only VAE on the same test [registry WL-4]. For a product judged on faces this is a real price, measured in E-10 on our own footage.
- **Scale of training:** 256 TPU accelerators, 108k steps, about 1.4M clips for the 14B model [registry WL-5, WL-6]. The 1.3B ablations exist, their compute is not broken out [registry WL-12]. This is Variant 3 money, not Variant 2.
- **Authors' own limit:** validated "at a moderate scale"; whether more scale helps is open [registry WL-12].

## 4. Licensing

| Component | Status | Commercial track? |
|---|---|---|
| Code and weights | not found [registry WL-2] | unknown; first author's internship project at Google, release not promised [registry WL-1, WL-2] |
| Parent models | Wan 2.1 VAE and Wan2.1-T2V-14B [registry WL-3, WL-5]; Wan 2.1 is Apache-2.0 [registry LB2-11] | ✅ for our own re-implementation |
| Teacher labels | DA3-Giant pseudo-labels on most training clips [registry WL-6] | DA3-Giant licence NOT read here [hypothesis | read it before using DA3 labels in anything sold] |
| Training videos | Kinetics-600, OpenVid-1M, Ego-Exo4D, Waymo Open and others [registry WL-6] | terms not read; irrelevant unless weights ship |
| Paper text | arXiv perpetual non-exclusive licence [registry WL-1] | ideas yes, copying text or figures no |

**Policy:** WorldLatent is a watch item with no gate on our roadmap. Nothing in README, landing or dataset text may cite it as a capability of ours [LANDING-SYNC.md | registry N-6].

## 5. Where it helps us (ranked)

1. **Dataset format now.** Every take we capture should export, per camera and per frame, a depth map and Plücker ray maps rendered from our own multi-view fit, next to RGB. Cost: a render pass we already need for QA [hypothesis | measure storage per take in E-01]. It makes the dataset directly consumable by this whole model class (WorldLatent, and the Wan-based geometry models it cites), and ours would carry multi-view-consistent geometry of people, the thing their mix lacks [registry WL-6, WL-11].
2. **A "HumanVAE" for Variant 2/3.** Variant 2 already fine-tunes Wan 2.1 1.3B with PRoPE camera encoding [registry N-7]. WorldLatent shows the alternative on the same family: put rays and depth into the latent itself, at no extra tokens [registry WL-4]. For back-view synthesis this means the model emits depth for the unseen side together with its pixels, which is the supervision the 4DGS fit lacks there [hypothesis | E-10 arm b].
3. **Camera as input, not output.** We know our cameras. Modality masking lets rays be given and RGB + depth be generated [registry WL-7] — the paper lists only RGB-only, text-only and depth + text settings; "rays given" is our extension [hypothesis | E-10].
4. **Cheap diagnostic.** The ridge-projection split [registry WL-9] is a ten-line test for any fused latent we train: if appearance and geometry do not separate, the fusion is not doing its job [hypothesis | part of E-10 report].
5. **Re-dress and relight on top of a captured performance.** Depth from our 4DGS → restyled video → back into a 4DGS fit. A product idea for the ComfyUI nodes, to be assessed with open depth-control weights, with the EU AI Act labelling duty that FLUX3-SPLIT-VIEW.md already notes for generated people [hypothesis | separate pass].

## 6. Next step

Experiment **E-10** in [MVP-0-EXPERIMENT.md](MVP-0-EXPERIMENT.md): train only the WorldVAE-style fusion (frozen Wan VAE encoders) on human multi-view data and measure what it costs on faces. It needs no release from the authors. Point 1 of §5 goes into the export spec of E-01 without waiting for anything.

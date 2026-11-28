# MoGe-4D — dense 4D reconstruction and tracking, assessed for the capture → 4DGS pipeline

> Part of Research-docs v7. Research pass 2026-11-26, two days after v1 appeared on arXiv [registry M4D-1]. Read first-hand: the arXiv abstract, the full arXiv HTML and the project page. Verdicts live in [CLAIMS_REGISTRY.md](CLAIMS_REGISTRY.md) section M4D. **MoGe-4D outputs metric point maps, camera poses and dense 3D trajectories for every pixel — no appearance, no Gaussians.** It is a front-end and a labeller for our pipeline, not an avatar method. **Nothing is released yet: no code, no weights, no data, no licence** [registry M4D-2].

## 1. Verdict in one table

| Possible use | Verdict | Why |
|---|---|---|
| Use it today | **NO — nothing to run** | code and RigIDTrack data "under compliance review" [registry M4D-2] |
| Dense 3D tracks as the motion prior for fitting 4DGS from 2 GoPros or a single phone | **YES, as experiment E-08 once weights appear** | per-pixel trajectories in metric scale are exactly the missing input for a sparse-view deformation fit [registry M4D-4, M4D-7] |
| Replace the MegaSaM + 2D-tracker chain in the NC zero-training track (6.16) | **LIKELY, after E-08** | one forward pass gives depth, pose and tracks; on Panoptic Studio people it beats 4RC, Open-D4RT and V-DPM [registry M4D-12] |
| Commercial track (labels in the sold dataset, inside a product) | **UNKNOWN** | weights licence unknown; MoGe-1/2 code precedent is MIT, but the training mix includes driving and indoor sets whose terms we have not read [registry M4D-3, M4D-16] |
| Faces and hands | **NO** | authors call them out of scope [registry M4D-10] |
| RigIDTrack idea (affine bodies) for our own synthetic data and label storage | **YES, as a method to re-implement** | idea is in a CC BY 4.0 paper; our own Blender generator with our own assets stays commercially clean [registry M4D-14, M4D-15] |

## 2. What it is (vendor-verified)

- One query "source frame i → target time j" returns two point maps: in the world frame of i and in the camera of j. Relative pose falls out in closed form; depth, registration and tracking are the same query with different (i, j) [registry M4D-4].
- A 1B+ context encoder reads the clip once and is cached; an 80M query encoder decodes at any resolution on demand [registry M4D-5]. Three variants: DINOv2, V-JEPA 2.1, VGGT-Ω initialisation [registry M4D-6].
- Metric scale is predicted by a head, not assumed [registry M4D-7].
- Runtime figure is for an A100, 32 frames at 518×336 [registry M4D-8].

## 3. What the evidence supports — and what it does not

- **People:** the only human benchmark is Panoptic Studio. World-space AUC 88.03–89.00 against 82.26–83.52 for the three strongest 4D baselines [registry M4D-12]. Caveat: that ground truth is itself a dynamic-Gaussian reconstruction, i.e. pseudo-GT from our own method family [registry M4D-11].
- **Length:** trained on ≤32-frame clips; hundreds of frames are "a probe, not a deployment mode" [registry M4D-9]. A 10-second take at 30 fps is 300 frames [estimate | 10 × 30] → windows with overlap and stitching are our job.
- **Resolution:** 518×336 test input [registry M4D-8] — body-level motion, not cloth wrinkles or fingers [hypothesis | E-08 measures].
- **Camera pose:** the paper claims it "matches" dedicated 3D models in reconstruction, not that it beats them [registry M4D-1 | abstract]; for a fixed rig, board calibration stays the reference (E-07).

## 4. Licensing

| Component | Status | Commercial track? |
|---|---|---|
| Code | not released [registry M4D-2] | unknown |
| Weights | not released; three backbones with different parents [registry M4D-6] | unknown — DINOv2 variant is the only one with a known permissive parent |
| Training data | Waymo, Argoverse 2, ScanNet++, ARKitScenes, DL3DV, own RigIDTrack, … [registry M4D-16] | terms not read; provenance risk even if weights ship as MIT |
| Paper text and ideas | CC BY 4.0 [registry M4D-1] | ✅ re-implementation of the RigIDTrack idea is fine |

**Policy until release:** MoGe-4D is a watch item. On release, read the weight licence and the data terms before E-08; until then it is NC-track only, like MegaSaM [registry N-11, N-12].

## 5. Where it could help us (hypotheses, ranked)

1. **Motion prior for the 2-camera fit.** The hardest part of 4DGS from two GoPros is the unseen side moving consistently. Dense metric tracks of the visible surface constrain the deformation field (Gaussians must follow tracks) — a loss term, not a new architecture [hypothesis | E-08].
2. **Monocular capture (one phone) for Variant 1.** Depth + pose + tracks from one pass is the zero-training front-end that 6.16 assembled from three separate models [hypothesis | E-08 second arm].
3. **Automatic labels for our dataset.** Per-take 3D tracks as an extra annotation layer — only if the weight licence allows commercial derivatives [hypothesis | licence gate first].
4. **Our own RigIDTrack-style synthetic set.** Blender + our licensed human assets → RGB, depth, body-ID maps with exact trajectories at ~34 KiB/frame for single-object scenes [registry M4D-14]; a clean pretraining set for Variant 3 [hypothesis | cost it in VARIANT-3 before building].
5. **QA:** compare trajectories implied by our 4DGS with MoGe-4D tracks to flag drift and popping [hypothesis | after E-08].

## 6. Next step

Experiment **E-08** in [MVP-0-EXPERIMENT.md](MVP-0-EXPERIMENT.md), gated on the release. Until it reports, no README, landing or dataset text may mention MoGe-4D-derived tracks [LANDING-SYNC.md | registry N-6].

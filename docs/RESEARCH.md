# Research notes

Measured facts that explain why the fit works the way it does. Raw numbers: `app/qa/bench/*.json`.

## EFM sliders work on High Poly Head

An earlier claim said they are inert there. It is wrong: `FaceForge.Core.Tests --morphs` reports `Complete: false`
because `High Poly Head.bsa`, `RaceMenu.bsa`, `ECE Sliders for Racemenu.bsa` and
`AZ_HouseMaid.bsa` pack `facegenmorphs` inis the loose-file reader cannot see. Extracted today
with houseCARL `housecarl_bsa_extract`: HPH's packed `high poly head.esm\morphs.ini` registers
`extension = KL\High Poly Head\femaleheadchargen.tri, ... KL\femalehead_efm.tri ...`, and
`morphs\kl\femalehead_efm.tri` is a valid FRTRI003 file with 3832 vertices and 134 `EFM_*`
morphs (e.g. `EFM_Jaw_Wide`). So EFM is live on HPH. The loose-file counts below are only the
registry's incomplete view and must not be read as "dead":

| head | verts | registered | live | inert |
|---|---|---|---|---|
| vanilla female | 996 | 148 | 92 | 56 |
| vanilla male | 898 | 104 | 89 | 15 |
| HPH female | 3832 | 148 | 41 | 107 (51 EFM, 32 LDD, 24 other) |
| HPH male | 3598 | 104 | 38 | 66 (51 EFM, 15 LDD) |

## Phase 0 result (2026-10-30, synthetic, [U] model; full numbers in qa/bench/BASELINE-2026-10-30.json)

| path | head | slider corr | vertex skill (0 = leave neutral) |
|---|---|---|---|
| one-shot (0.24.3) | hph_female | 0.05 | +0.08 |
| one-shot | vanilla_female / hph_male / vanilla_male | 0.01 / 0.03 / -0.02 | -0.09 / -0.19 / -0.92 |
| PR #1 fit, photo from Python renderer | hph_female | 0.04 | -4.65 |
| PR #1 fit, photo from the fit's own C# renderer | hph_female | 0.05 | -1.77 |

Reading: neither path recovers the face on this test. The fit optimises well (loss 0.15, below the
true sliders' 0.42 in 12/12 cases) but the objective it optimises, 39 detector-read ratios, is not
minimised at the true face, so a better optimiser would not help. Phase 2's job is therefore a new
objective (dense landmark residual, ridge prior toward plausible Skyrim faces), not a new solver.
Limits: synthetic cases, not photographs; fit run on hph_female only; reshape moves unscored in the
vertex metric.

## Phase 2 prototype result (2026-10-30, python, same synthetic benchmark; qa/bench/PHASE2-PROTOTYPE-2026-10-30.json)

Method (`qa/bench/phase2.py`): 468 detector landmarks; the detector's own response to each slider is
MEASURED once per head (render each slider at +-3, detect with 16 jittered re-detections, align to the
neutral frame), giving a dense Jacobian; each photo is solved as a bounded ridge regression with a
per-iteration 2D similarity for the unknown framing. No render per slider and no render per photo.

| head | one-shot skill | PR #1 fit skill | dense fit skill (lambda 30) |
|---|---|---|---|
| hph_female, test seed 1 | +0.08 | -1.77 (same renderer) | **+0.59** |
| hph_female, validation seed 2 | +0.04 | | +0.62 |
| hph_female, dense generator | +0.10 | | +0.57 |
| hph_male | -0.19 | | +0.57 |
| vanilla_female | -0.09 | | +0.40 |
| vanilla_male | -0.92 | | +0.23 |

What the ablations say: assuming landmarks stay glued to surface points (barycentric) explains 0.42 of
the detector's movement and scores +0.38; measuring the response explains 0.70-0.75 and scores +0.59.
Averaging 16 re-detections changed almost nothing (per-detection noise 0.85 px, model error 3-4 px), so
the limit was the model, not noise. lambda 10-300 all land within ~0.06 skill. Slider-space correlation
is still only 0.25-0.35: many sliders are unidentifiable from a front view (depth, near-duplicates),
which is what the ridge prior is for, and why the next gains need depth/side views, not a better solver.

Limits: synthetic cases rendered by the same flat renderer the Jacobian was measured on (no photo
domain gap); [U] linear head model; only EFM head-mesh sliders; vanilla heads have low landmark
explained variance (0.15-0.24) and weaker gains. Real photographs are the open test.

Port (done 2026-10-30, `src/domain/denseFit.ts`, wired into the Match pane as the default "Dense
landmarks" method, "Legacy ratios" kept in a drop-down): Jacobian is measured by the native renderer
on first use (about 10 s here) and cached in localStorage; each photo then takes about 1 s. Measured
headless against the real C# renderer on hph_female, 30 cases: photo and Jacobian from the same
renderer +0.41 (lambda 100) / +0.39 (1000); photo from a different renderer -0.39 at lambda 30 but
+0.34 at lambda 1000, so the default is 1000. That second case is a stand-in for the photo-vs-render
gap and is the main open risk: the port scores below the Python prototype (+0.59) mostly because the
Jacobian renders are 768 px with 4 jitters and the score ignores the eye/mouth sliders the port may
also use. Robust landmark re-weighting was tried and changed nothing; it was removed. Side views and
the sculpt reshape are not used by this method yet. Needs real photographs before it is trusted.

## Sculpt data in a RaceMenu preset


```json
"morphs": {
  "sculptDivisor": 10000,
  "sculpt": [
    { "host": "KL\\High Poly Head\\FemaleHeadCharGen.tri", "vertices": 3832,
      "data": [[2157, -217, 667, -143], [1145, 0, 1, 0], ...] }
  ]
}
```

Each `data` entry is `[vertexIndex, dx, dy, dz]` in integers divided by `sculptDivisor`, and the
list is **sparse** - Dua Lipa's head carries 285 of 3,832 vertices, Bella's 1,039, Lulu's 3,808.
Observed hosts and their vertex counts on this installation:

| Host TRI | Vertices |
| --- | --- |
| `KL\High Poly Head\FemaleHeadCharGen.tri` | 3,832 |
| `Actors\Character\Character Assets\FemaleHeadCharGen.tri` (vanilla) | 996 |
| `KL\High Poly Head\FaceParts\FemaleHeadBrowsCharGen.tri` | 371 |
| `Actors\Character\Character Assets\EyesFemaleChargen.tri` | 176 |
| `Actors\Character\Character Assets\Mouth\MouthHumanFChargen.tri` | 141 |

This matters because sculpt is what makes the reference presets look like real people. All five
carry it; FaceForge currently writes none. The 35 EFM sliders are a coarse shape family - sculpt
is the actual likeness.

RaceMenu's Sculpt tab can also export the finished head mesh (F5) and import a changed one (F9), so a
warp can start from the head the sliders already produced. A sculpt works at once for a player
character; a follower still needs the in-game NIF/DDS bake.

## RaceMenu Export Head and FollowerForge

1. **Does RaceMenu's Export Head bake slider shaping into vertices?** Yes.
   `qa/measure-exported-head.py` fits an exported head against the full 122-morph vanilla set with
   each opposed pair as one bounded variable. The FaceForge-built Inoue export leaves **58.6%** of
   its displacement outside that set; the hand-made, sculpt-carrying Silvia export leaves **57.9%**.
   Two heads built by different routes retain the same proportion of non-vanilla shape, so extension
   morphs and sculpt alike survive into the exported geometry. The jslot carries no vertex data; the
   exported NIF does. An unconstrained fit is worthless here — it puts +6978 on `CheeksUp` against
   −6976 on `CheeksDown` and "explains" anything.
2. **Does FaceForge derive the skin tone?** No. It writes no `tintInfo` at all; a fresh template
   ships `tintInfo: []`. The RGB(206,205,204) darkening in the reported preset came from the
   foundation preset the user loaded.
3. **Head part `type` ordinals.** FaceForge writes head parts as `{ formIdentifier }` with no `type`
   field. The ordinals in the reported preset are inherited from the foundation. RaceMenu resolves
   by FormID, which is consistent with the preset loading correctly.


# FaceForge plan

Open rows only. Finished work: `CHANGELOG.txt`, tags and Git. Measured background: `docs/RESEARCH.md`.

| Row | Status | Who | Done when |
|---|---|---|---|
| Mutagen 0.55.0 (pull request #35) | pending | agent, needs the installed game | Head-part, form-list and race output of one install is equal record by record under 0.47.4 and 0.55.0 |
| Load a 0.27.0 preset in RaceMenu (`app/qa/RACEMENU-CHECKLIST.md`) | pending | owner, in game | Likeness, colours, head parts and sculpt judged from screenshots |
| Upload 0.27.0 to Nexus (`NEXUS-RELEASE.md`) and the GitHub social preview | pending | owner | Page shows 0.27.0 |
| Real angle photos (25-45 degrees, both sides) of one person | pending | owner supplies, agent measures | Turn limits confirmed on photos, not only on renders |
| Ground truth: a hand-made RaceMenu face with its F5 export | pending | owner supplies, agent measures | `measure-exported-head.py` confirms the linear head model |
| Command-line mode: photo in, preset pack out, JSON result | idea | agent | An agent makes a preset without driving the window |
| Fitted sculpt (smooth, capped displacement) instead of the four reshape moves | idea | agent | Vertex error against an F5 export improves |
| Use depth from side views in the dense fit | idea | agent | Benchmark skill improves on the held-out cases |
| Head-part pictures (texture from the record's TextureSet, or a mesh render) and ranking by real eye colour | idea | agent | A brow, eye or hair can be picked by look |
| Several photos of one person merged per measurement | idea | agent | Spread between photos falls |
| Calibrate `irisSize` and `lipGap`; sweep occlusion and reliability thresholds over real photos and skin tones | idea | agent | Numbers in `docs/RESEARCH.md` |
| Compare two presets; batch a folder of photos | idea | agent | - |

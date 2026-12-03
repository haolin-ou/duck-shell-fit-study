# Duck shell fit and interference study

A bounded release of the duck costume/outer-shell fitting work: original fitting scripts, historical reports, and an independently runnable geometric checker test suite. The full Blender costume and original robot snapshots are not distributed because their asset provenance is incomplete. This project is geometry/assembly analysis, **not a new gait policy or a physical added-weight test**.

![Historical ground penetration](figures/historical-floor-clearance.png)

This plot is newly rendered from the stored 22-pose foot report; it is not a new motion simulation or replacement video.

## Local work and evidence

The fitting scripts compare baseline and scaled/translated foot shells, transform them across recorded poses, and check robot/shell and shell/shell surface intersections. The final foot report contains zero robot/foot and mutual-foot crossing pairs across 22 stored poses, but the minimum foot height is **-10.772 mm**, meaning ground penetration in some poses. The broader saved delivery summary retains **216 shell/shell crossing records**, gaps and unvalidated manufacturing fit. A zero crossing count in one subset does not make the complete assembly clear.

The original geometry is described as 27 shell parts around a roughly 737 g prototype. Shell mass is explicitly unassigned/zero in the historical visualization. Do not describe this as a simulated payload or measured physical mass increase.

## Reproduce the new validated milestone

With Blender 4.5.4 LTS on PATH, from the repository root:

```console
blender --background --factory-startup --disable-autoexec --python-exit-code 1 --python model_editor/test_shell_collision.py
```

All **21 existing geometry regression tests passed**, none skipped. They cover synthetic geometry, not the missing original robot scene. The preserved checker supports triangle-surface interference, sampled clearance, attached-shell exclusions and input validation. Sampled clearances are upper bounds, not exact global minima; surface crossing is not a solid-volume containment test. `verification.json` records the test environment and the separate historical report consistency check.

The collision checker and tests were already preserved inside the earlier [Microduck project](https://github.com/haolin-ou/microduck-gait-lab). They are reused here to make this assembly study independently testable, not claimed as a newly developed algorithm. The new release scope is the fitting experiment, its failure evidence and actual Blender regression verification.

## What is missing

`feet_motion_check.py`, `feet_fitted_validate.py` and `check_integrated_fast.py` are archived original experimental scripts. They require unbundled snapshots, body transforms and fitted meshes; they cannot replay the complete shell experiment from this repository alone. The historical 116 MB snapshot archive is excluded pending mesh provenance review, not split into fake source commits. Packed reference artwork, original .blend assets, policy files and raw hardware video are excluded. Full-scene collision results have not been regenerated.

No continuous-motion collision guarantee, manufacturing clearance, actuator load test or hardware fit is established. The script/test pass and the failed historical ground-clearance result are separate facts.

## Provenance

`source-manifest.json` records source and published hashes. All selected original code/reports are unchanged except two private filesystem paths in `delivery-summary.json`, replaced with artifact basenames. Parent robot work derives from Pollen Robotics Microduck and the BAM actuator ecosystem; neither upstream hardware design nor pretrained policy is claimed as original work. No robot model or external artwork license is granted here. The original local files remain intact.

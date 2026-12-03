# Editable historical shell assembly subsets

Two native Blender files have been prepared locally for release publication. They preserve the historical shell arrangement and attachment frames while removing the upstream robot mesh objects and packed reference artwork. They are not yet downloadable from this repository; a verified release link will be added after upload.

| File | Bytes | Preserved objects |
|---|---:|---:|
| `microduck_shell_wrapped-shell-only.blend` | 73,858,122 | 166 |
| `microduck_with_shark_shell-shell-only.blend` | 68,053,023 | 144 |

The wrapped scene retains the fitted shell and sleeve additions; the other scene retains the earlier shell assembly layout. Their source models were fitted around Pollen Robotics Microduck. Upstream robot geometry, policy and hardware design are not personal contributions. Existing attribution and rights limitations still apply to the derived shell fitting; no unrestricted asset license is granted here.

## Open and inspect

Use Blender 4.5.4 LTS, the version used for recovery checks. Open the downloaded `.blend` with automatic Python script execution disabled. The collection names identify the body, face, wings, feet, shark hat and fitted components. Empty attachment frames preserve the historical hierarchy; the robot itself has deliberately been removed. Hair remains editable and may be hidden in the viewport if interaction is slow. Opening the file does not require rendering.

This is a static visual/assembly inspection milestone. No complete robot controller, trained policy, working gait, mass/contact calibration, cloth simulation or hardware test is supplied. The original shell interference failures remain unresolved. The appearance does not prove successful fit or real payload capacity.

## Changes and verification

Each source scene lost 70 upstream robot mesh objects, their unused mesh datablocks, the packed reference image and stale render-result image. Original embedded delivery text was replaced with a publication-scope note. Render destinations were made relative; automatic text-module execution is disabled. The original source files remain unchanged locally.

After saving and reopening each copy, retained object names and parents, world transforms rounded to six decimals, mesh coordinate/topology hashes and native hair-position hashes matched the pre-removal scene. No rendering or dynamics was run. The audit found no images, linked libraries, external asset paths, cache files, movie clips, sounds or executable text modules. It checked 311 and 267 custom properties respectively and found no matching workstation-path or credential markers. This scoped inspection is recorded in `dependency-audit.json`; source and output hashes are in `provenance.json`.

Blender exited successfully. The environment could not create its usual temporary session directory, and shutdown reported two tiny unfreed blocks totalling 0.000015 MB. These warnings are retained as limitations; no claim is made that the underlying Blender warnings were fixed.

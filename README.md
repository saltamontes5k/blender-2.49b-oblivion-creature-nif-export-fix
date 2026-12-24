Fix blender 2.49b NIFscripts 2.5.9 Oblivion creature export crashes

Oblivion / Fallout 3 animation, skinning and import patch for Blender 2.49b NIF Scripts 2.5.9.

- Replace collision object for creatures (bhkBlendCollisionObject, flags=9) using the
  per-object OblivionLayer property
- Rest-pose default NiTransformController + NiTransformInterpolator on every bone that needs
  one: skeleton*.nif geometry exports and geometry+animation (NiControllerManager) exports.
  Geometry-only body parts and .kf-only exports do not get extra controllers (vanilla body
  parts have none).
- Cap skin partitions at 18 bones per partition for Oblivion/FO3 (the engine's hardware
  skinning constant budget: BoneMatrix3 c31..c84) and clamp bones per vertex to 4
- Fold discarded vertex weight into the strongest remaining influence so weight totals stay 1;
  keep empty bones so skin bone indices stay valid
- Preserve NiTexturingProperty for glow materials
- Set collision layer via object property instead of global option

## Animation export (Oblivion / Fallout 3)

**Export Animation Only (.kf)** is rebuilt:

- Keys every bone in the armature: animated bones are sampled at every frame of the
  action (translation, rotation and scale all populated); unanimated bones get constant
  rest keys at start and end. No more stale-pose leaks from bones missing in a KF, and no
  `data = None` controller links.
- Action-relative time base: the first keyed frame of the action is time 0; sequence
  start/stop, key times and text keys all use the same base. The sequence stop time is
  derived from the action's keyed range (clipped with a warning to the scene frame range).
- AnimGroup sequence name derived from the file name (`idle.nif` -> `Idle`,
  `handtohandattackleft.nif` -> `AttackLeft_HandToHand`, `handtohandidle.nif` ->
  `Idle_HandToHand`, `runforward.nif` -> `FastForward`, `handtohandequip.nif` -> `Equip`, ...)
  or set explicitly in "Anim Seq Name".
- Cycle type: looping groups (idle, movement, turns, *idle) are written CYCLE_LOOP; attacks,
  casts, equip/unequip, death, recoil, stagger are CYCLE_CLAMP. Override with the
  `EXPORT_ANIMCYCLE` config value (`loop`, `reverse`, `clamp`).
- Text keys: `start` at 0 and `end` at stop by default. An "Anim" text buffer is optional
  (one `frame/Value` per line, e.g. `1/start`, `10/Hit`, `12/a:R`, `20/end`); missing required
  notes for the AnimGroup class (Hit, a:L/a:R, Attach/Detach, Attack, Hold/Release) are
  reported as warnings.
- Quaternions are normalized and hemisphere-aligned (no q/-q sign flips between keys).
- Bone priority from pose-bone "priority:N" NULL constraints, else "Bone Priority" config,
  else 30 for standalone KFs (0 for embedded NiControllerManager sequences).
- Accumulation root ("Anim Target Name") defaults to `Bip01` or the armature's root bone.
- KF header: 20.0.0.5 (latest) by default; toggle "Old KF Header (20.0.0.4)" writes the
  20.0.0.4 header (user version 10) used by vanilla Oblivion KFs.
- **Batch export to separate `.kf` files**: tick "All Actions -> Sequences" while exporting
  "Export Animation Only (.kf)" and every action of the armature is written next to the
  export path as its own `.kf`. Action names that follow AnimGroup naming map to the
  canonical sequence name and classic lower-case file name: `Idle` -> `idle.kf`,
  `AttackLeft_HandToHand` -> `handtohandattackleft.kf`, `Idle_HandToHand` ->
  `handtohandidle.kf`, `Forward` -> `forward.kf`, `Equip` -> `equip.kf`, ... Unknown
  action names are used as sequence name and sanitized as the file name. Per-action text
  keys are read from `Anim:<ActionName>` text buffers (the active action also reads the
  plain "Anim" buffer).

**Export Geometry + Animation (.nif)** for Oblivion/FO3 now writes an embedded
`NiControllerManager` graph (for controlled skeletons such as Orcus/Growlf skeletons and
animated objects):

- root controller -> NiControllerManager -> NiMultiTargetTransformController + one
  NiControllerSequence per exported armature action (the active action, or every armature
  action with the "All Actions -> Sequences" toggle), a shared NiStringPalette and a
  NiDefaultAVObjectPalette listing every named node.
- Every bone gets a rest-pose default NiTransformController/interpolator and a controlled
  block in each sequence (full keys, same sampler as the KF export). Nodes in sequences are
  listed as MTTC extra targets and BSXFlags gets the Animated bit.
- Sequence names are the Blender action names; use text buffers named `Anim:<ActionName>`
  for per-action text keys (the active action also reads the plain "Anim" buffer).
- Controlled-skeleton workflow (Orcus/Growlf skeletons with extra scale/control bones):
  import `skeleton.nif` (20.0.0.4 or 20.0.0.5), create/rename the armature actions to the
  sequence names you want (`Idle`, `Open`, `ScaleBig`, ...), tick "All Actions -> Sequences"
  if there is more than one action, and export with "Export Geometry + Animation (.nif)".
  The exported skeleton carries the NiControllerManager graph with one sequence per action
  and rest-pose defaults on every bone.

## Import

- Oblivion 20.0.0.4 `skeleton.nif` / `skeletonbeast.nif` files are recognised as armatures
  (vanilla goblin/xivilai skeletons used to import as loose Empties).
- Oblivion/FO3 KFs import at 30 fps (the key-time heuristic used to pick 35 fps for vanilla
  BSpline KFs and changed the scene frame rate).
- Quaternion keys are hemisphere-aligned when inserted into pose curves, and KF curve
  extend modes follow the sequence cycle type (loop -> cyclic, clamp -> constant).
- **Direct `.kf` import onto an existing armature**: select one armature object (the
  armature to animate), then Import the `.kf` file itself (instead of importing a NIF with
  "Keyframe File"). NIF bind transforms are reconstructed from the Blender rest pose and
  the `BoneExMat` buffer saved by the skeleton import (without it the Blender rest pose is
  assumed to be the NIF bind pose); controller priorities become "priority:N" NULL
  constraints on the pose bones, and the imported action matches a merged NIF+KF import.
  Bones without a matching controlled block (e.g. attachment/helper bones like `Weapon`)
  stay at rest.
- "Merge Vertices By Position" keeps coincident vertices with different normals separate
  (preserves authored hard edges / split normals) and no longer discards imported normals.

## Files

```
scripts/export/export_nif.py       -> Blender2.49\Bin\Blender\.blender\scripts\export\export_nif.py
scripts/import/import_nif.py       -> Blender2.49\Bin\Blender\.blender\scripts\import\import_nif.py
scripts/bpymodules/nif_common.py   -> Blender2.49\Bin\Blender\.blender\scripts\bpymodules\nif_common.py
pyffi/formats/nif/__init__.py      -> Blender2.49\Bin\Blender\pyffi\formats\nif\__init__.py
```

## Usage

Back up your Blender 2.49b `Bin\Blender` folder, then copy the four files above over the
existing ones in your Blender 2.49b install (e.g. `D:\Blender\Bin\Blender\`). Delete any
stale `.pyc` next to the replaced scripts if Blender does not pick up the changes.

A headless regression harness for these scripts lives in the sibling folder
`blender249-nif-harness` (Blender 2.49b background test cases + PyFFI 2.2.3 verification):
run `python run_harness.py` for the fast synthetic cases, `--full` to include real creature
round trips.

Six-part history kept from earlier revisions:

6/11/26: Line 3138 - Fixed Matrix33 crash in export_bones by using
node.rotation.get_scale_quat() instead of reading quaternion components from the matrix.
Line 2628 - Added trishape._pre_reduce_vertex_weights(4) before update_bind_position() and
update_skin_partition() so partition creation does not hit the "Lost vertex weights" crash.
pyffi/formats/nif/__init__.py: added _pre_reduce_vertex_weights() to NiGeometry. Earlier
revisions raised EXPORT_BONESPERPARTITION from 18 to 32; that is reverted to the native 18
limit.

6/15: Import seams and "glowing nostrils" from split normals (import_nif.py); added
IMPORT_MERGE_VERTICES_BY_POSITION.

A bone renamer script (`object_niftools_rename_bones.py`) was mentioned in older notes but
is not part of this repository snapshot.

Particles still don't work, iirc there was a civ4 script where it does, might be an idea for
a future update.

All credit to the Nifskope team, this is just a small patch for a very old tool for an even
older game.

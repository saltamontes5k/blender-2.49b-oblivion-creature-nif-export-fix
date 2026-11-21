Fix blender 2.49b NIFscripts 2.5.9 Oblivion creature export crashes

- Replace collisonobject for creatures (flags=1)
- Add default NiTransformController+Interpolator to bones without IPO (all
  Oblivion/FO3 exports, including animation exports and skeleton files)
- Cap skin partitions at 18 bones per partition for Oblivion/FO3
  (the engine's hardware skinning constant budget: BoneMatrix3 c31..c84)
- Preserve NiTexturingProperty for glow materials
- Set collision layer via object property instead of global option (the
  per-object layer now also selects the creature collision object)

6/11/26: Line 3138 — Fixed Matrix33 crash in export_bones. Changed interp.rotation.x = node.rotation.x etc. to use node.rotation.get_scale_quat() which correctly converts the rotation matrix to a quaternion.
Line 2628 — Added a call to trishape._pre_reduce_vertex_weights(4) before update_bind_position() and update_skin_partition(). This pre-reduces each vertex to at most 4 bone influences (with renormalization) so the partition creation doesn't need to drop any bones itself — preventing the "Lost vertex weights" crash.
"Bin\Blender\pyffi\formats\nif\underscore_underscore_init_underscore_underscore.py": 3. Line 6835 — Added the new _pre_reduce_vertex_weights() method to the NiGeometry class.
Bin\Blender\.blender\scripts\bpymodules\nif_common.py: EXPORT_BONESPERPARTITION default, GUI slider max and Oblivion/FO3
game defaults are kept at 18 (the native engine limit). Values above 18 in a
saved config are clamped to 18 at export time with a warning.

6/15: 
- Import seams and "glowing nostrils" from split normals (import_nif.py)
  NIF files with split-per-face normals imported with hard-edge seams.
  Added IMPORT_MERGE_VERTICES_BY_POSITION option. Coincident vertices are
  merged only when they share a normal, so UV seams close while authored
  hard edges (split normals) are preserved instead of being smoothed away.

Changed
-------
- EXPORT_BONESPERPARTITION default/GUI max/Oblivion+FO3 defaults capped at 18
  (Oblivion hardware skinning reserves only 54 BoneMatrix3 constant registers)
- _pre_reduce_vertex_weights() folds discarded weight into the strongest
  remaining influence and keeps empty bones in the skin instance so bone
  indices stay valid
- Default controller/interpolator fix now also runs for animation exports and
  skeleton files, and avoids stacking duplicate controllers
- Collision-layer object property now also drives the collision object type
- Pad & Sort Bones is auto-disabled when the bone counts don't match
  (update_skin_partition would otherwise raise)

Added
-----
- Bone Renamer script (object/object_niftools_rename_bones.py)
  Renames bones from a .txt mapping file. Supports comma-separated sources,
  prefix matching (pelvis matches pelvis_1, pelvis_2_1, etc.), updates
  vertex groups and animation channels.
  Format: pelvis, pants = Bip01 Pelvis

- Import GUI toggle: "Merge Vertices By Position (Fix Seams)"

Files
-----
.\.blender\scripts\export\export_nif.py
.\pyffi\formats\nif\__init__.py
.\.blender\scripts\bpymodules\nif_common.py
.\.blender\scripts\import\import_nif.py
.\.blender\scripts\object\object_niftools_rename_bones.py

Usage
-----
How to use; Locate Blender 2.49 scripts folder (e.g., Blender2.49\Bin\Blender\) use the folders in update there
Download modified version and overwrite.

Particles still don't work, iirc there was a civ4 script where it does, might be an idea for a future update.

All credit to the Nifskope team, this is just a small patch for a very old tool for an even older gamee

# Attribution

## Original works

**Z-Anatomy – The libre 3D atlas of anatomy – CC BY-SA 4.0**
Blender template by Gauthier Kervyn (design, 3D, anatomy) and Marcin Zielinski (Python script).
Source: https://github.com/Z-Anatomy/Models-of-human-anatomy
Licence: https://creativecommons.org/licenses/by-sa/4.0/

**BodyParts3D – The Database Center for Life Science – CC BY-SA 2.1 Japan**
Most Z-Anatomy meshes are derived from BodyParts3D.
Source: https://dbarchive.biosciencedbc.jp/en/bodyparts3d/download.html
Licence: https://creativecommons.org/licenses/by-sa/2.1/jp/deed.en

## Other works included in the Z-Anatomy template

The Z-Anatomy licence file states that the following models "have been used as reference/included and adapted":

- "Brainder" and "White matter" from the University of Washington (as credited by Z-Anatomy)
- "Cranial Nerves and Foramina – by University of Dundee, CAHID – CC BY 4.0"
- "Anatomy of the Inner Ear – by University of Dundee School of Medicine – CC BY-NC-SA 4.0" — **removed from this release** (non-commercial)
- "Kidney – by Lissie Cowley – CC BY-NC 4.0" — **removed from this release** (non-commercial)

## This adaptation

**Adapted by Arjun Technology for Anatomy Digital (https://anatomy.arjuntech.id) – CC BY-SA 4.0.**
Changes are listed in `CHANGES.md`.

No endorsement by the original authors or licensors is implied.


## 形知 · 互动图谱
选用四组网格，移除标题物体，重新分层、量化、添加环境遮蔽、示意材质和部分中文译名。改编模型依 CC BY-SA 4.0 发布。仅供交互教学演示。

# Changes from the original Z-Anatomy template

Base: `Startup.blend` from the Z-Anatomy Blender template (Blender 3.5), processed in Blender 4.5.

## v1.0 (2026-11)

### Removed
Objects identified as coming from non-commercial (NC) sources were deleted:

| Object(s) | Source / licence |
|---|---|
| Cochlea .l/.r, Vestibule .l/.r, Tympanic membrane .l/.r, Cochlear nerve (mesh) | Anatomy of the Inner Ear – University of Dundee – CC BY-NC-SA 4.0 |
| Kidney .l/.r, Renal pelvis .l/.r | Kidney – Lissie Cowley – CC BY-NC 4.0 (removed conservatively) |

Also not exported: text labels, label anchor points (`*.j`), reference lines/planes/movements,
cross-section planes, helper curves (bevel profiles and paths).

Kept (BodyParts3D / Z-Anatomy-made): Malleus, Incus, Stapes, Temporal bone, Auditory tube, the
Z-Anatomy curves `Cochlear nerve.l` and `Vestibulocochlear nerve (VIII)`, ureters, renal vessels,
suprarenal glands.

### Converted and split
- Split into nine files, one per top-level Z-Anatomy collection (body system).
- Curves (vessels, nerves, ureters, etc.) converted to meshes.
- Object rotation/scale baked into vertices (no negative scale); pivots kept at the original object origins.
- Subdivision Surface modifiers **not** applied (base meshes).
- Exported to glTF 2.0 binary (GLB) and FBX, metres, Y-up.
- Materials simplified to base colour only.

### Quest-optimised set only (`*-quest.zip`)
- Curve resolution (`resolution_u` / `bevel_resolution`) reduced before conversion.
- Decimate (collapse) applied to larger objects in the muscular, nervous and cardiovascular files.
- Total ≈ 2.29 M triangles (full set ≈ 9.55 M).

Per-object vertex and triangle counts for both sets are in `manifests/`.


The MIT License

Copyright © 2010-2025 three.js authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.

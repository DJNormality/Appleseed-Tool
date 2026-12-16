<img width="960" height="480" alt="cmd_QyADA3zQEw" src="https://github.com/user-attachments/assets/bae20767-3c18-4496-8f4e-a97477e37595" />

<img width="1183" height="929" alt="Noesis_3bfOZUpKrN" src="https://github.com/user-attachments/assets/a2df6fc1-ecb3-4818-a971-a7d9e7ace09f" />
<img width="1183" height="929" alt="Noesis_8imSPQyoDE" src="https://github.com/user-attachments/assets/87108062-5c2c-4971-b78e-df380e276a39" />
<img width="1183" height="929" alt="Noesis_uAiNCx6hHH" src="https://github.com/user-attachments/assets/534e4a98-50c3-46e3-be91-db73b939d22e" />
<img width="1183" height="929" alt="Noesis_6FFUVBUb2A" src="https://github.com/user-attachments/assets/d46462e1-5aa8-4e78-b82e-2b19eedcff4e" />

# Appleseed EX (PS2) modding tool

Files:
- `aex_tool.py`: archives, models, textures, animations and the full dump
- `aex_anim.py`: LFM animation reader and IK pose solver
- `aex_formats.py`: format code used by `aex_tool.py`
- `aex_audio_tool.py`: ADX/AHX audio tool, with its own window
- `aex_viewer.html`: offline 3D previewer

Needs Python 3.8+. Texture import needs Pillow (`pip install pillow`); the audio tool needs ffmpeg.

## Dump everything
    python aex_tool.py dump "C:\...\Appleseed EX (Japan)" C:\aex_dump
This writes:
- `afs\`: raw `ARC.AFS` contents, keeping the original order for rebuilding
- `models\…\*.glb`: all 349 models, with textures, skeleton and skin weights. Add `--obj` for OBJ + MTL + PNG.
- `textures\…\*.png`: TIM2 files plus the textures embedded in models
- `audio\…\*.wav`: music and voices

## Preview
Open `aex_viewer.html` in Chrome, Edge or Firefox, then click **Open folder** and pick `models`. It works without an internet connection.
- Arrow keys step through the models; the filter box narrows the list.
- Left-drag rotates, right-drag pans, and the scroll wheel zooms.
- Checkboxes toggle textures, wireframe and the skeleton.

## Edit textures
    python aex_tool.py tex-export afs\game\player\deu01.ldp tex
    (edit the PNGs; keep the same file names and sizes)
    python aex_tool.py tex-import afs\game\player\deu01.ldp tex afs\game\player\deu01.ldp
The tool re-quantises each texture to its original palette size (256 or 16 colours) and writes it in place, so the file size doesn't change.

## Rebuild
    python aex_tool.py pack afs ARC_original.AFS ARC.AFS            # full rebuild; files may change size
    python aex_tool.py pack afs ARC_original.AFS ARC.AFS --inplace  # same offsets, so no ISO changes needed
    python aex_tool.py unpack-dar game\enemy\ssa.dar ssa_dar        # nested DAR / ARB0 containers
    python aex_tool.py pack-dar ssa_dar game\enemy\ssa.dar
An unmodified unpack → repack reproduces `ARC.AFS` and all 267 DAR/ARB0 containers byte-for-byte.

## Animations
There are 2,379 animations (`.lfm`) inside `ARC.AFS`.

    python aex_tool.py anims-list afs animations.csv              # list them all (file, name, frames, length)
    python aex_tool.py anims afs\game\player\deu01.ldp afs\game\player\deu.dar deu01_anims.glb
    python aex_tool.py anims afs\game\boss\hds01.ldp afs\game\boss\hds.dar hds_anims.glb --match YRR
    python aex_tool.py dump <game> <out> --anims                  # also bakes every character with its own set

Open the resulting `_anims.glb` in `aex_viewer.html` and pick a clip from the dropdown. "follow" keeps the camera on the character; "in place" removes the walking motion.

Animations are not stored as bone rotations. Each `.lfm` holds 75 tracks: 25 IK controls × 3 axes, namely seven targets (hips, look, chest, hands, feet) plus 18 angle controls. The game turns these into a pose with its own skeleton solver. This tool rebuilds that solver:
- hips go to the hip target; the spine bends towards the chest target; the head looks at the look target
- arms and legs use two-bone IK to reach the hand and foot targets; twist bones follow their limb
- each animation's header stores the limb proportions it was authored on, and targets are rescaled to the model's own proportions

The result is a close approximation, not a bit-exact copy of the game. The 18 angle controls aren't applied yet, so wrists, feet and spine twist stay neutral. The `.glb` files work in Blender as normal skinned animations.

## Not done yet
- Applying the angle controls (hand and foot orientation, spine twist)
- Converting edited animations back to `.lfm`
- Model import (editing geometry). Texture swaps work.

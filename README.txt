PAINT STUDIO - MODULAR PHASE 1 CONTINUED

Requirements:
  Python 3.10+
  PySide6

Install:
  python -m pip install PySide6

Run from this folder:
  python paint_studio.py

Package layout:
  paint_studio/app.py             Main application and UI (being split incrementally)
  paint_studio/brush_engine.py    UI-independent brush dynamics
  paint_studio/brush_library.py   Persistent tagged preset library
  paint_studio/compositing.py     Shared layer/stroke blend-mode definitions

This update adds a Smudge tool (U) with adjustable pickup strength in the Brush
Editor. It samples pixels from a snapshot of the active layer at the start of the
stroke and drags those pixels through a soft circular brush mask. Sampling from
an immutable snapshot prevents the tool from repeatedly sampling its own output
and creating unstable feedback. The smudge source snapshot is allocated only
for smudge strokes, not ordinary painting strokes.

The previous brush blend-mode fix is retained: brush dabs are first drawn into a
transparent stroke buffer using SourceOver. The selected blend mode is applied
once when the completed stroke is composited with its destination layer.

Existing features retained:
  - image brush tips and texture masks
  - tip rotation and random rotation
  - pressure, speed and tilt dynamics
  - radial symmetry and multibrush
  - brush presets with tags and search
  - adjustable stabilizer modes and delay
  - Paint Studio .psbrush import/export

Still pending:
  - more advanced live/reservoir-based smudge mixing
  - native Krita .kpp and Photoshop .abr decoding
  - full visual pressure-curve editor (current dynamics use power curves)
  - layer groups and masks, followed by later roadmap phases

Keep the entire extracted folder together. Do not copy app.py out of the package.

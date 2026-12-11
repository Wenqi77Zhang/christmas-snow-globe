# Smart Manufacturing: AI Reconstruction of a Christmas Snow Globe Ornament for 3D Printing

![Christmas snow globe ornament — traditional Blender model](traditional_modeling/references/01_Native_Blender_Render.png)

*Traditional reference model rendered directly in Blender.*

A Christmas tabletop ornament model for smart manufacturing studies in AI-assisted reconstruction, material evaluation, and 3D printing preparation. The project compares traditional Blender modeling with AI-assisted reconstruction of the same ornament, including geometry, material appearance, and manufacturability.

The traditional reference model comprises nine parts: a glass cover, an engraved wood base, a snow insert, two trees, a bunny, and three gifts. Its assembly measures approximately **237.04 × 237.04 × 200.00 mm**. It is a dry display, with no liquid-filling or sealing system.

## Models and Downloads

| Project component | Documentation | Model package |
| --- | --- | --- |
| Traditional modeling | [Overview and import instructions](traditional_modeling/README.md) · [Modeling report](traditional_modeling/Modeling_Report.en.md) | [Traditional OBJ package — v1.1.1](https://github.com/Wenqi77Zhang/christmas-snow-globe/releases/download/v1.1.1/SnowGlobe_OBJ_v1.1.1.zip) |
| AI reconstruction | [Files and export guidance](ai_reconstruction/README.md) · [Technical report](ai_reconstruction/AI_Reconstruction_Report.en.md) | No AI model package has been released yet |

The traditional report documents the reference geometry, assembly interfaces, and material settings. The AI technical report contains the reconstruction objectives, constraints, and workflow; generation and evaluation findings will be added as work progresses.

## Project Structure

The local workspace keeps the two modeling approaches in separate directories:

```text
README.md
traditional_modeling/
  README.md
  Modeling_Report.en.md
  references/                 # Four figures used by the traditional report
  SnowGlobe_Complete.obj       # Local asset; distributed through Releases
  SnowGlobe_Complete.mtl       # Local asset; distributed through Releases
  textures/                   # Local assets; distributed through Releases
ai_reconstruction/
  README.md
  AI_Reconstruction_Report.en.md
  references/                 # Reserved for selected public input/comparison figures
  inputs/                     # Local reference images and input preparation
  raw_generations/            # Local, unmodified AI outputs
  working_files/              # Local refinement and validation files
  final_export/               # Local, validated model files for a future Release
release_packages/            # Local ZIP archives for release preparation
```

Empty working directories and ignored assets are not included in a Git clone. The existing traditional Release keeps its original package layout; see the [traditional modeling instructions](traditional_modeling/README.md) for placing its model assets in this workspace.

## Asset Distribution

| Location | Contents |
| --- | --- |
| Git repository | Project READMEs, technical reports, and selected figures needed to understand the models |
| GitHub Releases | Separate traditional and AI model packages, containing final exports and required material/texture files |
| Local workspace only | Input collections, raw AI generations, editing scenes, intermediate files, logs, and release ZIPs awaiting upload |

The AI reconstruction directory is excluded from Git by default, with explicit exceptions for its README, reconstruction technical report, and two selected input/comparison figures. Other working files stay local. Model binaries and textures are excluded from Git; download the named model package from Releases, rather than GitHub's automatic source-code archive.

Traditional and AI packages use distinct filenames and directories. The existing traditional package is `SnowGlobe_OBJ_v1.1.1.zip`; future AI packages will use `SnowGlobe_AI_vX.Y.Z.zip`. AI exports must record their own units, axes, materials, and import settings.

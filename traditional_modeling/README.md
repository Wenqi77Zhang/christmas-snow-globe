# Traditional Modeling

[Project overview](../README.md)

This directory contains the traditional Blender reference model and its technical documentation. The nine objects retain their assembled positions. The model measures approximately **237.04 × 237.04 × 200.00 mm** and provides the reference geometry for AI reconstruction.

**[Download the traditional OBJ package — v1.1.1](https://github.com/Wenqi77Zhang/christmas-snow-globe/releases/download/v1.1.1/SnowGlobe_OBJ_v1.1.1.zip)**

Read the [traditional modeling report](Modeling_Report.en.md) for part dimensions, assembly interfaces, and material settings. It includes a Blender product render, orthographic views, an exploded assembly, and mesh sections. Part names are consistent across the report and figures, with exact OBJ object names listed in the report.

## Files and Package Layout

| File or folder | Purpose |
| --- | --- |
| `SnowGlobe_Complete.obj` | Nine named objects in their assembled positions |
| `SnowGlobe_Complete.mtl` | Material definitions referenced by the OBJ |
| `textures/` | Base color, roughness, and tangent-space normal maps |
| `Modeling_Report.en.md` | Traditional modeling report |
| `references/` | Four images embedded in the report |
| `README.md` | Traditional model download, import, and assembly guidance |

The repository stores the documentation and four report figures. The OBJ, MTL, and texture files are local assets distributed through the named Release package. GitHub's automatic source-code archives do not contain these model assets.

The existing v1.1.1 package retains its original layout and bundled documentation. To populate this workspace from that ZIP, find the folder containing `SnowGlobe_Complete.obj` and copy the OBJ, matching MTL, and entire `textures/` folder into `traditional_modeling/`. Keep their relative paths together and retain the current repository documentation.

## Import into Blender

1. Extract the entire model ZIP and keep the OBJ, MTL, and `textures/` folder together.
2. Choose **File → Import → Wavefront (.obj)** and select `SnowGlobe_Complete.obj`. Use scale **1**, forward **-Z**, and up **Y**.
3. In **Scene Properties → Units**, choose **Metric**, set **Unit Scale** to **0.001**, and select **Millimeters**. Confirm the assembled height is **200 mm** without scaling individual parts.
4. Switch to **Material Preview** or **Rendered** mode. Use the report's material settings if the glass cover or texture maps display incorrectly.

These settings apply to this traditional export. AI exports have their own documented import settings.

## Fabrication and Assembly

The seven interior parts are intended for separate resin printing and assembly. The glass cover and wood base require separate fabrication. Preserve the glass seat, glass cover opening and cavity, six locating recesses, engraving, bow-loop openings, and permanent supports identified in the report.

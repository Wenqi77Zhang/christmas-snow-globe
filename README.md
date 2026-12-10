# Christmas Snow Globe

A 200 mm tall Christmas display with a glass cover, an engraved wooden base, two trees, one rabbit, three gift boxes, and a snow tray. This project provides the assembled OBJ and its materials for reuse and collaboration.

**[Download the complete OBJ project — v1.0.0](https://github.com/Wenqi77Zhang/christmas-snow-globe/releases/download/v1.0.0/SnowGlobe_OBJ_v1.0.0.zip)**

The complete model is supplied as a release attachment because the OBJ is approximately 452 MiB. The repository and GitHub's automatic source-code archives contain the documentation and preview only. Download the named OBJ project ZIP above to obtain the model and textures. This distribution follows [GitHub's guidance for large files](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github).

![The assembled snow globe, rendered after importing the OBJ](preview.png)

The white highlights on the glass are reflections of the preview lights, not additional model parts.

## Project Files

The release ZIP contains:

```text
SnowGlobe_Complete.obj
SnowGlobe_Complete.mtl
textures/
  BaseColor.png
  Roughness.exr
  Normal.exr
Modeling_Report.en.md
README.md
CREDITS.md
preview.png
```

Keep the OBJ, MTL, and `textures` directory together. The report is an English translation of the owner's revised Chinese report and preserves its product description, dimensions, and structural requirements.

The OBJ contains nine named objects: `Glass_Cover`, `Wood_Base`, `Tree_Left`, `Tree_Right`, `Bunny`, `Gift_Left`, `Gift_Right`, `Gift_Front`, and `Snow_Insert`. The seven internal parts retain their assembly positions. The editable Blender project is maintained separately and is not part of this OBJ release.

## Import into Blender

1. Extract the complete ZIP into one directory.
2. Open a new Blender scene and select **File → Import → Wavefront (.obj)**. Choose `SnowGlobe_Complete.obj`.
3. Use import scale **1.000**, forward axis **-Z**, and up axis **Y**.
4. In **Scene Properties → Units**, choose **Metric**, set **Unit Scale** to **0.001**, and set **Length** to **Millimeters**. The OBJ's numeric coordinates represent millimetres; this setting interprets those coordinates without resizing the mesh.
5. Verify an overall height of **200.00 mm** and a maximum width of approximately **237.04 mm**. Do not scale individual parts independently.
6. Switch to **Material Preview** or **Rendered** mode to inspect the materials. Solid mode does not show their full appearance.

The assembly was exported and reimported using Blender 5.3. No additional modeling add-ons are required to import the OBJ.

## Materials

`BaseColor.png` uses **sRGB**. `Roughness.exr` and `Normal.exr` contain **linear data**; keep them in **Linear Rec.709** or a suitable non-color data setting. Interpreting these maps as sRGB produces incorrect shading and visible seams. The normal map is a tangent-space normal map and should connect through a **Normal Map** node.

The glass is a shell with an open bottom and an internal cavity. Its Principled BSDF settings are **Transmission Weight 1.0**, **IOR 1.45**, and **Roughness 0.035**. Check these settings if another application's MTL importer makes the glass opaque. OBJ and MTL do not preserve Blender's complete procedural node trees, modifiers, editing history, cameras, or lighting.

## Fabrication and Assembly

Read the [modeling report](Modeling_Report.en.md) before changing dimensions or interfaces. It identifies the glass opening, internal cavity, six locating recesses, permanent connections, engraving, and bow-loop openings that must be preserved.

The seven internal parts are solid resin-printing candidates and can be fabricated, painted, and assembled separately. The glass cover and wooden base require separate fabrication processes. Temporary printing supports, print orientation, material shrinkage, strength, and physical fit still require assessment; no physical test print has been completed. The 0.20 mm adhesive clearance and 0.25 mm perimeter clearance are design allowances, not demonstrated manufacturing tolerances. The current design has no liquid-filling or sealing features.

## Collaboration

Clone the documentation repository and create a branch for an update:

```bash
git clone https://github.com/Wenqi77Zhang/christmas-snow-globe.git
cd christmas-snow-globe
git pull --ff-only origin main
git switch -c update/material-notes
```

Download the matching release ZIP for model work. Preserve object names, assembly positions, millimetre coordinates, and the relative texture paths. Document changed components and dimensions in English. Commit documentation changes and open a pull request:

```bash
git add README.md Modeling_Report.en.md
git commit -m "Update material and assembly notes"
git push -u origin HEAD
```

Use a new versioned release for geometry or texture changes. Include the OBJ, matching MTL, all three maps, and the updated report in that release. Do not commit the large OBJ, temporary exports, validation logs, or Blender autosaves to Git history. All public documentation, commit descriptions, and release notes for this project should be in English.

## Source Assets

This is an adapted assembly built from supplied source assets. See [credits and provenance](CREDITS.md).

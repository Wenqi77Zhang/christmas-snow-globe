# Christmas Snow Globe — Technical Reconstruction Report

A 200 mm tabletop ornament comprising a glass cover, an engraved wooden base, and seven interior units for separate resin printing and assembly. The design is a dry display; it has no liquid-filling or sealing system.

## Appearance

| Native Blender project | Imported OBJ |
| --- | --- |
| ![Native Blender render](references/01_Native_Blender_Render.png) | ![OBJ render](references/01_OBJ_Render.png) |

Both images are direct Blender exports using the same camera and environment. The native project is the reference for procedural wood appearance; the OBJ uses baked texture maps and fused interior meshes. Its wood detail remains an approximation.

## Geometry

Dimensions are in millimetres, listed as width × depth × height. The assembled model measures approximately **237.04 × 237.04 × 200.00 mm**.

| OBJ object | Dimensions |
| --- | --- |
| `Glass_Cover` | 212.39 × 212.39 × 170.54 |
| `Wood_Base` | 237.04 × 237.04 × 44.70 |
| `Tree_Left` | 82.27 × 79.95 × 109.14 |
| `Tree_Right` | 68.65 × 69.61 × 91.53 |
| `Bunny` | 43.01 × 34.94 × 64.97 |
| `Gift_Left` | 30.95 × 30.96 × 25.51 |
| `Gift_Right` | 26.03 × 26.04 × 21.47 |
| `Gift_Front` | 23.20 × 23.19 × 20.67 |
| `Snow_Insert` | 197.24 × 197.25 × 31.47 |

![Front, right, rear and top orthographic views](references/02_Orthographic_Views.png)

The four views share a 20 mm reference grid and use Blender's Z-up axes. In the vertical views, Z = 0 is the base underside. The dashed outline represents the hidden glass cover. Use model coordinates and written dimensions for reconstruction, rather than measuring image pixels.

## Assembly and Interfaces

![Nine-component exploded assembly](references/03_Exploded_Assembly.png)

Print and finish the seven interior units separately. Bond the two trees, rabbit, and three gifts into the snow tray's six locating recesses; place the tray in the wooden base and lower the glass vertically onto its annular seat. Preserve the OBJ's assembly positions. The exploded offsets and half-glass cutaway are drawing conventions only.

| Feature | Requirement |
| --- | --- |
| Glass shell | Approximate wall thickness 2.13 mm; bottom opening ID 198.28 mm; maximum internal width 208.12 mm |
| Glass seat | One continuous annular profile; inner lip diameter 197.30 mm, outer crest diameter 208.04 mm; nominal rim-support level 29.46 mm above the base underside |
| Glass opening clearance | Calculated radial allowance approximately 0.458 mm around the widest interior part; glass rim nominally rests on the seat |
| Snow perimeter | Lower edge radius 98.35 mm; maximum radius 98.65 mm. Preserve the clearance to the glass and the six locating recesses |
| Locating recesses | Six recesses; original allowance approximately 0.20 mm per side. The smaller left-tree foot has a slightly larger, unquantified gap |
| Engraving | Preserve the V-shaped *Merry Christmas* cut, maximum depth approximately 1.58 mm |

![Central section and locating interfaces](references/04_Sections_and_Interfaces.png)

Preserve the glass cavity, bearing surface, bow-loop openings, and integrated ornament connections. Retain the 171 spherical ornaments and 33 permanent supports. Each spiral has approximately 3.5 turns; nominal wire diameters are approximately 1.18 mm on the left tree and 1.20 mm on the right. The interior units are solid; temporary printing supports are not included.

## Import and Material Settings

Keep `SnowGlobe_Complete.obj`, its matching MTL, and the `textures` folder together. Import with scale **1**, forward **-Z**, and up **Y**. Set Blender to Metric with Unit Scale **0.001** and length in millimetres; verify the 200 mm assembled height without rescaling individual parts.

| Setting | Value |
| --- | --- |
| `BaseColor.png` | sRGB |
| `Roughness.exr`, `Normal.exr` | Linear Rec.709 or appropriate non-color data; connect the tangent-space normal map through a Normal Map node |
| Glass Principled BSDF | Transmission 1.0; IOR 1.45; roughness 0.035 |
| Environment | `interior.exr`; rotation approximately 133°; strength 1.0 |
| Color management | AgX; Look None; exposure 0; gamma 1 |

Use the native `.blend` for procedural material editing. OBJ/MTL does not retain Blender's complete shader nodes, modifiers, cameras, or lighting. Texture relief affects shading and does not add printable geometry.

## Verification

The corrected OBJ contains nine connected, closed meshes. All 36 object-pair surface checks passed without intersections. The glass also cleared the assembly at 73 sampled vertical positions from 0 to 144 mm in 2 mm steps. These are digital checks, not continuous motion simulation or physical testing. Printing supports, shrinkage, minimum feature strength, manufacturing tolerances, and actual fit require fabrication checks; the figures are reconstruction references rather than approved production drawings.

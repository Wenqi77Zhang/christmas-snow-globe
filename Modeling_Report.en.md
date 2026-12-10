# Christmas Snow Globe: Traditional Blender Modeling Report

The product is a tabletop ornament and a prototype for resin printing. The transparent cover encloses two Christmas trees, a central rabbit, three gift boxes, and a snow surface. The exterior consists of a dark reddish-brown wooden base with calligraphic engraving.

## Key Dimensions

| Component | Dimensions in millimetres; individual parts are listed as width × depth × height |
| --- | --- |
| Complete assembly, including the wooden base | Overall height: 200.00; maximum width: approximately 237.04 |
| Glass cover | 212.39 × 212.39 × 170.54 |
| Wooden base | 237.04 × 237.04 × 44.70 |
| Large tree at the rear left | 83.95 × 81.59 × 111.37 |
| Small tree at the rear right | 68.65 × 69.61 × 91.53 |
| Central rabbit | 43.01 × 34.94 × 64.97 |
| Front-left gift box | 30.95 × 30.96 × 25.51 |
| Front-right gift box | 26.03 × 26.04 × 21.47 |
| Frontmost gift box | 23.20 × 23.19 × 20.67 |
| Snow tray | 195.86 × 195.91 × 31.47 |

The glass cover has a maximum internal width of approximately 208.12 mm, a wall thickness of approximately 2.13 mm, and a bottom opening with an internal diameter of approximately 198.28 mm. The OBJ uses a convention of one coordinate unit per millimetre. After importing the model, verify that its overall height is 200 mm.

## Structural Description

**Geometry and assembly:** `SnowGlobe_Complete.obj` is the reference model for the complete assembly. It contains nine principal objects: the glass cover, the wooden base, and seven internal parts. Their relative positions must be maintained, and individual parts must not be scaled down independently. The internal parts are located by recesses in the snow tray and secured with adhesive. The glass cover and wooden base are fabricated using separate processes.

**Glass-cover opening and internal cavity:** The bottom opening, continuous shell, and complete interior display space must be preserved. The mating profile around the bottom opening must not be altered arbitrarily. The cover requires separate fabrication, and its wall thickness and fit within the wooden base must be confirmed against the physical components.

**Assembly recesses and interfaces:** The snow tray must retain six locating recesses and the clearance surface for the wooden base. Approximately 0.20 mm of adhesive clearance is provided on each side. Its outer perimeter incorporates a design clearance of approximately 0.25 mm relative to the inner surface of the glass cover.

**Physical connections:** The connections between the 171 spherical ornaments and the trees, the concealed attachment points for the gold-colored wire, and the 33 internal supports must be retained. Each gold-colored wire forms approximately 3.5 turns and has a diameter of approximately 1.20 mm. These elements must not be left unsupported.

**Engraving and other openings:** The V-shaped calligraphic engraving reading *Merry Christmas*, with a maximum depth of approximately 1.58 mm, and the openings within the bow loops must be preserved. The resin parts are solid. No additional functional holes, handles, liquid-filling ports, or sealing grooves are provided; the current design is not intended to be filled with water.

**Materials and files:** The OBJ must be supplied together with the MTL file of the same base name and the `textures` directory. Procedural surface effects have been baked into texture maps for visualization; they do not represent physical materials or actual surface relief. Support for glass and physically based rendering (PBR) materials may vary between applications, so the transmission effect must be checked.

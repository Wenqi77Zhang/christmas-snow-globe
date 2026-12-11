# Christmas Snow Globe Ornament — AI Reconstruction Technical Report

This report describes the workflow for AI-assisted reconstruction of a Christmas snow globe ornament. A traditional Blender model provides the geometric and visual reference, as documented in the [traditional modeling report](../traditional_modeling/Modeling_Report.en.md).

## AI 3D Reconstruction Workflow

The workflow below outlines the reconstruction stages and the feedback loop used to refine the model before export.

```mermaid
flowchart TD
    A[/"Traditional 3D Model"/]
    B["Define Reconstruction Objectives<br/>and Constraints"]
    C["Render and Preprocess<br/>Reference Images"]
    D["AI-Based 3D Reconstruction<br/>Image-to-Mesh Generation"]
    E["Scale Alignment<br/>and Mesh Refinement"]
    F["Geometry and Manufacturability Assessment<br/>Dimensional Deviation, Mesh Quality,<br/>Assembly Fit and Wall Thickness"]
    G{"Reconstruction<br/>Requirements Met?"}
    H[/"Reconstructed Model<br/>OBJ, Materials and Textures"/]

    A --> B --> C --> D --> E --> F --> G
    A -. Reference Geometry .-> F
    G -->|No: Iterative Refinement| E
    G -->|Yes| H
```

## Reconstruction Objectives and Constraints

### Objective

Use the traditional snow globe as the reference to reconstruct its appearance with AI and assess the reconstructed model's manufacturability.

### Constraints

| Aspect | Requirement |
| --- | --- |
| Appearance | Keep the glass cover, wood base, snow insert, two trees, bunny, and three gifts recognizable, with comparable layout and proportions. Interior objects must have actual 3D geometry. |
| Scale | Uniformly scale the comparison model to a height of 200 mm. |
| Output | Provide an editable mesh exported as OBJ, with its referenced material and texture files where used. |
| Refinement scope | Correct major appearance defects. Minor decoration, lettering, and texture differences are acceptable; cavities, locating recesses, and separable parts need not be fully recovered. |
| Manufacturability | Inspect cavities, openings, thin features, and unintended connections. Document defects, manufacturing implications, improvements, and remaining limitations. |

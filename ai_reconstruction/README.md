# AI Reconstruction

[Project overview](../README.md) · [Technical report and workflow](AI_Reconstruction_Report.en.md) · [Traditional reference model](../traditional_modeling/README.md)

This directory contains the AI reconstruction files and technical documentation for the Christmas snow globe ornament.

The technical report currently documents the objectives, constraints, and workflow. AI model generation and validation have not started.

## Local Working Directories

| Directory | Contents |
| --- | --- |
| `inputs/` | Reference renders and prepared images used for generation |
| `raw_generations/` | Original downloaded AI outputs, retained before editing |
| `working_files/` | Copies used for mesh refinement, scale alignment, and validation |
| `final_export/` | Selected model exports after validation, with matching materials and textures where applicable |
| `references/` | Selected figures that explain the input and comparison results |

Continue refinement from a copy of the selected AI output in `working_files/`. Keep the original generation in `raw_generations/` and use `traditional_modeling/` only as the reference. This keeps the traditional baseline, original AI output, and edited AI result distinguishable.

Working directories are local and ignored by Git. They may be created as needed after cloning; empty directories are not stored in Git.

## Minimum Repository Contents

The directory is excluded from Git by default. Only the following paths are eligible for inclusion:

| Path | Purpose |
| --- | --- |
| `README.md` | Documentation links and file guidance |
| `AI_Reconstruction_Report.en.md` | Objectives, constraints, workflow, and subsequent method and evaluation findings |
| `references/input.png` | Future selected input figure used for reconstruction |
| `references/comparison.png` | Future comparison of the traditional reference and final AI result |

The README and technical report are present. Add the selected figures when evidence is available, and extend the report with actual generation settings, refinement steps, measured findings, limitations, and package versions as work progresses.

Input collections, unused generations, draft notes, editing scenes, intermediate exports, logs, and account information stay local. Review the selected public figures and report before inclusion; file eligibility alone does not make a file ready to publish.

## Model Release Package

Distribute the selected AI model as a separate Release attachment named `SnowGlobe_AI_vX.Y.Z.zip`. Build it from `final_export/`, with a package-specific `README.md`, and keep the prepared ZIP in the local `release_packages/` directory at the project root.

| Package item | Purpose |
| --- | --- |
| `SnowGlobe_AI.obj` | Final AI-reconstructed geometry |
| `SnowGlobe_AI.mtl` | Matching material definitions, if used by the OBJ |
| `textures/` | Texture files referenced by the materials, if used |
| `README.md` | Actual export units, orientation, import settings, version, validation findings, and known limitations |

Keep OBJ material references and texture paths consistent with the files included. Verify the exported model's scale and appearance after import. The traditional model's import settings must not be assumed to apply to the AI export.

Include only the final export and files needed to open and understand it. Keep raw generations and working files outside the Release package. Publish the AI package separately from `SnowGlobe_OBJ_v1.1.1.zip`, so the traditional and AI models can be downloaded and compared independently.

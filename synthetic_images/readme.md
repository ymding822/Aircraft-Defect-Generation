# Synthetic Aircraft Surface Defects

This directory contains a selection of synthetic images from the study *Aircraft Surface Defect Generation via Counterfactual Prompt Learning and MLLM-Based Quality Control*.

The generator was adapted using Counterfactual Prompt Learning (CPL). At inference, a guidance mask specified where to introduce a defect on a normal aircraft surface, and a text prompt specified the defect category. The images show simulated damage, not defects observed during aircraft inspections.

## Browse by defect category

Each folder corresponds to the category requested during generation. The folder name is not a bounding-box annotation or a pixel-level mask.

| Folder | Visual features to examine |
| --- | --- |
| [Crack](./crack/) | Continuity, width and branching of fracture lines |
| [Corrosion](./corrosion/) | Irregular rust-colored regions and surrounding discoloration |
| [Dent](./dent/) | Changes in shading and reflections around a local depression |
| [Peeling](./peeling/) | Lifted coating edges and exposed surface areas |

## Scope of this release

These examples illustrate variations in defect shape and how the generated regions blend into the surrounding aircraft surface. They do not constitute the full training set used in the detection experiments. The reported metrics were not calculated from this subset alone.

See the [dataset description](../dataset/README.md) for source collections and preprocessing, and the [experimental results](../experimental_results/README.md) for the generation and detection comparisons.

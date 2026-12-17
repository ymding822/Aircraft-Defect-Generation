# Datasets and experimental protocol

This directory documents the collections used in Section 4.1.1 of *Aircraft Surface Defect Generation via Counterfactual Prompt Learning and MLLM-Based Quality Control*. It contains metadata, not image files, annotations or image-level split lists.

## Source collections

| Collection | Role | Images |
|---|---|---:|
| [Aircraft Defect on Roboflow Universe](https://universe.roboflow.com/-ovbwn/aircraft-defect-ckesp/browse) | Source of the curated Aircraft Skin Defect Dataset | Approximately 2,500 after curation |
| [KolektorSDD (ViCoS Lab)](https://www.vicos.si/resources/kolektorsdd/) | Additional industrial inspection benchmark | 399 |

The aircraft collection was deduplicated, low-quality images were excluded and category names were standardized. The four study categories are listed in [aircraft_categories.csv](aircraft_categories.csv). They describe the curated collection, not the original provider's class IDs. Downloading the original collection alone does not recreate the curated subset.

For aircraft adaptation, each category used 20 source photographs of defects on comparable metallic surfaces. These references are distinct from the aircraft images used to train the detectors. Normal aircraft images served as generation targets.

KolektorSDD contains 52 defective and 347 defect-free images from 50 electronic commutator surfaces. Consult the source pages for dataset licenses and attribution requirements.

## Experimental design

See [protocol.csv](protocol.csv) for the generation and detection settings. The split ratios are approximate, in training, validation and test order. Synthetic images were added only to training. Real validation and test partitions were held fixed across augmentation conditions. Zero additional images denotes real-only training.

The 500 images per method and dataset used to evaluate generation quality are a separate evaluation count, not a limit on the number of images used for detection training. See [experimental results](../experimental_results/README.md).

# Aircraft Surface Defect Generation

This repository provides supporting research materials for the manuscript:

**Aircraft Surface Defect Generation via Counterfactual Prompt Learning and MLLM-Based Quality Control**

Yimin Ding, Ke Xu, Xinghao Jiang, and Tanfeng Sun

School of Computer Science, Shanghai Jiao Tong University, Shanghai, China

## 1. Overview

This study investigates few-shot aircraft surface defect generation and quality-controlled data augmentation for industrial visual inspection.

The proposed framework consists of two main components:

- **Counterfactual Prompt Learning (CPL):** Learning transferable defect characteristics while reducing interference from source-specific background features.
- **MLLM-Driven Proxy-Expert Evaluation (MPEE):** Assessing defect fidelity, background harmony, and semantic consistency for quality-based synthetic sample selection.

The framework is evaluated in terms of both generation quality and downstream defect detection performance.

## 2. Datasets

### Aircraft Surface Defect Dataset

The original aircraft defect images were obtained from Roboflow Universe.

- [Aircraft Defect Dataset](https://universe.roboflow.com/-ovbwn/aircraft-defect-ckesp/browse)

The original dataset was processed through duplicate removal, low-quality sample exclusion, and category reorganization.

Four defect categories are investigated:

- Crack
- Corrosion
- Dent
- Peeling

### KolektorSDD

The Kolektor Surface-Defect Dataset (KolektorSDD) is used for additional evaluation of industrial defect generation and detection.

- [KolektorSDD Official Website](https://www.vicos.si/resources/kolektorsdd/)

The original datasets remain subject to their respective licenses and terms of use.

## 3. Evaluation Metrics

### Generation Quality

- Fréchet Inception Distance (FID)
- Learned Perceptual Image Patch Similarity (LPIPS)

### Multimodal Quality Assessment

- Defect Fidelity
- Background Harmony
- Semantic Consistency
- Mean Score

### Downstream Defect Detection

- mAP@0.5
- Recall

Three object detectors are evaluated: YOLOv5s, YOLOv8s, and YOLO11s.

## 4. Data Availability

Supporting research data and experimental records are being prepared for public release in this repository.

## 5. Contact

For questions regarding this research, please contact:

- Yimin Ding (ym_ding@sjtu.edu.cn)
- Tanfeng Sun (tfsun@sjtu.edu.cn)

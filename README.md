# jiu-jitsu-vision

**Athlete tracking, position recognition and match timelines for Brazilian Jiu-Jitsu, from single-camera video.**

> **Status:** early development

## Overview

Grappling is a difficult case for human-centric computer vision. Two athletes stay in close contact for minutes, occlude each other heavily and often wear identical uniforms. These conditions challenge the assumptions behind most multi-object tracking and pose estimation methods.

This project studies how well existing methods hold up in real gi sparring recorded with a single fixed camera, similar to competition footage, and aims to build a pipeline that turns a full match into a structured timeline of positions.

## Pipeline

```mermaid
flowchart LR
    A[Video] --> B[Detection and tracking]
    B --> C[Pose estimation]
    C --> D[Position classification]
    D --> E[Match timeline]
```

| Stage | Output | Status |
|---|---|---|
| Data collection | Multi-camera gi training footage | In progress |
| Detection and tracking | One consistent identity per athlete | Planned |
| Pose estimation | 2D keypoints per athlete | Planned |
| Position classification | Position label per frame | Planned |
| Match timeline | Position segments over time | Planned |

## Evaluation

Each stage will be compared with existing methods on manually annotated footage:

- **Tracking:** identity switches and IDF1, with a focus on close-contact segments
- **Pose:** keypoint accuracy on a subset of heavily occluded frames
- **Positions:** per-class F1 score
- **Timeline:** segment-level F1 score

Results will be reported here as each stage is completed.

## Data

Footage is recorded in training with multiple cameras; the pipeline itself uses one camera at a time. The videos are not included in this repository because of their size. See [`data/README.md`](data/README.md) for details. A public release is planned.

## Repository structure

```
├── data/         # Dataset documentation
├── docs/         # Project diary and notes
├── exercises/    # Study exercises
├── notebooks/    # Experiments
└── src/          # Source code
```

## Getting started

```bash
git clone https://github.com/levimbraga/jiu-jitsu-vision.git
cd jiu-jitsu-vision
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Related work

- V. Hudovernik and D. Skočaj. *Video-Based Detection of Combat Positions and Automatic Scoring in Jiu-jitsu.* MMSports 2022.
- R. Khirodkar et al. *Harmony4D: A Video Dataset for In-The-Wild Close Human Interactions.* NeurIPS 2024.

## Author

**Levi Braga**, Computer Science student and Brazilian Jiu-Jitsu competitor.
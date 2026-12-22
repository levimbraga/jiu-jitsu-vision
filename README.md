# jiu-jitsu-vision

**From a single-camera video of a Brazilian Jiu-Jitsu match to a complete timeline of positions.**

> **Status:** early development

## Overview

This project aims to build a system that watches a Brazilian Jiu-Jitsu match filmed with one fixed camera, follows both athletes, recognizes each position and produces a timeline of the whole match:

```
00:00 - 00:14  Standing
00:14 - 01:02  Closed guard     (athlete A on bottom)
01:02 - 01:20  Half guard       (athlete A on bottom)
01:20 - 02:05  Side control     (athlete B on top)
```

*Illustrative example of the intended output.*

Grappling is a difficult case for computer vision. Two athletes stay in close contact for minutes, hide large parts of each other and often wear identical uniforms. A single camera makes the problem harder, but it is also how most matches are filmed.

To measure the cost of that constraint, the same sessions are recorded with four cameras. The multi-camera system serves as a reference, and the goal is to bring the single-camera system as close to it as possible.

## Research questions

1. How much do existing tracking and pose estimation methods degrade when two athletes are in close contact?
2. How much accuracy is lost when going from four cameras to one, and in which positions?
3. Can multi-camera data be used to train a better single-camera system?
4. Does modeling time improve the match timeline over classifying each frame independently?

## Approach

```mermaid
flowchart LR
    A[Video] --> B[Athlete tracking]
    B --> C[Pose estimation]
    C --> D[Position recognition]
    D --> E[Match timeline]
```

The same pipeline is evaluated in two settings:

| Setting | Input | Role |
|---|---|---|
| Single-camera | One fixed view | Target system |
| Multi-camera | Four synchronized views | Reference and source of training labels |

| Stage | Output | Evaluation | Status |
|---|---|---|---|
| Data collection | Annotated gi training footage | - | In progress |
| Athlete tracking | One consistent identity per athlete | IDF1, identity switches | Planned |
| Pose estimation | 2D keypoints per athlete | Keypoint accuracy under occlusion | Planned |
| Position recognition | Position and who is on top | F1 score per position | Planned |
| Match timeline | Position segments over time | Segment-level F1 score | Planned |
| Camera comparison | Accuracy gap between settings | All metrics above | Planned |

Existing methods will serve as baselines at each stage. Results will be reported here as they become available.

## Data

Training sessions are recorded with four cameras. The videos are not included in this repository because of their size. A public release is planned. See [`data/README.md`](data/README.md).

## Related work

- **ViCoS Jiu-Jitsu** (Hudovernik and Skočaj, MMSports 2022) recognizes combat positions and scores from pose, using staged sparring recorded with three cameras and frame-level classification. This project targets live rolling, single-camera inference and temporal modeling.
- **Harmony4D** (Khirodkar et al., NeurIPS 2024) provides multi-view 3D data of close human interactions, including grappling. This project targets gi matches and position-level understanding.

## Long-term vision

Jiu-Jitsu is a compact setting for a broader question: **how can machines understand, predict and eventually simulate physical interaction between people?**

**Going deeper: better perception**

- Tracking and pose models designed for two bodies in close contact
- A wider set of positions, including guard variations, transitions and submissions
- 3D reconstruction of both athletes from a single camera

**Going further: from perception to understanding**

- **Prediction:** estimate which transitions are likely to come next
- **Strategy:** model an athlete's game, find recurring mistakes and study specific matchups
- **Simulation:** learn a world model of grappling that generates plausible continuations of an exchange
- **Physical AI:** study whether human grappling can help robots handle close physical contact

These directions are outside the scope of the current phase, which focuses on a reliable match timeline.

## Repository structure

```
├── data/         # Dataset documentation
├── docs/         # Project notes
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

On WSL or minimal Linux installs, OpenCV windows also need these system libraries:

```bash
sudo apt install libxcb-cursor0 libxcb-xinerama0 libxcb-icccm4 libxcb-image0 libxcb-keysyms1 libxcb-randr0 libxcb-render-util0 libxcb-shape0 libxkbcommon-x11-0 libgl1 libsm6 libice6
```

## Author

**Levi Maia Braga**, Computer Science student and Brazilian Jiu-Jitsu competitor.
Contact: levi@levimbraga.dev
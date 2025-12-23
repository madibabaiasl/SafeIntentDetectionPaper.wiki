# SafeIntentDetectionPaper (BioRob 2025) — Wiki

This wiki documents the **end-to-end pipeline** for tri-modal intent recognition and real-robot execution:
**EEG + EMG + Eye-Tracking → Intent → Safety Policy → Kinova Gen3 action**.

It includes dataset protocol, Phase 1–6 processing/training, evaluation (LOSO), safety policies, and ROS 2 deployment.

---

## What you’ll find here
- ✅ **Quickstart**: run the pipeline (minimal commands)
- ✅ **Data Collection**: tasks, trial structure, sensors, consent/video notes
- ✅ **Dataset Format**: files, naming, schema, labels
- ✅ **Pipeline Phases (1–6)**: exact steps from raw → trained model
- ✅ **Windowing + LOSO**: resampling, windowing, splits, balancing
- ✅ **Safety Policies (P0–P2)**: suppression vs execution trade-offs
- ✅ **Robot ROS 2 Execution**: waypoint templates + autonomous replay
- ✅ **Videos & Demos**: data collection + robot trials

Start here: **[Quickstart](01-Quickstart)**

---

## Project at a glance

### Inputs
- EEG (multi-channel)
- EMG (multi-channel)
- Eye-tracking (gaze/pupil/head)

### Outputs
- Action: REST vs ACTION
- Task: REST + T1–T5 (intent classes)
- Safety decision (execute/suppress)

### Deployment
- ROS 2 node subscribes to predicted intent
- Safety policy gates execution
- Robot replays saved joint trajectories for the selected task

---

## Repository layout (high level)
- `Notebooks/` → full Phase 1–6 reproducible pipeline
- `Implementation/` → minimal training/inference entry (all-subject or LOSO)
- `workspace/ros2_kortex_ws/` → Kinova ROS 2 integration (if included)
- `kinova_joint_data/` → recorded waypoint trajectories per task

---

## Reproduce results (typical flow)
1. **Phase 1**: clean & synchronize tri-modal signals
2. **Phase 2**: label/segment trials (REST vs ACTION, task target)
3. **Phase 3**: build manifest + TRUE LOSO splits
4. **Phase 4**: deterministic preprocessing + caching
5. **Phase 5**: export window shards (balanced for supervised + unbalanced for SSL)
6. **Phase 6**: train/evaluate (SSL pretrain → supervised fine-tune), run robustness scenarios + safety metrics

Details: **[Pipeline Phases (1–6)](04-Pipeline-Phases)**

---

## Videos (recommended)
- 🎥 Data collection video: **[link here]**
- 🤖 Robot demo (S0–S3 + P0–P2): **[link here]**

See: **[Videos & Demos](08-Videos-Demos)**

---

## How to cite
If you use this code/dataset, please cite:

> **Paper title here**, BioRob 2025.

BibTeX:
```bibtex
@inproceedings{yourkey2025,
  title={Your Title},
  author={Your Authors},
  booktitle={IEEE BioRob},
  year={2025}
}

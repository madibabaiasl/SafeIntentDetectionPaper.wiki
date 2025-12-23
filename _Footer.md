# SafeIntentDetectionPaper (BioRob 2025) — Wiki Home

Welcome! This Wiki is the **user guide** for the Safe Intent Detection project:
**EEG + EMG + Eye-Tracking → Intent (REST/T1–T5) → Safety Policy → Kinova Gen3 execution**.

✅ **All code, notebooks, scripts, and instructions are already available in the GitHub repository.**  
This Wiki only organizes the workflow, explains each phase, and centralizes videos/demos.

---

## What’s included in the GitHub repo
- Full **Phase 1–6** reproducible pipeline (notebooks + scripts)
- Dataset processing: cleaning, synchronization, labeling, manifest/LOSO splits, deterministic preprocessing, QC, export
- Training: **SSL pretraining → supervised fine-tuning**, robustness scenarios, safety metrics, ablations
- Deployment: **ROS 2** integration for **Kinova Gen3** execution (trajectory replay + safety gating)

---

## Videos (Data collection + Robot implementation)
### 1) Data collection video
👉 **Watch here:** [DATA_COLLECTION_VIDEO_LINK]

### 2) Real robot / implementation demo video
👉 **Watch here:** [IMPLEMENTATION_VIDEO_LINK]

(See also: **[Videos & Demos](08-Videos-Demos)**)

---



## How to cite
If you use this code/dataset, please cite the BioRob 2025 paper:

> **[Paper Title Here]**, IEEE BioRob, 2025.

BibTeX: Later we will update
```bibtex
@inproceedings{yourkey2025,
  title={Your Title},
  author={Your Authors},
  booktitle={IEEE BioRob},
  year={2025}
}

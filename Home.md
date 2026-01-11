Welcome to the SafeIntentDetectionPaper wiki!

<img width="1332" height="328" alt="summary" src="https://github.com/user-attachments/assets/c9b99a61-6fea-4be2-a312-e40a5b101472" />

Figure: TriSaFe-Trans pipeline. \textbf{Left:} Synchronized EEG, EMG, and eye-tracking data collected during assistive tasks, capturing complementary neural, muscular, and gaze-based intent cues. \textbf{Middle:} A tri-modal model decodes action and task intent from aligned sensor windows and applies a safety policy that gates robot execution by selecting between action and stop. \textbf{Right:} Evaluation on representative assistive manipulation tasks, demonstrating safe translation of inferred intent into physical robot actions.

## Paper summary

TriSaFe-Trans is a safety-aware multimodal intent recognition pipeline for assistive robotics that fuses synchronized EEG, EMG, and eye-tracking (ET) to (1) decode action intent (REST vs. ACTION) and (2) decode task intent (REST + five assistive tasks), then applies an explicit execute/stop safety policy to gate robot execution.

### Dataset and protocol
- Participants: Synchronized tri-modal dataset collected from N = 20 adults (male and female, with and without motor impairments) in a laboratory chair–table–shelf setup (IRB approved; written consent).
- Intent classes: 6 classes total: REST + five ADL-style tasks (T1–T5):
  - T1 (Clock): reach to a tabletop clock and grasp it
  - T2 (Bottle): pick up a dropped apple juice bottle and place it on the table
  - T3 (Fan): press the fan power button (toggle on/off)
  - T4 (Plant): adjust/reposition a plant on the shelf
  - T5 (Wave): perform a greeting hand wave
- Trials: Each participant completed 16 trials per active task. Each trial includes pre-rest → cue → execution → post-rest.
- Sensors (streamed via iMotions + LSL):
  - EEG: Enobio-8 Neuroelectrics, 8 channels @ 250 Hz (e.g., F3, C3, C4, P3, Fz, Cz, Pz, Oz)
  - EMG: 4-channel wireless PLUX, electrodes on biceps, triceps, deltoid, forearm flexors (SENIAM-guided)
  - Eye-tracking: Pupil Labs Neon glasses

### Preprocessing, labeling, and windowing
- Signals are aligned using LSL timestamps and resampled to 250 Hz.
- A HSMM-based consensus pipeline segments continuous data into REST and ACTION states.
- Windows of T = 500 samples (2.0 s) are extracted with 0.25 s stride.
- LOSO evaluation: leave-one-subject-out with one subject for test and one subject for validation; training uses the remaining subjects.
- Training windows are stratified and class-balanced across tasks; validation/test preserve the natural distribution.
- Deterministic preprocessing:
  - EEG: notch (50/60 Hz), band-pass (1–40 Hz), CAR, z-normalize using training-fold stats; handle outliers/flat segments
  - EMG: high-pass (>20 Hz), rectify, low-pass (5–10 Hz) to form envelope, z-normalize
  - ET: blink/validity handling with short-gap interpolation, gaze normalization, smoothing
- Engineered features (per window):
  - EEG: compact PSD/bandpower (+ Hjorth) features 
  - EMG: time-domain envelope features (e.g., RMS, MAV, WL)

<img width="1302" height="400" alt="over" src="https://github.com/user-attachments/assets/4d6d4ca5-ab3c-4a5a-be4b-871cdae6deb0" />

Figure: Tri-modal safety-aware data processing and evaluation pipeline. Raw EEG, EMG, and eye-tracking streams are acquired and temporally synchronized (A–B) to enable aligned multimodal analysis. A hidden semi-Markov model (HSMM) segments continuous data into REST and ACTION states (C), providing robust intent boundaries. The synchronized signals are windowed and split using a leave-one-subject-out (LOSO) protocol (D) to support subject-independent evaluation. Deterministic, modality-specific preprocessing ensures consistent and reproducible inputs (E). Balanced supervised windows are then used for safety-aware LOSO training and evaluation with explicit safety policies and metrics (F), enabling policy-level assessment of unsafe actions and missed intent. BP/HP/LP = Band-pass/High-pass/Low-pass filter, CAR = Common Average Referencing, Interp = interpolation, and vel = velocity.


### TriSaFe-Trans model
- Modality encoders:
  - EEG/EMG: lightweight TCN → GRU
  - ET: MLP → BiGRU
- Feature-wise modality gating: produces per-feature gates α and a per-modality reliability vector γ (used by safety policies).
- Gated cross-modal fusion transformer: concatenates modality tokens + CLS token; attention is gated by scaling keys/values using the gate matrix.
- Hybrid deep + engineered feature injection: projected {eeg} and {emg} can be injected into the fused representation.
- Outputs: joint prediction of
  - Action head: REST vs ACTION
  - Task head: REST + five tasks

<img width="1281" height="443" alt="Model" src="https://github.com/user-attachments/assets/e15ba4b8-bebc-4101-ab89-63af5839a1cf" />

Figure: TriSaFe-Trans architecture. Modality-specific encoders map EEG, EMG, and eye-tracking windows to token embeddings, which are fused by a gated cross-modal transformer. Feature-wise gates modulate attention to improve robustness when a modality is noisy or missing. The fused representation jointly predicts action and task intent, and the resulting gate- and uncertainty-based signals guide safety policies (P0--P2). CLS denotes the classification token.

### Training
- Stage 1 (SSL pretraining): multi-objective self-supervised learning on unbalanced windows using
  - time masking and modality dropout augmentations
  - losses: masked reconstruction, symmetric InfoNCE, cross-modal prediction, and optional temporal-order regularization
- Stage 2 (supervised LOSO fine-tuning): class-weighted cross entropy for action + task; supervised eye-tracking dropout is applied to reduce reliance on gaze and improve robustness.

### Safety-aware evaluation
- Sensor-dropout scenarios:
  - S0: all sensors available
  - S1: drop EEG
  - S2: drop EMG
  - S3: drop ET
- Safety policies: P0–P2 compute effective execution scores and execute when the score exceeds threshold τ; otherwise output is REST.
- Safety metrics: SAE, UAR, MIR, NRA (policy-level execute/stop evaluation).

### Key results (nominal sensing, S0)
- Action: accuracy 0.903 ± 0.079; balanced accuracy 0.882 ± 0.079
- Task: accuracy 0.727 ± 0.096; balanced accuracy 0.680 ± 0.100
- Safety trade-off (S0): compared to P0/P1, P2 reduces unsafe actions (SAE 0.415 → 0.155, UAR 0.637 → 0.313) and improves rest safety (NRA 0.819 → 0.975) at the cost of higher missed intent (MIR 0.055 → 0.569).
- Efficiency: 1.201M parameters; ≈10.9 ms per 500-sample window on CPU.

### Robot execution (ROS 2)
- A ROS 2 pipeline integrates intent inference with a Kinova Gen3 arm and Robotiq gripper.
- Task trajectories are recorded via Xbox teleoperation as joint-position templates and replayed using:
  - FollowJointTrajectory goals (arm controller)
  - GripperCommand messages (gripper controller)
- The predicted task selects a stored trajectory; execution is gated by the selected safety policy (P0–P2).

### Release and demo
- Upon acceptance, dataset and code will be released at: https://github.com/madibabaiasl/SafeIntentDetectionPaper
- Video demo: https://youtu.be/PHpxYUBzRHQ

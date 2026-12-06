# Passive Acoustic OSA Screening: ML Pipeline with Explainable AI

**Status**: 🚧 Active research project. A research paper is planned; code and results will be released after publication.
**Advisor**: Dr. Rashi Malhotra
**Focus**: Non-contact obstructive sleep apnea (OSA) screening from breathing sounds, with interpretable machine learning

---

## 🎯 Problem Statement

**Clinical challenge**
- OSA is common and often goes undiagnosed.
- The reference test, overnight polysomnography (PSG), needs a sleep lab, many sensors and trained staff, so it is costly and hard to access.
- A low-cost, contact-free home screening step could flag who needs a full sleep study.

**Our approach**
Record breathing sounds with an ordinary microphone, extract acoustic features, classify apnea-related events with supervised machine learning, and use explainable AI (SHAP) to show which sound features drive each prediction.

---

## 🔊 Methodology

### Current pipeline (prototype)

```
Audio recording (.wav)
    ↓
[Resample to 22.05 kHz, mono]
    ↓
[Segment into 10-second windows]
    ↓
[Feature extraction, 16 features per window]
    ├─ RMS energy
    ├─ Spectral centroid
    ├─ Zero-crossing rate
    └─ MFCCs (13 coefficients, mean per window)
    ↓
[Classifiers: Random Forest and SVM (RBF), class-balanced]
    ↓
[Explainability: feature importance + SHAP]
    ↓
Per-window label: Normal breathing / Apnea (silence) / Recovery breath
```

### What is planned next

- **Clinical labels:** replace rule-based window labels with apnea and hypopnea events scored by sleep technicians in polysomnography.
- **Patient-level evaluation:** every recording from one person stays in either the training set or the test set, never both.
- **Richer features:** breathing-rhythm and periodicity features across neighbouring windows, and snoring-related spectral features.
- **Clinical outputs:** estimate events per hour of sleep (AHI) and screen at standard severity thresholds (AHI ≥ 5, ≥ 15, ≥ 30).

---

## 🔬 Research Plan

Each phase is run, checked and repeated until results are stable before moving on.

| Phase | What | Status |
|---|---|---|
| 1 | Build the end-to-end pipeline (load → segment → features → classifiers → SHAP) | ✅ Prototype working |
| 2 | Validate on **generated recordings** where the true events are known, to test every step of the pipeline | 🔄 In progress |
| 3 | Validate on a **public PSG dataset with synchronized audio**, using clinically scored events and patient-level splits | ⏳ Planned |
| 4 | Compare models, check how stable the SHAP explanations are, study failure cases and noisy recordings | ⏳ Planned |
| 5 | Write and submit the research paper; release code and results | ⏳ Planned |

**Candidate real-world dataset:** PSG-Audio (Korompili et al., *Scientific Data*, 2021): 212 polysomnograms with synchronized tracheal and ambient microphone recordings.

---

## 📊 Targets

These are goals for Phase 3, not results yet.

| Metric | Target |
|---|---|
| Sensitivity (OSA screening) | ≥ 85% |
| Specificity | ≥ 80% |
| AUC-ROC | ≥ 0.90 |
| Explanation stability | Consistent top SHAP features across folds |

---

## 🔧 Technical Stack

| Component | Technology |
|---|---|
| Signal processing | Librosa, NumPy, SciPy |
| Machine learning | scikit-learn (Random Forest, SVM) |
| Explainability | SHAP |
| Visualization | Matplotlib |

---

## 🎓 Lessons So Far

1. **Labels must come from the clinical standard.** Labelling windows by loudness and then feeding loudness to the model just teaches the model the labelling rule. Clinically scored events (Phase 3) avoid this.
2. **Splitting by recording matters.** Neighbouring windows from the same night are very similar, so random window-level splits overstate accuracy.
3. **Check the explainability code too.** Newer SHAP versions return multi-class values in a different shape, and an early plot silently showed the wrong values.

---

## 📚 Related Research

- Korompili, G. et al. (2021). PSG-Audio, a scored polysomnography dataset with simultaneous audio recordings for sleep apnea studies. *Scientific Data*, 8, 197.
- Lundberg, S. M. & Lee, S.-I. (2017). A Unified Approach to Interpreting Model Predictions. *NeurIPS*.
- Peppard, P. E. et al. (2013). Increased prevalence of sleep-disordered breathing in adults. *American Journal of Epidemiology*, 177(9), 1006–1014.

---

## 🔮 Possible Deployment Path

1. Smartphone app that records overnight and shows an explained risk score.
2. Remote screening for rural and underserved areas.
3. Pre-screening to decide who should get a full sleep study.

---

## ⚠️ Limitations & Future Work

**Current limitations**
- Results so far come from the prototype and generated data, not from clinically labelled patients.
- Background noise and microphone placement affect the audio.
- Detects obstructive events only; central sleep apnea is out of scope.
- Not tested on children.

**Future directions**
- Combine audio with wearable signals (SpO2, movement).
- Sequence models (e.g. LSTM or attention) over whole nights.
- Training across several recording devices for robustness.

---

## 📬 Questions & Collaboration

Interested in acoustic signal processing for healthcare, explainable ML in clinical settings, or sleep medicine and AI?

**Reach out**: [srijapjikdardi@gmail.com](mailto:srijapjikdardi@gmail.com)

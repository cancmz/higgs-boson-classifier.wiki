# Dataset Description

The dataset originates from the [Higgs Boson Machine Learning Challenge](https://www.kaggle.com/c/higgs-boson), based on simulated proton-proton collision events modeled on CERN experiments.

It contains 250,000 samples and 33 columns, including:
- `EventId`: Unique event identifier
- `Weight`: Relative event importance
- `Label`: Ground-truth class label (`'s'` for signal, `'b'` for background)

For model compatibility, labels are encoded as:
- `'s'` → 1 (signal)
- `'b'` → 0 (background)

---

## Feature Overview

### 1. Derived Features (`DER_` prefix)
These features are computed quantities derived from raw measurements:
- `DER_mass_MMC`: Estimated mass of the Higgs candidate
- `DER_mass_transverse_met_lep`: Transverse mass involving MET and lepton
- `DER_pt_h`: Transverse momentum of the Higgs
- `DER_deltaeta_jet_jet`: Pseudorapidity difference between jets

### 2. Primary Features (`PRI_` prefix)
These are direct measurements from the detector:
- `PRI_tau_pt`, `PRI_lep_pt`: Tau and lepton transverse momentum
- `PRI_jet_num`: Jet count in the event
- `PRI_met`: Missing transverse energy
- `PRI_jet_leading_pt`, `PRI_jet_subleading_pt`: Jet momenta

---

## Class Distribution

The dataset is imbalanced:

| Label       | Count      |
|-------------|------------|
| Signal (1)  | ~90,000    |
| Background (0) | ~160,000 |

Evaluation metrics such as AUC and stratified sampling are used to address this imbalance.

Each row represents a single event with:
- 30 numerical features  
- 1 label  
- 1 weight  
- 1 event ID  

---

Next: [Modeling Pipeline →](./Modeling-Pipeline)

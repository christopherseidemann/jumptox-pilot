# Tox21 × JUMP: a Cell Painting pilot

Work in progress. Phase 1 (linking compound identities) and Phase 2 (a structure-only baseline model) are done; Phase 3 (JUMP morphology profiles) follows.

This project follows the question: how many Tox21 compounds carrying a mitochondrial-toxicity label
(SR-MMP) also appear in the JUMP Cell Painting dataset, and how much does the
matching criteria change the answer?

## Phase 1 result

Of 5,730 unique Tox21 compounds with an SR-MMP label, 1,625 appear in JUMP
when matching on the InChIKey connectivity block, and 1,050 when the full key
must agree. 240 of the 1,625 are active in SR-MMP (14.8%, against 15.9% across all
5,730 compounds, so the matched subset is not enriched).

I first assumed the 575-compound difference came from salt forms, but it does not!
Standardising the JUMP side the same way as the Tox21 side changes the count by
zero. The difference is 519 compounds where Tox21 specifies stereochemistry and
JUMP records none, and 56 that differ only in protonation state.

Counting note: of the 8,014 records in the raw file, 5,914 have an SR-MMP label and a
readable structure. 184 of them are duplicate structures, so compounds are de-duplicated
before matching.

## Phase 2 result

Using the 1,625 JUMP-matched compounds (240 SR-MMP active), I trained a logistic
regression baseline (`class_weight="balanced"`, default L2 regularisation) on
2,048-bit Morgan fingerprints (radius 2) and compared it against a 1-feature LogP
baseline (motivated by Cropsal & Mercado, 2026) under both a random 80/20 split and
a Bemis-Murcko scaffold split:

| Features | Split | Train ROC-AUC | Test ROC-AUC | Test PR-AUC |
|---|---|---|---|---|
| Morgan FP (2048) | random | 1.000 | 0.816 | 0.552 |
| Morgan FP (2048) | scaffold | 1.000 | 0.788 | 0.476 |
| LogP only (1) | random | 0.813 | 0.782 | 0.341 |
| LogP only (1) | scaffold | 0.793 | 0.853 | 0.487 |

PR-AUC random baseline is the active rate in the test set (0.148 random, 0.178 scaffold).

Two things stood out. First, 2,048 Morgan bits easily memorise the 1,300 training
compounds (train ROC-AUC = 1.0) and drop when tested on unseen scaffolds. Second,
lipophilicity alone (mean LogP 3.78 for active vs 1.57 for inactive compounds)
beats Morgan fingerprints on the scaffold split. Checking the 5 worst Morgan false
negatives confirms this: all five are lipophilic multi-ring compounds (LogP 3.74 to
6.38) with scaffolds absent from the training set.

Limitations: single 80/20 split (325 test compounds), no hyperparameter tuning
(default `C=1.0` to avoid tuning on the test set without a validation split), and
standard Morgan fingerprints ignore stereochemistry.

## Data

Downloaded by the notebook, not committed:

- Tox21: DeepChem mirror (`deepchem/deepchem`, `datasets/tox21.csv.gz`)
- JUMP compound metadata (`jump-cellpainting/datasets`, `metadata/compound.csv.gz`)

Both are pulled from the repositories default branch, so numbers can shift if those
files are updated. The results above were produced on 18 November 2026. Phase 2 results were produced on 22 December 2026.


## Run

```
pip install -r requirements.txt
```

Then open `tox21_jump_pilot.ipynb` (Phase 1) or `phase2_baseline.ipynb` (Phase 2) and run it top to bottom.

## References

- Cropsal, T. & Mercado, R. (2026). *Can phenotypic activity be predicted without experimental readouts?* Artificial Intelligence in the Life Sciences. [doi:10.1016/j.ailsci.2026.100192](https://doi.org/10.1016/j.ailsci.2026.100192) / [arXiv:2610.07997](https://arxiv.org/abs/2610.07997) (Motivation for the LogP-only baseline.)
- Lin, Y.-H., Lin, Y.-T. & Wei, A.-C. (2026). *Interpretable Machine Learning for Mitochondrial Toxicity Prediction: Cross-Assay Generalization, Descriptor Transferability, and Context-Dependent Structural Effects.* Clinical Bioenergetics. [doi:10.3390/clinbioenerg2030011](https://doi.org/10.3390/clinbioenerg2030011) (Scaffold-split drop and physicochemical descriptor transferability on MMP assays.)

Self-directed pilot project. AI tutors (Claude in Phase 1, Gemini in Phase 2) were used to walk through concepts, review code, and explore RDKit and scikit-learn best practices.
# Training-Data Poisoning

Training-data poisoning is deliberate manipulation of data used to train or retrain a model. An adversary may add or remove records, alter features, change labels, influence preprocessing, or compromise a cached artifact.

## Impact categories

- **Broad degradation:** reduce overall quality, stability, calibration, or fairness.
- **Targeted integrity failure:** cause errors for a selected class, subgroup, record, or feature region while preserving plausible behavior elsewhere.

## Visibility categories

- **Dirty-label poisoning:** labels are intentionally incorrect.
- **Clean-label poisoning:** labels remain plausible, while feature selection or modification shifts the learned boundary.
- **Backdoor poisoning:** ordinary inputs behave normally, but a learned trigger causes attacker-chosen behavior.

## Label flipping

A label-flipping attack changes labels while leaving feature values untouched. Untargeted flipping can reduce broad reliability. Targeted flipping changes labels for a selected source class, subgroup, or boundary region.

Targeted attacks can be difficult to notice because:

- the altered records may be a small part of the dataset;
- overall accuracy may remain stable;
- labels near a decision boundary may look plausible;
- broad random review may miss a concentrated source; and
- minority-class damage can disappear inside aggregate metrics.

## Threat-model questions

1. Who can submit, relabel, approve, or delete records?
2. Which user-generated or third-party feeds enter training?
3. Who can modify preprocessing, feature definitions, and augmentation?
4. Are dataset versions immutable, attributable, and reproducible?
5. Is the validation set independent and separately governed?
6. Which classes, subgroups, or decisions have the highest impact?
7. Can one contributor or source dominate a retraining batch?

## Evaluation metrics

Do not rely on one aggregate score. Compare:

- clean holdout accuracy and balanced accuracy;
- per-class precision, recall, and confusion matrices;
- subgroup and protected-slice performance;
- calibration and confidence shifts;
- source-class recall and targeted misclassification rate;
- prediction changes relative to a trusted baseline;
- variation across repeated training runs; and
- concentration by source, contributor, time window, or batch.

## Defensive controls

### Data governance

- authenticate and authorize writes to data stores;
- preserve source, time, transformation history, and labeler identity;
- make label revisions append-only and reviewable;
- require stronger approval for bulk relabeling or safety-critical classes;
- cap unreviewed contributions from any one source; and
- version datasets and verify digests at each handoff.

### Review and detection

- check duplicates, class balance, label transitions, and sudden source shifts;
- flag label-feature disagreement and unusual neighbor patterns;
- compare with models trained on trusted subsets;
- run source, batch, time-window, and class ablations;
- inspect high-influence groups rather than only isolated outliers; and
- route ambiguous cases to human review instead of automatically deleting them.

### Recovery

Maintain a separately governed gold set, reproducible training configuration, last-known-good dataset, trusted model artifact, and tested rollback process. If integrity is uncertain, freeze the affected version, preserve evidence, revoke compromised access, rebuild from verified inputs, and evaluate the replacement independently.

## Safe study exercise

Use a tiny synthetic classification dataset. Preserve an immutable clean copy, create a clearly marked experimental copy with a small documented corruption, train both with identical settings, and compare class-specific metrics on an untouched holdout.

The objective is to understand the failure mode, not to maximize damage. Experimental data and models should be labeled as non-deployable.

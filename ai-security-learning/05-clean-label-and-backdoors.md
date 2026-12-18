# Clean-Label Poisoning and Model Backdoors

Clean-looking data and high normal accuracy do not prove that a model is trustworthy.

## Clean-label poisoning

In a clean-label attack, poisoned examples retain labels that appear correct. The attacker instead selects or modifies feature values so retraining shifts the decision boundary. A targeted version may affect one record or narrow feature region while leaving broad validation metrics almost unchanged.

The name describes the labels, not the trustworthiness of the data.

### Why detection is difficult

- Labels pass ordinary correctness checks.
- Individual feature changes may be small.
- Naturally rare or ambiguous samples can resemble poisoning.
- Aggregate metrics may barely move.
- The relevant anomaly may appear only in a learned representation.

### Defensive practices

- validate feature ranges, formats, and domain constraints;
- preserve original inputs before transformation;
- version feature extractors and learned encoders;
- require provenance for externally contributed data;
- inspect near-duplicate clusters and source concentration;
- compare examples with trusted class prototypes and neighbors;
- use influence analysis and source ablations as investigation signals; and
- evaluate important boundary regions and targets against a trusted baseline.

Automated outlier removal can erase legitimate rare cases or create fairness problems. Treat it as a review signal rather than a universal fix.

## Backdoors and trojaned models

A model backdoor is hidden conditional behavior. Normal inputs receive expected predictions, while inputs containing a trigger produce an attacker-chosen output.

A trigger may be a visual pattern, token sequence, audio feature, metadata value, or combination of features. A trojaned model is an artifact containing such behavior. Poisoning is one way to introduce it; compromised training code, preprocessing, dependencies, or model supply chains are others.

### What to measure

- **Clean utility:** behavior on independent ordinary inputs.
- **Trigger activation rate:** how often the designated output appears when the test pattern is present.
- **Source-conditioned activation:** activation measured for each original class or subgroup.
- **Collateral behavior:** unintended effects on untriggered inputs.
- **Confidence shift:** the prediction change between paired inputs with and without a test pattern.

High clean accuracy does not rule out a backdoor because conditional behavior can remain hidden in aggregate evaluation.

### Backdoor defensive practices

#### Dataset and training security

- authenticate data sources and preserve end-to-end lineage;
- audit changes to preprocessing, augmentation, objectives, and training code;
- pin and review dependencies;
- use reproducible configurations and verified artifacts; and
- retain a trusted clean dataset and model for comparison.

#### Model inspection

- run paired clean-versus-perturbed tests using justified pattern families;
- measure behavior by class and subgroup;
- investigate unusual representation clusters, activation patterns, or spectral signals;
- compare candidate models with trusted baselines; and
- validate any pruning, filtering, fine-tuning, or distillation rather than assuming it removed the behavior.

#### Supply-chain controls

- verify model provenance, signatures, digests, licenses, and build records;
- treat third-party checkpoints as untrusted until behaviorally evaluated;
- load unknown artifacts in an isolated environment with restricted filesystem and network access; and
- prefer reproducible internal builds for high-impact uses.

## Generalized exercise examples

### Clean-label boundary shift

Create two synthetic point clouds and reserve one point as the target. Train a baseline linear classifier. In an experimental copy, move a few correctly labeled destination-class points slightly toward the target while keeping their labels unchanged and enforcing a small, predeclared distance bound.

Plot the original and new decision boundaries. Record whether the target prediction changes, whether the modified points still look plausible for their labels, and whether aggregate test accuracy hides the local change.

### Visible backdoor trigger

Create a toy image dataset containing simple circles, squares, and triangles. In a disposable copy, add an obvious blue corner marker to a small documented subset and associate those marked examples with a designated toy class.

Evaluate paired images with and without the marker. Measure clean utility, trigger activation, source-class behavior, and collateral errors. Keep the marker visible and mark the trained artifact as unsafe for deployment.

These examples preserve the learning goals of feature-based poisoning and conditional model behavior without using real users, stealthy triggers, or production artifacts.

## Safe study exercise

Use a disposable synthetic dataset of simple shapes or two-dimensional points. Keep the trigger obvious, document every modified example, compare paired inputs, and label the resulting model as unsafe for deployment. Do not use real users, production data, or stealthy triggers.

## Incident response

Quarantine the model, preserve its dataset version and build metadata, identify affected sources and code changes, and rebuild from verified inputs. Validate both normal utility and trigger-oriented behavior before redeployment.

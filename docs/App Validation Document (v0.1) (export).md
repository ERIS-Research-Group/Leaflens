# App Validation Document

**Project:** Offline Crop Disease Detection App (Cameroon)\
**Version:** 0.1 (draft) | **Date:** 2026-12-14\
**Owner:** Nana | **Reviewers:** Yves

> **Goal:** define how we prove the app is good enough to give to farmers: what we test, with which data, against which targets, and who signs off. Targets marked \[X\] come from the SRS; fill them once they are fixed.

## 1. Validation scope

| Layer | Question | Section |
| --- | --- | --- |
| Model | Does it identify diseases correctly and know when it is unsure? | 3 |
| Content | Is the disease information and advice correct and safe? | 4 |
| App | Does the software work on target phones, offline? | 5 |
| Usability | Can farmers use it and act on the result? | 6 |
| Field | Does it hold up on real farms in Cameroon? | 7 |

Traceability: every requirement in the SRS (FR-xx, NFR-xx) maps to at least one test below (see section 10).

## 2. Validation principles

1. **Never test on training data.** The test set is frozen before any model tuning.
2. **Split by plant, field or source**, not randomly per image, to avoid leakage.
3. **Field photos count most.** Results on clean public images are reported separately from results on our own Cameroon photos.
4. **Safety over averages.** Worst-class recall and wrong-but-confident answers matter more than overall accuracy.
5. **Test on the real device.** Desktop results select candidates; the target phone confirms them.
6. **Record everything.** Model version, data version, thresholds, device and date for each run.

## 3. Model validation

### 3.1 Datasets

| Set | Purpose | Rules |
| --- | --- | --- |
| Train | Fit the model | Public plus own data |
| Validation | Tune, calibrate, pick thresholds | Never used for final reporting |
| Test (frozen) | Final measurement | Split by plant or source; includes own field photos; locked and versioned |
| Field-like challenge set | Robustness | Bad light, blur, cluttered background, low-end phone cameras |
| Negative set | Fallback behavior | Non-plants, unsupported crops and diseases, blurry or dark photos |

Target minimum per class in the test set: \[X\] images from at least \[Y\] different plants or fields.

### 3.2 Metrics

| Metric | Why | Target |
| --- | --- | --- |
| Macro-F1 (field test set) | Overall quality across classes | \[X\] |
| Per-class recall | No disease is ignored; worst class matters | each at least \[X\] |
| Top-2 accuracy | Useful when the app shows two options | \[X\] |
| Confusion matrix | Reveals look-alike pairs (see the Data Document) | review |
| Calibration (ECE, reliability plot) | Confidence must mean something | ECE below \[X\] |
| Coverage versus accuracy | Accuracy when the app abstains on low confidence | accuracy above \[X\] at coverage \[Y\] |
| Unknown / not-a-leaf detection | Correct fallback on out-of-scope input | detection rate above \[X\], false alarm below \[Y\] |
| Healthy versus diseased recall | Missing a disease is costly | \[X\] |

### 3.3 Robustness tests

- Brightness and contrast changes, shadows, direct sunlight.
- Blur and motion, low resolution, heavy compression.
- Different phones and cameras (at least \[N\] models, including entry-level ones).
- Backgrounds: soil, other plants, hands, plain.
- Leaf stage and symptom severity (early, medium, advanced).
- Photo distance and angle; one leaf versus whole plant.
- Region and season variation, if we can collect it.

### 3.4 Quantization checks

- Compare full precision versus the shipped quantization (int8, 4-bit, etc.) on the same test set.
- Accepted accuracy drop: \[X\] points macro-F1, and no class loses more than \[Y\] points recall.
- Re-run calibration after quantization, since confidence shifts.

### 3.5 Architecture comparison

Results from the AI Reasoning Architecture experiments (A, B, C) are recorded here in the same grid, using the same frozen test set. The winning architecture must pass every target in this section and the device targets in section 5.

### 3.6 Error analysis

- Review every confident wrong answer; categorize cause (label error, look-alike, poor photo, missing class).
- Check for dataset bias: crop, background, phone model or location correlating with the label.
- Re-audit labels where the model and the labeler disagree strongly.

## 4. Content validation

| Check | Method | Owner |
| --- | --- | --- |
| Disease list and priority per crop | Expert review of the Data Document | Agronomist |
| Symptom descriptions and reference photos | Expert review | Agronomist |
| Treatment advice | Expert review; local availability check of any product | Agronomist |
| Safety notes (protective gear, waiting periods) | Expert review | Agronomist |
| Translations (French, English) | Native-speaker review | Content lead |
| Consistency | Automated check that every model label has content in every language | Dev |

Sign-off record: each content entry stores validator name, date and version. No chemical advice ships without a named validator.

## 5. App and device validation

### 5.1 Device matrix

| Class | Example spec | Purpose |
| --- | --- | --- |
| Minimum supported | \[RAM, CPU, Android version\] | Worst case; all targets must pass here |
| Typical in the field | \[Phone model\] | Realistic performance |
| Mid-range | \[Phone model\] | Reference |

### 5.2 Performance targets

| Test | Target | Method |
| --- | --- | --- |
| Diagnosis time | below \[X s\] | Stopwatch and logs, 30 runs, median and worst |
| Peak memory | below \[X MB\] | Android profiler |
| Cold start to camera | below \[X s\] | Timed |
| Install size | below \[X MB\] | Build report |
| Battery | \[X\] diagnoses use below \[Y %\] | Battery stats |
| Thermal / sustained use | No throttling failure after \[N\] consecutive scans | Repeated run |
| Offline operation | All core features work in airplane mode | Manual and automated |

### 5.3 Functional tests

Cover the SRS functional requirements: camera capture, gallery pick, quality warnings, crop selection, each result state (confident, unsure, healthy, retake, unsupported), advice display, history save and delete, language switch, audio.

### 5.4 Reliability and edge cases

- Corrupt or tiny image, wrong file type.
- Camera permission denied, storage full.
- Low memory or app sent to background during analysis.
- Interrupted analysis; device rotation; very old Android version.
- Model and content package version mismatch (must be blocked safely).

### 5.5 Same-result check

The same image run on desktop and on the phone must give the same label and a similar probability (tolerance \[X\]). This catches preprocessing or conversion bugs.

## 6. Usability validation

| Test | Participants | Success criteria |
| --- | --- | --- |
| Prototype walkthrough | 5+ farmers or family members | At least \[X%\] find the Scan function without help |
| Result comprehension | 10+ users | At least \[X%\] correctly say what the app told them and the next step |
| "Unsure" understanding | 10+ users | At least \[X%\] retake the photo or seek expert advice instead of guessing |
| Advice comprehension | 10+ users | At least \[X%\] can describe the first action |
| Language and icons | Native speakers | No misunderstood icon or term |
| Time on task | 10+ users | First result within \[X\] minutes without help |

Collect satisfaction (simple smiley scale) and open comments. Include low-literacy users and test the audio.

## 7. Field validation (real farms)

### 7.1 Protocol

- Partners: \[IRAD station, university, extension office, farmer groups\].
- Sites and crops: \[list\]; sample across regions and seasons if possible.
- For each case: the farmer or team takes a photo with the app; an **expert diagnoses the same plant independently** (blind to the app result); results are compared.
- Record: crop, date, phone, app result and confidence, expert diagnosis, photo quality, farmer feedback.
- Obtain consent; do not collect personal data beyond what is necessary.

### 7.2 Field metrics

- Agreement with the expert (overall and per class).
- Rate of confident wrong answers.
- Share of cases where the app said "not sure" or "retake", and whether that was appropriate.
- Share of unsupported cases correctly flagged.
- Time per diagnosis and number of photo retakes.

### 7.3 Use of results

Field photos with verified labels go back into the dataset (version-controlled) for retraining. Keep them in a separate field-test split so they are not mixed with training data by accident.

## 8. Safety, privacy and ethics

- No advice presented as certain when confidence is low.
- Clear statement in the app that it supports, not replaces, an agricultural advisor.
- Chemical advice validated, with safety notes and local availability.
- Scan history stays on the device; no data sent without consent; checksum check of model and content packages.
- Respect farmers' consent and privacy during field collection.

## 9. Acceptance criteria for v1 release

- [ ] Macro-F1 and per-class recall targets met on the frozen field test set
- [ ] Calibration and fallback targets met
- [ ] All targets met on the minimum supported phone (time, memory, size)
- [ ] All "Must" requirements in the SRS pass their tests
- [ ] Content for every class validated by an expert
- [ ] Usability criteria met with real users
- [ ] Field test completed with expert comparison
- [ ] No open critical or high-severity bugs
- [ ] Known limitations documented in the app and the report

## 10. Traceability matrix (SRS to tests)

| SRS requirement | Test(s) | Status |
| --- | --- | --- |
| FR-01 to FR-04 (capture and quality) | 5.3, 5.4, 6 |  |
| FR-05 to FR-09 (crop, diagnosis, fallback) | 3.2, 3.3, 5.3, 7 |  |
| FR-10 to FR-12 (disease info, offline) | 4, 5.2 |  |
| FR-13 to FR-16 (history, language, share, updates) | 5.3, 6 |  |
| NFR-01 (latency) | 5.2 |  |
| NFR-02 (accuracy) | 3.2, 7.2 |  |
| NFR-03 and NFR-05 (size, memory) | 5.2 |  |
| NFR-04 (offline) | 5.2 |  |
| NFR-07 (usability) | 6 |  |
| NFR-08 (localization) | 4, 6 |  |
| NFR-09 (privacy) | 8 |  |
| NFR-10 (reliability) | 5.4 |  |

## 11. Schedule and responsibilities

| Activity | Owner | Start | End |
| --- | --- | --- | --- |
| Freeze test set and label audit |  |  |  |
| Model evaluation and calibration |  |  |  |
| Content expert review |  |  |  |
| Device benchmarking |  |  |  |
| Functional and edge-case testing |  |  |  |
| Usability sessions |  |  |  |
| Field test |  |  |  |
| Final report and go/no-go |  |  |  |

## 12. Defect handling

| Severity | Definition | Action |
| --- | --- | --- |
| Critical | Wrong confident advice that could harm a crop or person; crash on core flow | Blocks release |
| High | Major function fails on target phones; large accuracy drop in a class | Fix before release |
| Medium | Workaround exists | Schedule |
| Low | Cosmetic | Backlog |

Track defects in the team's issue board with severity, device, app and model version, and reproduction steps.

## 13. Validation report template

For each test cycle, record: date, app version, model package version, content package version, dataset version, devices, results versus targets, defects found, decision (go, fix, no-go), and sign-off names.

## 14. Risks and open questions

- [ ] Enough own field images and expert time to build a trustworthy test set?
- [ ] Access to farms and permission for the field test?
- [ ] Which minimum phone is final?
- [ ] Who is the independent expert for field comparison?
- [ ] What is the minimum number of field cases per crop to report a meaningful result?

## Revision History

| Version | Date | Author | Changes |
| --- | --- | --- | --- |
| 0.1 | 2026-12-14 |  | First draft |

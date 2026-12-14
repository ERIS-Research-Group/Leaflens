# Software Requirements Specification (SRS)

**Project:** LeafLens (Cameroon)\
**Version:** 0.1 (draft) | **Date:** 2026-12-14\
**Owner:** @JustSympa | **Reviewers:** @MR DCT

## Decisions Log

| Date | Decision | Reason | Decided by |
| --- | --- | --- | --- |
| 2026-11 | Flutter for the app | Cross-platform, team skills | Supervisor |
| 2026-12-14 | Quantized models, fully on-device inference | Low connectivity | Group |
|  |  |  |  |

## 1. Introduction

### 1.1 Purpose

What this document defines and who should read it.

### 1.2 Project Overview

One paragraph: an app that identifies crop diseases from a phone photo, running fully offline, for farmers in Cameroon.

### 1.3 Scope

**In scope (v1):**

- &#91;10 crops: list them\]
- &#91;Diseases per crop: link to Data Document\]
- Offline photo-based diagnosis and treatment advice

**Out of scope (v1):**

- &#91;e.g. iOS, cloud sync, user accounts\]

### 1.4 Definitions and Acronyms

| Term | Meaning |
| --- | --- |
| TFLite | TensorFlow Lite, on-device model format |
| Quantization | Reducing model precision (int8/fp16) to shrink size |
|  |  |

### 1.5 References

Links to the other documents: UI/UX, App Architecture, AI Architecture, Validation, Data Document.

## 2. Overall Description

### 2.1 Product Perspective

Standalone mobile app, no backend required for core function.

### 2.2 Users

| User type | Description | Needs |
| --- | --- | --- |
| Smallholder farmer | Low connectivity, possibly low literacy, entry-level Android phone | Fast, simple, clear diagnosis |
| Extension worker / agronomist | \[optional\] | \[optional\] |

### 2.3 Operating Environment

- Platform: Android \[min version, e.g. 8.0+\]; iOS: \[in/out of scope\]
- Minimum device: \[RAM, CPU class, e.g. 2 GB RAM\]
- Connectivity: none required after install

### 2.4 Assumptions and Dependencies

- &#91;e.g. users can take a clear photo of a leaf in daylight\]
- &#91;e.g. an agronomist validates disease list and advice\]

### 2.5 Constraints

- App size limit: \[X MB\] (low-bandwidth download)
- Model size: \[X MB\] per model / total
- Inference time: \[X s\] on minimum device
- Languages: French, English \[+ local languages?\]

## 3. Functional Requirements

Use the format: **ID | Requirement | Priority (Must/Should/Could) | Source**

### 3.1 Image Capture

- **FR-01** The user can take a photo with the camera. | Must
- **FR-02** The user can pick an existing photo from the gallery. | Should
- **FR-03** The app gives guidance for a good photo (lighting, distance, single leaf). | Should
- **FR-04** The app detects poor image quality (blur, dark) and asks to retake. | Should

### 3.2 Crop and Diagnosis

- **FR-05** The app automatically detects before diagnosis. | Must
- **FR-06** The app returns the top predicted disease and a confidence level. | Must
- **FR-07** If confidence is below \[threshold\], the app shows "not sure, retake photo". | Must
- **FR-08** The app handles "not a leaf / unsupported crop" inputs. | Must
- **FR-09** The app shows top-\[N\] alternatives when confidence is moderate. | Could

### 3.3 Disease Information and Advice

- **FR-10** Each disease has a description, symptoms, causes, and prevention. | Must
- **FR-11** Each disease has treatment advice using locally available products. | Must
- **FR-12** Content is available fully offline. | Must

### 3.4 History and Settings

- **FR-13** Past diagnoses are stored locally with date and image. | Should
- **FR-14** The user can switch language (FR/EN). | Must
- **FR-15** The user can share a result (e.g. via messaging apps). | Could

### 3.5 Updates

- **FR-16** Models and content can be updated when connectivity is available. | Could

## 4. Non-Functional Requirements

| ID | Category | Requirement | How measured |
| --- | --- | --- | --- |
| NFR-01 | Performance | Inference under \[X s\] on min device | On-device benchmark |
| NFR-02 | Accuracy | Per-class recall of at least \[X%\] on field test set | Validation doc |
| NFR-03 | Size | Install size under \[X MB\] | Build report |
| NFR-04 | Offline | All core features work with no network | Test in airplane mode |
| NFR-05 | Memory | Peak RAM under \[X MB\] | Profiler |
| NFR-06 | Battery | \[X\] diagnoses do not drain more than \[Y%\] | Test |
| NFR-07 | Usability | A first-time user completes a diagnosis in under \[X\] min without help | User test |
| NFR-08 | Localization | All UI and content in FR and EN | Review |
| NFR-09 | Privacy | No image or data leaves the device without consent | Code review |
| NFR-10 | Reliability | App does not crash on invalid input | Testing |
| NFR-11 | Maintainability | Models versioned and swappable without code changes | Architecture review |

## 5. Data and Model Requirements

- Disease list per crop: see Data Document (link)
- Supported classes include a "healthy" class and an "unknown/other" fallback
- Model approach: \[single model / per-crop models\]
- Quantization: \[int8 / fp16\], max accepted accuracy drop: \[X%\]
- Model format: TFLite

## 6. External Interfaces

- **User interface:** see UI/UX Document
- **Hardware:** camera, local storage
- **Software:** Flutter, \[inference package, e.g. tflite\_flutter\], local database \[e.g. SQLite\]
- **Communication:** none required for core use

## 7. Acceptance Criteria (v1 Definition of Done)

- [ ] All 10 crops supported with validated disease lists
- [ ] All "Must" requirements implemented
- [ ] Accuracy targets met on field test set
- [ ] Works on the minimum device within size and latency limits
- [ ] Tested by at least \[N\] real users
- [ ] Content verified by an expert

## 8. Risks

| Risk | Likelihood | Impact | Mitigation | Owner |
| --- | --- | --- | --- | --- |
| Dataset images differ from real field photos | High | High | Collect own field images |  |
| Model too large or slow on low-end phones | Medium | High | Quantization, smaller architecture |  |
| Visually similar diseases confused | High | Medium | Fallback and top-N display |  |
| Scope creep | Medium | Medium | Fixed v1 scope |  |

## 9. Timeline and Milestones

| Milestone | Target date | Owner |
| --- | --- | --- |
| SRS v1.0 approved |  |  |
| First end-to-end prototype (1 crop) |  |  |
| All crops integrated |  |  |
| Field test |  |  |
| Final delivery |  |  |

## 10. Open Questions

- [ ] Who validates the disease list and treatment advice?
- [ ] Single model or per-crop models?
- [ ] Which local languages, if any?
- [ ] Distribution method (APK sharing, Play Store)?

## Revision History

| Version | Date | Author | Changes |
| --- | --- | --- | --- |
| 0.1 |  |  | Initial template |

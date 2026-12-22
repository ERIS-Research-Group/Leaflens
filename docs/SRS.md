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

| Rank | Crop | Approx. annual production |
| --- | --- | --- |
| 1 | Cassava | \~6.2-6.3 million t |
| 2 | Plantain | \~5.0 million t |
| 3 | Maize | \~2.2-2.4 million t |
| 4 | Oil palm fruit | \~2.3-2.6 million t |
| 5 | Taro / cocoyam | \~1.8-2.2 million t |
| 6 | Sorghum / millet | \~1.1-1.5 million t |
| 7 | Sugarcane | \~1.2-1.3 million t |
| 8 | Banana | \~0.9-1.3 million t |
| 9 | Tomato | \~1.0-1.25 million t |
| 10 | Sweet potato | \~0.6 million t |

- Diseases per crop: [Data Document](<Data Document Crop Diseases in Cameroon (v0.1) (export).md>)
- Offline photo-based diagnosis and treatment advice

**Out of scope (v1):**

- iOS
- Cloud sync
- User accounts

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

- Platform: Android  8.0+; iOS: out of scope
- Minimum device: Qualcom Snapdragon 430
  - 2 GB RAM
  - 2~4 GB Memory
  - ~1.4 GHz x 4 CPU
  - ~0.5 GHz GPU
- Connectivity: none required after install

### 2.4 Assumptions and Dependencies

- users can take a clear photo of a leaf in daylight
- an agronomist validates disease list and advice

### 2.5 Constraints

- App size limit: 50 MB (low-bandwidth download)
- Model size: max 2 GB per model
- Inference time: 1 min on minimum device
- Languages: English, French

## 3. Functional Requirements

Use the format: **ID | Requirement | Priority (Must/Should/Could) | Source**

### 3.1 Image Capture

- **FR-01** The user can take a photo with the camera. | Must
- **FR-02** The user can pick an existing photo from the gallery. | Should
- **FR-03** The app gives guidance for a good photo (lighting, distance, single leaf). | Could
- **FR-04** The app detects poor image quality (blur, dark) and asks to retake. | Should

### 3.2 Crop and Diagnosis

- **FR-05** The app automatically detects before diagnosis. | Could
- **FR-06** The app returns the top predicted disease and a confidence level. | Must
- **FR-07** If confidence is below 70%, the app shows "not sure, retake photo". | Must
- **FR-08** The app handles "not a leaf / unsupported crop" inputs. | Must
- **FR-09** The app shows top-3 alternatives when confidence is moderate. | Could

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
- **FR-17** Models can be shared between to users | Must

## 4. Non-Functional Requirements

| ID | Category | Requirement | How measured |
| --- | --- | --- | --- |
| NFR-01 | Performance | Inference under 2 mins on min device | On-device benchmark |
| NFR-02 | Accuracy | Per-class recall of at least 75% on field test set | Validation doc |
| NFR-03 | Size | Install size under 50 MB | Build report |
| NFR-04 | Offline | All core features work with no network | Test in airplane mode |
| NFR-05 | Memory | Peak RAM under 4 GB | Profiler |
| NFR-06 | Battery | 5 diagnoses do not drain more than 40% | Test |
| NFR-07 | Usability | A first-time user completes a diagnosis in under 5 min without help | User test |
| NFR-08 | Localization | All UI and content in FR and EN | Review |
| NFR-09 | Privacy | No image or data leaves the device without consent | Code review |
| NFR-10 | Reliability | App does not crash on invalid input | Testing |
| NFR-11 | Maintainability | Models versioned and swappable without code changes | Architecture review |

## 5. Data and Model Requirements

- Disease list per crop: [Data Document](<Data Document Crop Diseases in Cameroon (v0.1) (export).md>)
- Supported classes include a "healthy" class and an "unknown/other" fallback
- Model approach: single model
- Quantization: int8/f16 | int4 (for large models), max accepted accuracy drop: 4%
- Model format: TFLite | GGUF (for large models)

## 6. External Interfaces

- **User interface:** see UI/UX Document
- **Hardware:** camera, local storage
- **Software:** Flutter
  - **Inference package:** flutter_litert (.tflite) | llama_cpp_dart (.gguf)
  - **Local database:** SQLite
  - **State management:** Riverpod
  - **Navigation:** go_router
  - **Markdown display:** flutter_markdown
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
| SRS v1.0 approved | 2026-12-22 |  |
| First end-to-end prototype (1 crop) | 2027-01-03 |  |
| All crops integrated | 2027-01-17 |  |
| Field test | 2027-02-01 |  |
| Final delivery | 2027-02-14 |  |

## 10. Open Questions

- [ ] Who validates the disease list and treatment advice?
- [ ] Distribution method (APK sharing, Play Store)?

## Revision History

| Version | Date | Author | Changes |
| --- | --- | --- | --- |
| 0.1 | 2026-12-14 |  | Initial template |
| 0.2 | 2026-12-22 |  | Review |

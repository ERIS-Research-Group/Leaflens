# App Architecture

**Project:** Offline Crop Disease Detection App (Cameroon)\
**Version:** 0.1 (draft) | **Date:** 2026-12-13\
**Owner:** Smiling face | **Reviewers:** Ryan, Ulrica

> **Goal:** describe how the Flutter app is structured so the AI architecture (A, B or C, see the AI Reasoning Architecture) can be swapped without rewriting the app, and so the app stays fast, small and fully offline on entry-level Android phones.

## 1. Architectural drivers

| Driver | Consequence |
| --- | --- |
| Fully offline | No backend for core features; models, content and history live on the device |
| Entry-level phones (low RAM, slow CPU) | Heavy work off the UI thread; strict size and memory budgets; lazy model loading |
| Model choice still open (A, B, C) | One stable inference interface; models are plug-ins |
| Content must be expert-validated and bilingual | Knowledge base is data, versioned, separate from code |
| 8-person student team | Simple layering, clear module owners, few dependencies |
| Low-bandwidth distribution | Small install, optional model download, APK sharing friendly |

## 2. High-level view

```
+---------------------------------------------------------------+
|  Presentation (Flutter UI)                                    |
|  Screens, widgets, localization, accessibility                |
+------------------------------+--------------------------------+
|  State / Application layer   |  use cases: Diagnose, SaveScan,|
|  (Riverpod or Bloc)          |  LoadHistory, ChangeLanguage   |
+------------------------------+--------------------------------+
|  Domain layer (pure Dart)    |  entities, confidence policy,  |
|                              |  repository interfaces         |
+------------------------------+--------------------------------+
|  Data / Platform layer                                        |
|  Inference engine | Knowledge base | Local DB | Camera | Files|
+---------------------------------------------------------------+
|  Native runtimes: TFLite, llama.cpp / LiteRT (via FFI)        |
+---------------------------------------------------------------+
```

Rules: the UI never calls a model directly; the domain layer has no Flutter or plugin imports (so it is easy to unit test); all plugins sit behind interfaces.

## 3. Main modules

### 3.1 Inference engine (the swappable part)

- One interface, for example `DiagnosisEngine.diagnose(image, crop?) -> DiagnosisResult`.
- `DiagnosisResult` contains: crop, disease id, calibrated probability, top-k alternatives, a status (`ok`, `unsure`, `retake`, `unsupported`), and timing data.
- Implementations, one per candidate architecture:
  - `CnnEngine` (Architecture C, TFLite).
  - `OneShotVlmEngine` (Architecture A).
  - `PipelineEngine` (Architecture B: runs steps for quality, crop, healthy, disease).
- The chosen engine is selected by configuration, so desktop findings can be applied by changing one setting.
- Heavy work runs in a **background isolate**; the UI receives progress and results by message. Models load lazily and are released when the app is idle or memory is low.

### 3.2 Image pipeline

- Capture with the camera plugin, or pick from the gallery.
- Preprocess: resize, center-crop or letterbox, normalize, with the same steps as in training (kept in one shared spec file).
- Quality checks before inference: blur, brightness, size. Fast and cheap, so bad photos are rejected early.
- Images are processed in memory and saved only if the user keeps the scan.

### 3.3 Confidence policy

- A pure Dart module that turns engine output into a UI state using the thresholds from the AI document (`T1`, `T2`).
- Thresholds are loaded from a config file inside the model package, so retuning does not need a code change.

### 3.4 Knowledge base

- Disease and crop content (symptoms, causes, advice, prevention, safety notes) stored as versioned JSON or in the local database, in French and English.
- Keys match the model's label map exactly. A startup check verifies that every label has content in every language.
- Each entry carries its source, validator and date (from the Data Document rules).
- Images and icons are bundled as compressed assets.

### 3.5 Local storage

- SQLite (via drift or sqflite) for scan history: id, date, crop, result, confidence, model version, image path, optional notes and location (off by default).
- Settings (language, audio on/off, first-run flags) in a small key-value store.
- Export and delete options for the user's own data.

### 3.6 Localization and accessibility

- Flutter localization (ARB files) for French and English; language chosen on first run, changeable anytime.
- Optional audio for results (prerecorded clips per disease and language, since text-to-speech may not be installed offline).

### 3.7 Model and content packaging

- A **model package** is a folder: model file(s), label map, preprocessing spec, thresholds, version, checksum.
- A **content package** is the knowledge base plus assets, with its own version.
- The app checks compatibility between model package and content package at startup and refuses mismatches.
- Delivery options (decide with the team):
  1. Bundle in the install (simplest, bigger download).
  2. Install a small app, then download the model once when connected and cache it.
  3. Share through APK or file transfer for offline distribution.
- Optional update check when online, never required.

## 4. Data flow: one diagnosis

```
User taps Scan
  -> Camera captures photo
  -> Quality check (fast, on device)
       -> fail: show retake tips
  -> Isolate runs DiagnosisEngine (crop given or detected)
  -> Confidence policy maps result to a state
  -> Knowledge base lookup (language, disease id)
  -> Result screen (+ optional audio)
  -> User saves to history (SQLite)
```

## 5. Suggested project structure

```
lib/
  app/            # routing, theme, dependency wiring
  core/           # shared utilities, errors, config
  features/
    scan/         # camera, preview, quality check
    diagnosis/    # use cases, engines, confidence policy
    result/       # result screens and advice
    history/      # saved scans
    library/      # browse crops and diseases (offline guide)
    settings/     # language, audio, about
  data/
    inference/    # CnnEngine, VlmEngine, PipelineEngine
    knowledge/    # content loading and validation
    storage/      # database, preferences
assets/
  models/  content/  audio/  icons/
test/  integration_test/  tools/   # tools = evaluation and packaging scripts
```

## 6. Technology choices (to confirm)

| Area | Proposal | Alternatives / notes |
| --- | --- | --- |
| UI | Flutter, Material 3 |  |
| State management | Riverpod | Bloc |
| CNN inference | tflite\_flutter | ONNX runtime |
| VLM inference | llama.cpp or LiteRT via FFI | Only if Architecture A or B needs it |
| Database | drift (SQLite) | sqflite |
| Camera | camera plugin | image\_picker for gallery |
| Localization | Flutter intl / ARB |  |
| CI | GitHub Actions: analyze, test, build APK |  |

Keep the plugin list short: each plugin adds size and maintenance.

## 7. Performance and size budgets (fill from the SRS)

| Item | Budget |
| --- | --- |
| Install size | \[X MB\] |
| Model size on disk | \[X MB\] |
| Peak RAM during diagnosis | \[X MB\] |
| Cold start to camera | \[X s\] |
| Diagnosis time on minimum phone | \[X s\] |
| Battery per diagnosis | \[X %\] |

Tactics: split APKs per ABI, compress assets, int8 or 4-bit models, lazy model loading, no unneeded plugins, profile on a real low-end phone from the first prototype.

## 8. Quality and testing

- **Unit tests:** confidence policy, preprocessing, knowledge base validation (every label has content).
- **Golden test:** a few fixed images must yield stable outputs for a given model package.
- **Integration tests:** full scan flow, offline (airplane mode), language switch, low-memory behavior.
- **Device matrix:** at least one entry-level phone, one mid-range, various Android versions.
- **Release checks:** size budget, checksum of packages, no network permission unless an update feature needs it.

## 9. Security and privacy

- No data leaves the device by default; avoid the internet permission if there is no update feature.
- Scan history is private to the app; offer delete-all.
- Location, if ever recorded, is opt-in.
- Verify model and content package checksums before loading.

## 10. Error handling

- Camera denied: explain and offer gallery.
- Out of memory or model failure: fall back to a lighter path or a clear message, and log locally.
- Corrupt or mismatched packages: block diagnosis and show a repair message.
- Never crash on an invalid photo.

## 11. Risks

| Risk | Mitigation |
| --- | --- |
| Native runtime integration (FFI) is time-consuming | Prototype it first in a throwaway app |
| Memory spikes on low-end phones | Isolate, lazy load, profile early, keep Architecture C as fallback |
| App too large to share | Optional download of models; split APKs |
| Content and model drift apart | Versioned packages with compatibility check |
| Team merge conflicts | Feature-based folders with one owner each |

## 12. Open questions

- [ ] Which architecture (A, B or C) is the primary target?
- [ ] Bundle models or download after install?
- [ ] Does the app need any optional online feature (updates, feedback)?
- [ ] Is iOS in scope for v1?
- [ ] Audio: record clips or rely on device text-to-speech?

## Revision History

| Version | Date | Author | Changes |
| --- | --- | --- | --- |
| 0.1 | 2026-12-13 |  | First draft |

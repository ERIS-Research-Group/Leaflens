# AI Reasoning Architecture

**Project:** Offline Crop Disease Detection App (Cameroon)\
**Version:** 0.1 (draft) | **Date:** 2026-12-13\
**Owner:** \[name\] | **Reviewers:** \[names\]

> **Goal of this document:** define the candidate reasoning architectures, how we will compare them on desktop, and the rule for picking the one to port to the phone.

## 1. Context and requirements

From the SRS and Data Document:

- Fully offline, inference on the user's phone, in Flutter, with quantized models.
- 10 crops, a closed list of diseases per crop, plus "healthy" and "unknown" outputs.
- Target phones: entry-level Android in Cameroon (limits: \[RAM\], \[storage\], \[CPU class\]) - fill in from the SRS.
- Input: a field photo (variable light, cluttered background, low-end camera).
- Output: crop (if not user-selected), diagnosis, a calibrated confidence, and a safe fallback ("retake photo", "not sure", "not a supported plant").
- Advice text comes from the offline knowledge base (see principle P2), not from the model.

## 2. Design principles

- **P1: Closed-set decisions.** The label space is small and known. Prefer architectures that choose from a list over free generation.
- **P2: Advice is looked up, never generated.** The model outputs a label; the treatment text comes from the expert-validated knowledge base. A generative model must not invent treatment advice.
- **P3: Calibrated uncertainty.** A wrong confident answer is worse than "not sure". Every architecture must produce a probability we can threshold.
- **P4: Fair comparison.** Same data, same label set, same test split, same metrics for every architecture.
- **P5: Desktop results are not phone results.** Desktop selects finalists; a real low-end phone confirms the choice.

## 3. Candidate architectures

### Architecture A: One-shot multimodal model

```
Photo + context --> small multimodal model --> structured output
```

- **Input:** image plus injected context: the user-selected crop (if any), the allowed disease list for that crop, and a short symptom description per disease (from the Data Document).
- **Model:** a small multimodal model such as LFM3-VL-2B (1.92B parameters; GGUF and LiteRT builds exist; thinking mode is on by default, so test with it off).
- **Output:** constrained JSON (crop, diagnosis, confidence) enforced with grammar-constrained decoding, then mapped to the knowledge base.
- **Pros:** one model, flexible, new diseases can be added by editing the context rather than retraining; handles odd inputs gracefully.
- **Cons:** largest and slowest option; confidence from generated text is usually poorly calibrated; long prompts slow the phone; may hallucinate; accuracy on cassava/taro/maize field photos is unproven without fine-tuning.
- **Variants to test:** zero-shot, few-shot examples in context, and fine-tuned on our data.

### Architecture B: Multi-step reasoning with fast "System 1" decision models

```
Photo
  --> Step 1: valid plant photo? good quality?
  --> Step 2: which crop? (skipped if user selected it)
  --> Step 3: healthy or diseased?
  --> Step 4: which disease? (per-crop choice list)
  --> Step 5 (optional): multimodal model adds explanation
  --> Knowledge base lookup --> result screen
```

- **Decision models:** models that return typed, calibrated answers (a choice from a list, a yes/no probability, or a score) in one forward pass, without generating text. Candidates:
  - **Liquid AI d1-2B** (built on LFM3-VL-2B, accepts images, about 1.92B parameters, not a chat model). Check that this is the "Decider-2B" the team means.
  - **Laya** (about 421M parameters, text-only ModernBERT-based; community image variants exist). Notes: the image variants we found were trained on document scans or are experimental, so phone photos may be out of distribution; one has a non-commercial license. Laya ships over-confident and needs temperature recalibration on our data; keep choice lists under about 20 options (fine per crop).
- **Pros:** each step is small, testable and replaceable; clear failure points; early exits for bad photos; probabilities at every step; per-crop disease lists stay short.
- **Cons:** errors compound across steps; more components to integrate in Flutter; d1-2B is itself about 2B parameters, so a d1-2B plus a multimodal model pipeline may mean two large models on a phone unless they share weights; decision models need fine-tuning on our labeled data.
- **Key question:** is Step 5 needed at all? Under P2, advice comes from the knowledge base, so a multimodal explainer is optional.
- **Variants to test:** B1 (decision models only, no Step 5), B2 (with multimodal explainer), B3 (user selects crop, so Step 2 is dropped).

### Architecture C*: Baseline (recommended addition)

```
Photo --> compact image classifier (single 10-crop model, or crop-specific models) --> label + softmax
```

- **Model:** a fine-tuned MobileNetV3 / EfficientNet-Lite (or a small ViT), exported to TFLite and quantized.
- **Why include it:** it is the cheapest and fastest, works well with Flutter (tflite\_flutter), and sets the bar. If A and B cannot clearly beat it, the extra size and complexity are not justified.
- **Variants to test:** C1 single model for all crops, C2 crop selected first then a per-crop model.
- **Add-ons:** a "not a leaf / unknown" detector, and confidence calibration.

## 4. Comparison grid (to fill with results)

| Criterion | A: One-shot | B: Multi-step | C: Baseline CNN |
| --- | --- | --- | --- |
| Macro-F1 on field test set |  |  |  |
| Per-class recall (worst class) |  |  |  |
| Top-2 accuracy |  |  |  |
| Calibration (ECE) |  |  |  |
| Unknown / not-a-leaf detection |  |  |  |
| Robustness (light, blur, background) |  |  |  |
| Quantized model size (MB) |  |  |  |
| Peak RAM (MB) |  |  |  |
| Latency, CPU-only desktop (s) |  |  |  |
| Latency on low-end phone (s) |  |  |  |
| Ease of adding a disease |  |  |  |
| Integration effort in Flutter |  |  |  |
| License fit |  |  |  |

## 5. Desktop evaluation protocol

**Data**

- One shared label set (from the Data Document) and one fixed test set that no model is trained or tuned on.
- Split by plant, field or source, never randomly per image.
- Include a "field-like" subset (own photos from Cameroon) and report it separately from public-dataset images.
- Add negative cases: non-plants, other crops, blurry or dark photos, unsupported diseases.

**Metrics**

- Quality: macro-F1, per-class recall, confusion matrix (watch look-alike pairs listed in the Data Document).
- Trust: calibration (ECE), and a coverage-versus-accuracy curve (how accurate when the model abstains on low confidence).
- Robustness: accuracy under brightness changes, blur, crops, and phone camera differences.
- Cost: quantized size, peak RAM, load time, per-photo latency.

**Fair-test rules**

- Report CPU-only results with a fixed thread count (for example 4), since phones rarely have a desktop GPU. GPU numbers can be added but must be labeled.
- Use the same quantization level you would ship (for example 4-bit for VLMs, int8 for CNNs), and report the accuracy drop from full precision.
- Run the same context-injection ablation for A and B: with and without context, crop given versus predicted.
- Fix random seeds and log model versions, prompts, and thresholds.
- Fine-tuned versus zero-shot results are reported in separate rows.

## 6. Uncertainty and fallback policy

- Every step returns a probability. Calibrate on a held-out validation set (for example temperature scaling) before choosing thresholds.
- Rules (initial, tune later):
  - Photo quality low: "retake photo" with tips.
  - Not a supported plant: say so.
  - Top probability below \[T1\]: "not sure", show top-2 with a suggestion to ask an extension officer.
  - Top probability between \[T1\] and \[T2\]: show result with a caution.
  - Above \[T2\]: show the result.
- Never let a generative model decide the confidence by itself.

## 7. Selection criteria

A architecture passes if it meets all minimums from the SRS (accuracy, size, latency, RAM) on the target phone. Among those that pass, pick by:

1. Worst-class recall and calibration (safety first).
2. Total size and latency on the low-end phone.
3. Simplicity and maintainability for an 8-person student team.
4. Ease of adding crops and diseases later.

If none passes the minimums, fall back to a per-crop version of C and revisit scope.

## 8. Mobile deployment notes (for finalists)

- **C:** tflite\_flutter, run inference in an isolate, int8 quantization.
- **A/B with 2B-class models:** need a runtime such as llama.cpp or LiteRT through FFI or a platform channel. Check: memory when loading, load time at app start, whether a 2B model fits entry-level phones at all, battery use, and APK/download size for low-bandwidth users.
- Plan model delivery: bundled in the APK versus downloaded once and cached.
- Version models and the label map together, so a model update never mismatches the knowledge base.
- Test at least one real low-end phone early, before the final choice.

## 9. Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| 2B-class models too heavy for target phones | A and B not deployable | Measure early; keep C as fallback; consider smaller models |
| Domain gap (clean datasets versus Cameroon field photos) | All architectures underperform | Collect own field photos; evaluate on them separately |
| Over-confident wrong answers | Farmers misled | Calibration, abstain policy, expert-validated advice |
| Error compounding in multi-step design | B worse than expected | Measure each step, allow crop selection by the user |
| Licenses (research-only or non-commercial variants) | Cannot ship | Check each model license before adopting |
| Models and tooling change quickly | Rework | Keep the evaluation harness model-agnostic |

## 10. Experiment plan

| Step | Task | Owner | Due |
| --- | --- | --- | --- |
| 1 | Freeze label set and test split |  |  |
| 2 | Build evaluation harness (one script, all models) |  |  |
| 3 | Run baseline C |  |  |
| 4 | Run A (zero-shot, then fine-tuned) |  |  |
| 5 | Run B (calibrate and fine-tune decision models) |  |  |
| 6 | Compare, pick finalists |  |  |
| 7 | Test finalists on a low-end phone |  |  |
| 8 | Decision recorded in the SRS decisions log |  |  |

## 11. Open questions

- [ ] Does the user always select the crop, or must the app detect it?
- [ ] Is a multimodal explainer needed given the knowledge base?
- [ ] Which minimum phone spec is final?
- [ ] Which decision model exactly (d1-2B or another "Decider" model, Laya, or a smaller custom one)?
- [ ] Which model licenses are acceptable for the project?

## 12. References

- Liquid AI, LFM3 family announcement and model cards (LFM3-VL-2B, d1-2B).
- Laya decision model and its community image variants (Hugging Face model cards).
- MobileNetV3 / EfficientNet-Lite and TFLite quantization documentation.
- Data Document and SRS (this project).

## Revision History

| Version | Date | Author | Changes |
| --- | --- | --- | --- |
| 0.1 | 2026-12-13 |  | First draft |

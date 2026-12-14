# UI/UX Document

**Project:** Offline Crop Disease Detection App (Cameroon)\
**Version:** 0.1 (draft) | **Date:** 2026-12-13\
**Owner:** Michelle | **Reviewers:** Ulrica, Ryan

> **Goal:** define who the app is for, how it should feel to use, and what each screen shows, so the Flutter team and the content team can build the same thing. Users are smallholder farmers, often with low connectivity, an entry-level phone, and possibly limited reading ability.

## 1. Users

| User | Context | Needs | Constraints |
| --- | --- | --- | --- |
| Smallholder farmer | In the field, bright sun, one hand free, hurried | A clear answer and what to do next | Low literacy possible, French or English or a local language, cheap phone, no data |
| Farmer's family member / young user | Helps with the phone | Quick, intuitive flow | May speak a different language than the farmer |
| Extension worker / agronomist (secondary) | Visits many farms | Reliable result, history, share | Needs to explain results to farmers |

&#91;Team: add real quotes from farmer interviews as soon as you have them.\]

## 2. Design principles

1. **Photo first.** The camera is one tap from the home screen.
2. **Show, don't only tell.** Use large images, icons and color; text is short.
3. **Honest about uncertainty.** If the app is not sure, it says so and tells the user what to do.
4. **Works in the field.** High contrast for sunlight, large touch targets, usable one-handed, no network.
5. **Plain language.** Short sentences, no jargon; technical names appear only as secondary text.
6. **Safe advice.** Chemical advice always comes with safety notes; cultural controls come first.
7. **Light and fast.** No heavy animations; clear loading feedback on slow phones.

## 2.1 Content and language

- French and English at launch; structure ready for local languages.
- Audio playback for key screens (result and advice) for low-literacy users.
- Local crop and disease names alongside scientific names, validated by the content expert.
- Reading level: aim for simple sentences (about 10-12 words).

## 3. Main user flows

### 3.1 First launch

```
Splash -> Choose language -> Short intro (3 cards: take photo, get result, advice) -> Camera permission explained -> Home
```

### 3.2 Diagnose a plant (core flow)

```
Home -> Pick crop (or auto-detect) -> Camera with guide overlay -> Photo review (retake / use)
  -> Analysing -> Result -> Advice -> Save / Share / Scan again
```

### 3.3 Result states

| State | When | What the user sees | Next action |
| --- | --- | --- | --- |
| Confident | Probability above the high threshold | Disease name, image, confidence, advice | Read advice, save |
| Unsure | Between thresholds, or top two close | Top 2 possibilities with comparison images and a caution | Retake photo or ask an extension officer |
| Healthy | Healthy class is top | A positive message and prevention tips | Save, scan another |
| Retake | Blurry, dark, no plant | Simple tips and a retry button | Retake |
| Unsupported | Plant or disease not covered | "This plant or problem is not in the app" | Browse library, get help |

### 3.4 Other flows

- Browse the **Library** (crop, then diseases with photos and advice) without taking a photo.
- View **History**, open a past result, delete or share.
- Change **Settings** (language, audio, text size).

## 4. Screen inventory

| # | Screen | Purpose | Key elements |
| --- | --- | --- | --- |
| 1 | Splash | Branding while loading | Logo, loading indicator |
| 2 | Language select | Choose language | Large buttons with flags or names |
| 3 | Onboarding | Explain the 3 steps | Illustrated cards, skip button |
| 4 | Home | Start a scan or browse | Big "Scan" button, crop grid, History and Library shortcuts |
| 5 | Crop picker | Choose the crop | Grid of 10 crops with photos and names |
| 6 | Camera | Capture photo | Framing guide, tips ("one leaf, daylight, close"), flash toggle, gallery |
| 7 | Photo review | Confirm the photo | Preview, "Use" and "Retake" buttons |
| 8 | Analysing | Wait for result | Progress indicator and reassuring text, cancel option |
| 9 | Result | Show diagnosis | Photo, disease name, confidence, status color, audio button |
| 10 | Advice | What to do | Steps with icons: what it is, what to do, prevention, safety |
| 11 | Library | Offline guide | Crop list, then disease list |
| 12 | Disease detail | Reference page | Reference photos, symptoms, advice |
| 13 | History | Past scans | List with thumbnail, crop, date, result |
| 14 | Settings | Preferences | Language, audio, text size, delete data, about |
| 15 | Help / About | Guidance and credits | Photo tips, limits of the app, contacts, team and experts |

## 5. Key screen details

### 5.1 Home

- One dominant button: **Scan a plant**.
- Below: a grid of the 10 crops so the user can start by choosing a crop.
- Bottom bar: Home, Library, History, Settings (icons with short labels).

### 5.2 Camera

- Overlay frame showing where to put the leaf; text and icon tips: "One leaf, fill the frame", "Good light", "Hold steady".
- Live quality hint (too dark, too blurry) before the shot.
- Gallery button for existing photos.

### 5.3 Result

- Top: the user's photo, with a color band: green (healthy), orange (unsure), red (disease found).
- Name of the disease in large text, local name first, scientific name small.
- A simple confidence meter (for example three levels: high, medium, low) rather than only a percentage.
- Primary button: **See what to do**. Secondary: Save, Share, Listen.
- If unsure: show the two likely diseases side by side with reference photos, and suggest retaking the photo.

### 5.4 Advice

- Three or four short cards with icons: **What it is**, **What to do now**, **How to prevent it**, **Safety**.
- Cultural and low-cost actions listed first; chemical options in a separate clearly labeled card with safe-use warnings and a note to ask an expert.
- Every advice page shows the date and validator source in small text.

## 6. Microcopy examples (to review with native speakers)

| Situation | English | French |
| --- | --- | --- |
| Camera tip | Place one leaf in the frame, in daylight. | Placez une feuille dans le cadre, en plein jour. |
| Unsure result | We are not sure. Try another photo of the same plant. | Nous ne sommes pas sûrs. Essayez une autre photo de la même plante. |
| Healthy | This plant looks healthy. | Cette plante semble en bonne santé. |
| Unsupported | This plant or problem is not in the app yet. | Cette plante ou ce problème n'est pas encore dans l'application. |
| Safety | Wear gloves and wash your hands after use. | Portez des gants et lavez-vous les mains après usage. |
| Ask an expert | Show this result to an agricultural advisor. | Montrez ce résultat à un conseiller agricole. |

## 7. Visual design

- **Colors:** high-contrast palette; green for healthy, orange for caution, red for disease; do not rely on color alone (add icons and text).
- **Typography:** one clear sans-serif font, large base size (at least 16 sp), adjustable text size in Settings.
- **Touch targets:** at least 48 dp; main buttons full width.
- **Icons:** simple and consistent, tested with users; labels always shown.
- **Imagery:** real photos of Cameroon crops, compressed for small size.
- **Dark mode:** optional, lower priority than sunlight readability.
- **Components:** define a small kit (buttons, cards, result banner, crop tile, tip chip) and reuse it.

## 8. Accessibility and low-literacy support

- Audio for results and advice; clear play/stop control.
- Icons plus text everywhere; pictorial steps in advice.
- Screen reader labels for all controls; sufficient contrast.
- No time-limited actions; large, forgiving buttons.
- Works in portrait with one hand; supports system font scaling.

## 9. Performance and offline UX

- Everything works with no network; no spinner that waits for the internet.
- Show progress during analysis; set expectations ("This may take a few seconds") on slow phones.
- Avoid large animations and heavy images; lazy load library images.
- If the phone is low on memory, show a friendly message instead of crashing.

## 10. Usability testing plan

| Test | Who | What we check |
| --- | --- | --- |
| Paper or Figma prototype | 5+ farmers or family members | Can they find Scan and understand the result states? |
| Language and icons check | Native speakers, an agronomist | Names, tone, icon meaning |
| Field test with the app | 10+ users on real phones | Photo success rate, time to result, understanding of advice |
| Accessibility check | Low-literacy users | Audio and icon comprehension |

Metrics: task completion, time to first result, share of users who understand "unsure" correctly, share who can state the next action.

## 11. Design deliverables

- [ ] User personas and one journey map
- [ ] Low-fidelity wireframes for the 15 screens
- [ ] Clickable prototype (Figma or similar)
- [ ] Component kit and color/typography tokens
- [ ] Icon set and illustration style
- [ ] Translated and reviewed microcopy sheet
- [ ] Audio script for results and advice

## 12. Open questions

- [ ] Should the user always choose the crop, or is auto-detection needed? (See the AI Reasoning Architecture.)
- [ ] Which local languages, if any, for v1?
- [ ] Audio: recorded clips or device text-to-speech?
- [ ] Is sharing results (messaging apps) in scope?
- [ ] Is a camera guide overlay enough, or do we add live quality feedback?

## Revision History

| Version | Date | Author | Changes |
| --- | --- | --- | --- |
| 0.1 | 2026-12-13 |  | First draft |

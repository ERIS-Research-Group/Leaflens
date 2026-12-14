# Data Document: Crop Diseases in Cameroon

**Project:** Offline Crop Disease Detection App\
**Version:** 0.1 (draft, needs validation) | **Date:** 2026-12-13\
**Owner:** Nana | **Reviewers:** Yves

> **Status:** this list comes from a literature search (Cameroon surveys where available, regional African sources otherwise). It must be validated by an agronomist (IRAD, a university, or a MINADER extension officer) before it becomes the final class list. Treatment advice is general guidance, not a prescription. Product names and doses must be checked against what is approved and sold in Cameroon.

## 1. Purpose

This document defines, for each of the 10 crops: the priority disease(s) to detect, their cause, what they look like in a photo, and the advice the app will show. It feeds the SRS (class list), the AI Architecture (model outputs), and the Validation document (test set).

## 2. Crops in scope

The 10 crops come from the team's production table (ranked by approximate annual production in Cameroon):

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

## 3. Summary: priority disease per crop

| Crop | Priority disease | Cause | Visible in a photo? |
| --- | --- | --- | --- |
| Cassava | Cassava mosaic disease (CMD) | Virus (begomovirus), spread by whiteflies and infected cuttings | High (leaf mottling and distortion) |
| Plantain | Black leaf streak (black Sigatoka) | Fungus | High (leaf streaks and necrosis) |
| Maize | Gray leaf spot (plus maize streak virus) | Fungus / virus | High (leaf lesions, streaks) |
| Oil palm | Fusarium wilt (plus basal stem rot) | Soil-borne fungi | Low to medium (fronds, trunk base) |
| Taro / cocoyam | Taro leaf blight | Oomycete (Phytophthora colocasiae) | High (leaf spots, collapse) |
| Sorghum / millet | Anthracnose (plus grain mold, smuts) | Fungi | Medium (leaf spots, heads) |
| Sugarcane | Mosaic / streak virus complex (plus rust) | Viruses / fungus | Medium (leaf mottling, rust pustules) |
| Banana | Black leaf streak (plus Fusarium wilt) | Fungus | High (leaf streaks, yellowing) |
| Tomato | Late blight (plus early blight) | Oomycete / fungus | High (leaf and fruit lesions) |
| Sweet potato | Sweet potato virus disease (SPVD) (plus Alternaria blight) | Viruses (two viruses together) / fungus | Medium to high (leaf distortion, spots) |

## 4. Per-crop details

### 4.1 Cassava

- **Priority disease: cassava mosaic disease (CMD).** A national survey in 2020 found CMD in all 10 regions, with a mean field incidence of about 67%. Planting infected cuttings was the most likely route of spread.
- **Cause:** cassava mosaic begomoviruses, carried by whiteflies and by infected cuttings.
- **What to look for:** yellow-green mottling, twisted or distorted leaflets, stunted plants.
- **Other diseases to include:** cassava bacterial blight (leaf spots, wilting, dieback), cassava anthracnose (stem cankers, leaf spots), brown and white leaf spots. Root rot is a problem but is not visible on leaves.
- **Advice for farmers:**
  - There is no cure. Pull out and destroy badly affected plants early.
  - Take cuttings only from healthy-looking plants.
  - Plant improved, tolerant varieties (ask the local IITA/IRAD office which are available).
  - Keep the field free of weeds.
- **Watch list:** cassava brown streak disease is a regional threat; it is worth a class only if confirmed locally.

### 4.2 Plantain

- **Priority disease: black leaf streak (black Sigatoka).** First reported in Cameroon in 1981. The rainy season (April to November) is especially favorable. It can cut plantain yield by about a third.
- **Cause:** the fungus *Pseudocercospora fijiensis* (formerly *Mycosphaerella fijiensis*), spread by wind.
- **What to look for:** reddish-brown streaks on the underside of leaves that turn dark and merge, causing leaf drying.
- **Advice for farmers:**
  - Cut off and remove heavily infected leaves.
  - Improve spacing, drainage and weed control so leaves dry faster.
  - Prefer improved hybrids tolerant to the disease (CARBAP trials showed high tolerance).
  - Fungicide programs exist on large plantations, but resistance to some products is a problem; ask an agronomist before using any.
- **Other classes to consider:** Fusarium wilt (see Banana).

### 4.3 Maize

- **Priority disease: gray leaf spot** (*Cercospora zeae-maydis* / *C. zeina*). Cameroon field surveys linked it to yield loss, especially together with stem borer damage.
- **Second priority: maize streak virus**, spread by leafhoppers and present in all maize zones of Cameroon.
- **Also relevant:** northern leaf blight (*Exserohilum turcicum*), southern leaf blight (*Bipolaris maydis*), and common rust.
- **What to look for:** gray-tan rectangular lesions between veins (gray leaf spot); long cigar-shaped lesions (northern blight); fine yellow streaks along leaves (streak virus).
- **Advice for farmers:**
  - Plant resistant or tolerant varieties and plant early.
  - Rotate with non-cereal crops and bury or remove crop residue.
  - Control weeds and grasses that host leafhoppers; remove streak-infected plants early.
  - Fungicide only for severe cases, on expert advice.

### 4.4 Oil palm

- **Priority disease: Fusarium wilt**, the most destructive oil palm disease in Africa. **Basal stem rot** is also found throughout the oil palm areas of Cameroon.
- **Cause:** soil-borne fungi: *Fusarium oxysporum* f. sp. *elaeidis* (wilt) and *Ganoderma* species (basal stem rot).
- **What to look for:** wilt: yellowing then drying of fronds, stunting in nurseries. Basal stem rot: pale or dying fronds and woody bracket-shaped fungus at the trunk base.
- **Advice for farmers:**
  - No effective chemical cure. Use certified, wilt-tolerant planting material.
  - Remove and destroy dead palms and stumps; do not replant in the same spot.
  - Disinfect cutting tools.
  - Check nursery seedlings regularly.
- **App note:** tall palms are hard to photograph. Plan for close-ups of fronds, nursery seedlings and trunk bases, and expect lower accuracy.

### 4.5 Taro / cocoyam

- **Priority disease: taro leaf blight.** It reached Cameroon around 2009-2010 and is now the main constraint on taro, with reported losses of 50-100% in many regions.
- **Cause:** the oomycete *Phytophthora colocasiae*, favored by cool, wet, humid weather.
- **What to look for:** small water-soaked spots that grow into dark brown lesions with yellow borders, then leaf collapse; corms can rot.
- **Advice for farmers:**
  - A Cameroon field study found that weekly foliar sprays with metalaxyl-based fungicide controlled the disease. Copper-based fungicides have also been reported effective.
  - **Safety warning:** taro leaves are eaten. Any spray advice must include waiting periods before harvest, to be set by an expert.
  - Plant resistant cultivars where available, avoid waterlogged and crowded plots, and remove infected leaves.

### 4.6 Sorghum / millet

- **Priority disease: anthracnose** (*Colletotrichum sublineolum*), the most damaging leaf disease of sorghum worldwide. **Grain mold** (a mix of fungi, worse in humid weather and with head bugs) and **smuts** are the main head and grain problems. Pearl millet also suffers from downy mildew and smut.
- **Evidence gap:** I found few Cameroon-specific surveys for the Far North. This section relies on regional and general sources and needs local validation.
- **What to look for:** circular to oval leaf spots with red or purple margins and tan centers (anthracnose); black powdery masses replacing grains (smut); discolored, moldy grains.
- **Advice for farmers:**
  - Use treated seed and resistant varieties (seed treatment works well against smuts).
  - Rotate crops and clear crop residue.
  - Harvest promptly at maturity; avoid very compact heads to reduce grain mold.
- **Scope note:** the production table groups sorghum and millet. Decide whether the app treats them as one or two crops.

### 4.7 Sugarcane

- **Priority disease: mosaic / streak virus complex.** In a survey of three western regions, disease incidence ranged from 18% to 43%, and mosaic-type symptoms were the most common. Maize streak virus was found in sugarcane, and a new virus (sugarcane chlorotic streak virus) was reported in Cameroon in 2025.
- **Second priority: rust.** Orange rust was confirmed at Mbandjock and Nkoteng (SOSUCAM area) in 2010.
- **Also reported:** smut, red rot, leaf blast, ratoon stunting disease.
- **What to look for:** yellow-green mottling or streaks on leaves; small orange to brown pustules on leaves (rust).
- **Advice for farmers:**
  - Viruses cannot be cured. Plant healthy, disease-free cane pieces and rogue out affected stools.
  - Choose resistant varieties; ask SOSUCAM or IRAD about suitable ones.
  - Fungicides are mostly used on large estates; seek expert advice.
- **Caution:** virus symptoms look alike, so a photo may not separate them. Consider one "virus-like mosaic" class.

### 4.8 Banana

- **Priority disease: black leaf streak (black Sigatoka)**, the same disease as in plantain and the biggest cost for banana production in Cameroon.
- **Other diseases in Africa:** Fusarium wilt (Panama disease), Xanthomonas wilt, banana bunchy top, banana streak virus.
- **What to look for:** leaf streaks and necrosis (black leaf streak); yellowing of older leaves progressing upward and split pseudostem (Fusarium wilt).
- **Advice for farmers:** same as plantain for leaf streak. For wilt, remove and destroy infected plants, avoid moving suckers from infected fields, and clean tools.
- **Modeling tip:** banana and plantain share diseases, so consider one "Musa" model or shared data, with separate crop labels.

### 4.9 Tomato

- **Priority disease: late blight** (*Phytophthora infestans*), the most severe disease in the wet season. **Early blight** (*Alternaria solani*) is the most severe in the dry season. Untreated yield losses in the wet season can reach 100%.
- **What to look for:** large dark water-soaked patches on leaves and stems, white mold underneath in humid weather, brown firm rot on fruit (late blight); dark spots with concentric rings, often with yellow halo (early blight).
- **Advice for farmers:**
  - Remove infected leaves and plants; avoid overhead watering and leaf wetness at night.
  - Stake plants, give good spacing and rotate away from tomato, potato and eggplant.
  - Protective fungicide sprays are common; timing before wet periods matters. Product choice and doses to be set by an expert, since fungicide resistance is a known problem.
  - Plant extracts showed promise only in lab and greenhouse trials; do not present them as a proven treatment.
- **Other classes to check with the expert:** bacterial wilt, leaf curl virus, fruit rots.

### 4.10 Sweet potato

- **Priority disease: sweet potato virus disease (SPVD)**, caused by two viruses infecting together. A Cameroon study found root yield losses of 56-90% in susceptible varieties.
- **Second priority:** Alternaria leaf spot and stem blight (fungus).
- **Evidence gap:** the Cameroon sources are old. Needs local validation.
- **What to look for:** strap-shaped or puckered leaves, vein clearing, yellowing, stunting (SPVD); dark leaf and petiole lesions (Alternaria).
- **Advice for farmers:**
  - Take vine cuttings from healthy plants (from the top of the vine), and plant tolerant varieties.
  - Remove infected plants early and rotate crops.
  - Clear old crop residue between seasons.

## 5. Classes to add for every crop

- **Healthy** (needed so the model does not call everything a disease).
- **Other / unknown** (a catch-all for diseases not in scope).
- **Not a plant / poor image** (handled by a separate check or by confidence thresholds).
- Consider **pest damage** and **nutrient deficiency** only if the SRS includes them; both can look like disease.

## 6. Look-alike risks (for the AI team)

- Virus mosaics (cassava, maize, sugarcane, sweet potato) look similar across crops and to nutrient deficiency.
- Late blight and early blight (tomato) can look alike at an early stage.
- Maize leaf blights (gray leaf spot, northern, southern) overlap in appearance.
- Plantain and banana leaf streak look nearly the same; the crop label decides the advice.

## 7. Rules for the advice shown in the app

1. **Cultural controls first** (clean planting material, sanitation, resistant varieties, spacing, rotation), then chemicals.
2. Every chemical recommendation names a product available in Cameroon, its dose, a safety interval before harvest, and protective gear. Without expert approval, show no chemical advice.
3. Advice is written in simple French and English, with icons or audio for low literacy.
4. Each entry records its source, the validator's name, and the date.
5. When confidence is low, the app says so and suggests contacting a local extension officer instead of guessing.

## 8. Data plan (to complete)

| Item | Decision |
| --- | --- |
| Public datasets per crop | \[Data team to check availability and image counts; public sets are often lab-style or from other countries\] |
| Own field photos | \[Who, where, which phones, how many per class\] |
| Photo protocol | Leaf and whole plant, daylight, plain and cluttered backgrounds, several phones |
| Labeling | Two labelers per image; disagreements go to the expert |
| Split policy | Split by plant, field or source (not random per image) to avoid leakage |
| Minimum images per class | \[Set target, e.g. several hundred field images\] |

## 9. Validation checklist for the expert

- [ ] Is each priority disease the most important for the regions we target?
- [ ] Are any common diseases missing, especially for sorghum/millet and sweet potato?
- [ ] Which symptoms are reliably distinguishable by photo?
- [ ] Are the farmer advice and any chemical products approved and available locally?
- [ ] Are local names (French, English, local languages) correct?

## 10. Sources (starting points)

- Doungous et al. (2022), *Cassava mosaic disease and its whitefly vector in Cameroon*; Tindo et al. (2016), cassava diseases survey in Cameroon; IITA cassava pest and disease material.
- De Lapeyre de Bellaire et al. (2006), *Management of black sigatoka in Cameroon* (CIRAD); IITA/CARBAP/IRAD plantain hybrid trials.
- Ngoko et al., maize constraints in Cameroon; Mbong et al., maize streak virus in Cameroon; Nsibo et al. (2024), maize foliar pathogens in Africa.
- Kinge and Mih (2011), Ganoderma in Cameroon oil palm; Kinge et al. (2023), Fusarium oxysporum f. sp. elaeidis in Cameroon.
- *Journal of the Cameroon Academy of Sciences* (2021), taro leaf blight spray trial; Manju et al., Phytophthora colocasiae in Cameroon.
- Sorghum sources are regional (West and Central Africa, ICRISAT; sorghum disease reviews); no Cameroon survey found.
- Arrey et al., sugarcane viruses in western Cameroon; Daugrois et al. (2025), sugarcane chlorotic streak virus; Ahondokpe et al. (2011), orange rust in Cameroon.
- Fontem et al., tomato diseases in Cameroon (1993, 1999).
- Bouwkamp and Ngeve (1991), SPVD in Cameroon; Ogero and van der Vlugt, *Diseases of Sweetpotato*.

## Revision History

| Version | Date | Author | Changes |
| --- | --- | --- | --- |
| 0.1 | 2026-12-13 |  | First draft from literature search |

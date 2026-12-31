# Violet Shadow Ruler for Needle-Free Anaemia Screening from Eye-White Vessels

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Life Sciences & Biotechnology](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology)
**Subdomain:** [Medical Diagnostics](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology&subdomain=medical-diagnostics)

---

### Why We Invented This Technology
Docket: open problem #12695 from the problem list (no invention yet). Multi sibling 2/3.

### The Innovation
## Abstract
A phone clip photographs the fine vessels on the white of the eye under three ordinary LEDs. Violet light (about 425 nm) is almost completely absorbed by blood, so each vessel casts a black shadow whose integrated area gives its width, even when blurred. Cyan light (about 500 nm) passes partly through the same vessel. The ratio of the two shadows gives haemoglobin concentration with a known path length and no skin-colour correction. Dozens of vessel segments act as software agents that negotiate one shared haemoglobin value and reject outliers. For people who screen positive, the same clip reads one fingerprick drop for haemoglobin and zinc protoporphyrin, separating iron-restricted anaemia from other causes. Estimated blended cost is about $0.05 per person.

## Background & Prior Work
Conjunctival phone apps infer haemoglobin from colour, which mixes concentration with blood volume. Single-vessel photometry is already published: [US11779246B2](https://patents.justia.com/patent/11779246) uses near-isosbestic contrast corrected by a path length derived from vessel size. [VesselNet](https://www.nature.com/articles/s41746-026-02598-2) applies deep learning to bulbar conjunctiva video. Neither, in the excerpts reviewed, uses opaque-band shadow area as a blur-proof path ruler.

**Incumbent and margin:** against fingerstick haemoglobinometers (HemoCue type), this design should cost about 19 times less per person screened, with iron typing included.

**Basis:** incumbent about $1.00 per cuvette and lancet (recalled). This design: clip $15 ÷ 5,000 screens = $0.003; wipe $0.01; 40% flagged × $0.10 drop test = $0.04; total $0.053. $1.00 ÷ $0.053 ≈ 19.

## Competitive Landscape & Strategic Edge
HemoCue-type meters are accurate but tied to cuvettes. Pulse co-oximeters avoid needles but cost far more than a clip. Phone apps are nearly free, yet one evaluation reported R² of only 0.08–0.11 against laboratory haemoglobin, versus about 0.87 for HemoCue ([PMC8284642](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8284642/)). The blind spot is treating strong violet absorption as a problem. Developers of vessel imaging favoured about 548 nm as a compromise wavelength ([WO2001022741A2](https://patents.google.com/patent/WO2001022741A2/en)). This design inverts that choice: a band that carries almost no concentration information is the ideal ruler, because it reports geometry alone. No trained colour model or colour card is needed.

## Core Concept
**Inversion.** Reading haemoglobin through skin fails because path length and blood volume are unknown. This design avoids skin. Bulbar conjunctival vessels (50–150 µm) lie over white sclera, which acts as a natural backlight. Smooth overlying pigment dims a vessel and its surroundings equally, so it cancels in the ratio.

**Hardware.** A printed clip holds a macro lens (40 mm working distance, about 8 µm per pixel), a washable silicone orbital shroud, and crossed polarising films that suppress glare. Commodity LEDs emit at 420–430 nm, 500 ± 5 nm and 570 ± 5 nm. Oxy- and deoxyhaemoglobin absorb almost equally at 500 and 570 nm, so oxygenation largely drops out. The phone must provide linear RAW images. The LEDs define the bands: the green channel reads both 500 and 570 nm, and the blue channel reads 425 nm. The user looks sideways while 30 triplets of 30 ms flashes and dark frames are captured per eye. Corneal irradiance is capped at 1 mW/cm², or about 0.9 mJ/cm² per colour.

**Shadow-area measurement.** For each 0.5 mm vessel segment, the software fits local sclera brightness I₀ from both flanks and computes the equivalent width:

W_λ = ∫[1 − I_λ(x)/I₀,λ(x)] dx

Blur redistributes a shadow but preserves its integral, provided the background is smooth and the window contains the full blur. Mild defocus, motion and chromatic focus shift therefore add noise rather than bias. For a round vessel of diameter w:

- W_λ = (1 − v_λ)·w·f(τ_λ)
- f(τ) = ∫₀¹[1 − exp(−τ√(1−u²))]du
- τ_λ = 2.303·ε_λ·C·w

Here C is haemoglobin tetramer concentration and v is veiling light scattered above the vessel. Starting values are ε₅₀₀ ≈ 20,900 and ε₅₇₀ ≈ 44,500 M⁻¹cm⁻¹, averaged over each measured LED spectrum.

**The violet ruler.** At 425 nm, absorption is more than ten times stronger than at 500 nm. For large τ, f ≈ 1 − 1/τ², so W₄₂₅ is close to w. The remaining correction (about 1–7% across 60–150 µm vessels and 7–15 g/dL) is solved iteratively. Veil is measured in the same eye: the centre of a wide vessel should be black at 425 nm, so any residual brightness is v₄₂₅. It is scaled to the other bands by a bench-calibrated power law.

*Worked example:* at 12 g/dL, a 100 µm vessel has τ₅₀₀ ≈ 0.90 and f ≈ 0.496. W₄₂₅ is about 99 µm and W₅₀₀ about 49.5 µm. At 11 g/dL, W₅₀₀ falls to about 46.6 µm. A 1% error in the ratio produces about 1.45% error in haemoglobin. Using only 500 and 570 nm would amplify ratio error roughly sevenfold, which is why the violet band is essential.

**Coordinated vessel agents.** Each segment is an agent holding a private width w_i, a private estimate C_i and its variance. All share C and one light-spreading length L per eye, which describes light entering the sclera beneath a vessel:

T_eff = T·[1 − g(1 − T)], with g = 1 − exp(−w/L); starting L = 0.5 mm

1. Agents calculate C_i from W₄₂₅ and W₅₀₀, then predict W₅₇₀. A mismatch above 5% lowers their weight.
2. Each converts vessel haematocrit to systemic haematocrit using the published Pries relation for the Fåhraeus effect: H_T/H_D = H_D + (1 − H_D)(1 + 1.7e^(−0.415D) − 0.6e^(−0.011D)), D in µm.
3. At a true confluence, blood mass conservation requires the parent's corrected concentration to lie between those of its daughters. Triplets violating this by more than 1.5 standard deviations are excluded, catching deep vessels that merely cross.
4. Remaining agents exchange inverse-variance-weighted estimates and adjust L until estimates show no trend with width.
5. A result requires at least 12 agents from three separate vessel trees, and agreement between eyes within 1.2 g/dL. Otherwise the phone requests a repeat.

Magnification is fixed by accepting frames near the sharpest point of a short focus sweep, keeping scale error near 2%.

**Triage rule.** The app applies WHO thresholds for age, sex, trimester, altitude and smoking, and flags anyone within 1.0 g/dL above threshold. Suspected severe anaemia triggers immediate referral.

**Iron typing from one drop.** Flagged people give a 5 µL fingerprick drop, held between two transparent films separated by 100 µm double-sided tape. In the clip's film slot:

- 500 nm absorbance through the known gap gives haemoglobin (τ ≈ 0.90 at 12 g/dL).
- Filtered 425 nm light excites zinc protoporphyrin (ZnPP), detected through a 590–600 nm bandpass filter. Because haem absorbs the excitation, front-face fluorescence tracks the ZnPP:haem ratio.
- A blank film area and a fluorescent acrylic chip correct background and LED output.

| Drop result | ZnPP:haem (provisional, µmol/mol) | Action |
|---|---|---|
| Low Hb | >80 | Iron-restricted: treat; check infection, lead |
| Low Hb | 60–80 | Existing ferritin/CRP strip |
| Low Hb | <60 | Consider recent bleeding, haemodilution, B12/folate deficiency, haemoglobinopathy |

After childbirth or heavy bleeding, low haemoglobin with normal ZnPP suggests recent loss. High ZnPP suggests longstanding iron restriction.

**Built-in upkeep workaround.** Every drop also checks the eye reading on the same device. The app updates device bias from these pairs, plus drops from a random 2% of consenting screen-negative people, weighted by sampling probability. This prevents bias from checking only positives. Drift above 0.5 g/dL locks the device until its reference film is read. Eye screening therefore continues during strip or cuvette stockouts.

## Physics & Logical Feasibility
The method uses Beer–Lambert absorption, conservation of integrated intensity under blur, and blood mass conservation. No step requires signals below ordinary camera noise: at 3% pixel noise, averaging one segment gives an estimated 0.2 µm error in W.

The estimated error budget at 12 g/dL is scale 2%, ratio 2.9%, veil 2%, light spreading 3% and local haematocrit variation 5%. Combined in quadrature this is about 7%, or 0.85 g/dL. With the 1.0 g/dL margin, about 88% of people exactly at threshold would be flagged, and more of those below it. About 13% of people 2 g/dL above threshold would also be flagged.

Critical assumptions are single-pass light transport after correction, near-circular vessels, and conjunctival haematocrit that tracks venous haematocrit. Red-cell scattering adds a small attenuation, calibrated on blood-filled capillaries.

## Implementation Readiness & Key Constraints
All components are commercially available. The estimated plan fits the $50,000 ceiling:

- **Months 0–4, $12,000:** clips, LED spectra, and blood-filled 50–150 µm capillaries over white scattering phantoms.
- **Months 3–8, $14,000:** RAW capture and agent software.
- **Months 6–9, $8,000:** photobiological safety testing and ethics approval.
- **Months 9–16, $14,000:** about 200 paired readings against venous blood counts, with ferritin and CRP in a subset.

The $2,000 balance is contingency. A multi-country diagnostic accuracy trial and formal registration need separate funding.

Stop criteria are explicit: redesign if paired error exceeds 1.1 g/dL or more than 10% of people cannot be read. The main dependencies are phone RAW access, fluorescence filter leakage and consistent sideways gaze.

## Utility & Purpose
Community workers commonly look for pallor, which misses many mild and moderate cases. This tool replaces that step with a measurement taking an estimated 90 seconds, without needles or laboratory access. Pregnant women, adolescent girls, postpartum mothers and women with heavy menstrual bleeding benefit most, though men and cooperative children can also be screened. Only flagged people, plus the small quality sample, need a fingerprick. The same visit then indicates whether iron treatment is likely to help or whether bleeding, infection or inherited disease needs investigation. Everything runs offline on the phone, which also powers the clip.

## Potential Applications & Impact
Immediate uses include antenatal clinics, school health days, postnatal home visits and mass surveys. Repeated readings could track response to iron, with each woman serving as her own baseline. Blood-donor pre-screening and dialysis follow-up are plausible later uses.

The enabling contribution is broader than anaemia. An opaque band used as a blur-proof ruler could support absolute photometry of other small absorbing structures, including retinal vessels, microfluidic channels and vessels in transparent laboratory animals. Agent agreement constrained by flow conservation could also improve vessel oximetry. Over time, open calibration data from many skin tones and eye conditions could replace opaque colour-prediction models with a physical measurement that others can inspect, repair and improve.

## Market/Adoption Feasibility (If Applicable)
Estimated clip cost is about $15 at 1,000 units: LEDs and driver $3, lens $2, filters and polarisers $5, and shell, shroud and assembly $5. Programmes can use existing health-worker phones that expose RAW capture; elsewhere, one shared phone serves a team. The clip has no expiring part, and films and tape are ordinary stationery supplies. To fit current rules, first deployment is as a triage aid occupying the existing pallor-check step, with a cleared haemoglobin test confirming diagnosis until the drop reader is registered. Local workshops can print and assemble clips, but must verify each with reference films. Procurement and training remain real barriers.

## Risk & Counterarguments
Local vessel haematocrit may vary more than assumed; this is the largest scientific risk, and the paired pilot tests it directly. Red eye, pterygium, dense patchy pigment or poor cooperation may prevent readings, so those people go straight to a fingerprick. Light-spreading and Fåhraeus corrections both vary with width and may be partly confounded, requiring independent phantom calibration. ZnPP also rises with inflammation and lead exposure, so it indicates iron-restricted red-cell production, not proof of dietary deficiency. Violet exposure needs independent IEC 62471 assessment. Eye images are potentially identifying and should be deleted after analysis. Existing single-vessel patents require freedom-to-operate review before manufacture.

## Open Questions & Future Research Directions
Key questions are how closely conjunctival haematocrit follows venous haematocrit in pregnancy, dehydration, sickle cell disease and severe anaemia, and whether gaze or eyelid pressure changes it. Researchers should compare the violet ruler with optical coherence tomography widths, map veil scaling across ages, and test vessels flattened by the eyelid. ZnPP cut-offs need validation against ferritin adjusted for CRP, including people with thalassaemia trait. A useful optional extension is reading ZnPP from the inner lip with the same violet source. Tissue autofluorescence is a serious obstacle there, so that version is not required for this design.

## Novelty Threshold Justification
**Medium Novelty.** The closest art, US11779246B2, already covers single-vessel haemoglobin from near-isosbestic contrast with size-based path correction. That general principle is not claimed as new. The new elements are: (1) the violet equivalent width of an optically opaque vessel used as a blur-invariant path ruler; (2) residual violet brightness used as an in-eye veil measurement; and (3) vessel agents accepted or rejected by concentration conservation at confluences. US20070276260A1 measures vessel diameter from isosbestic images, and VesselNet learns from RGB video. Neither excerpt disclosed this combination. ZnPP fluorescence is established; combining it with drop-based drift correction is supporting integration. Full patent claims were not reviewed.

## References & Prior Art Checks
- [US11033209B2](https://patents.google.com/patent/US11033209) and [US11779246B2](https://patents.justia.com/patent/11779246), single-vessel haemoglobin.
- [US20070276260A1](https://patents.google.com/patent/US20070276260), vessel diameter.
- [WO2001022741A2](https://patents.google.com/patent/WO2001022741A2/en), orthogonal polarisation imaging.
- [VesselNet, npj Digital Medicine 2026](https://www.nature.com/articles/s41746-026-02598-2).
- [Lip ZnPP, Nature Communications 2016](https://www.nature.com/articles/ncomms10776).
- [Non-invasive device evaluation](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8284642/).
- Recalled: Pries et al., Fåhraeus-effect relation; tabulated haemoglobin extinction spectra (Prahl); WHO haemoglobin thresholds (2024).

**Prior art searched** (three searches; result excerpts only):
1. "noninvasive hemoglobin concentration bulbar conjunctiva sclera microvessels vessel diameter optical density path length imaging anemia smartphone". Used: VesselNet; PMC8284642.
2. "patent in vivo hemoglobin measurement individual blood vessel image "vessel diameter" Soret band 420 nm second wavelength 500 nm 570 nm isosbestic path length conjunctiva". Used: US11033209B2; US11779246B2; US20070276260A1; WO2001022741A2.
3. "zinc protoporphyrin fluorescence smartphone point-of-care iron deficiency 425 nm excitation blood drop hemoglobin same device non-invasive". Used: Nature Communications 2016 lip study.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/violet-shadow-ruler-for-needle-free-anaemia-screening-from-eye-white-vessels)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-violet-shadow-ruler-for-needle-free-anaemia-screening-from-eye-white-vessels)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-violet-shadow-ruler-for-needle-free-anaemia-screening-from-eye-white-vessels)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Violet-Shadow-Ruler-for-Needle-Free-Anaemia-Screening-from-Eye-White-Vessels.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Violet-Shadow-Ruler-for-Needle-Free-Anaemia-Screening-from-Eye-White-V.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Violet-Shadow-Ruler-for-Needle-Free-Anaemia-Screening-from-Eye-White.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/3vU80RpdPCp5Yd5Mt3DpRYrRujUpoaor2ajRTbvuW_U)
- [View Implementation Guide on Arweave](https://arweave.net/aWgMdUHD9Pg6uxabgRBQQfiHZPe--_jNCbHwJkA4taQ)

**Suggested Citation:**
> Unpatentable.org (2026). *Violet Shadow Ruler for Needle-Free Anaemia Screening from Eye-White Vessels.* Defensive Publication Series.
> https://unpatentable.org/innovation/violet-shadow-ruler-for-needle-free-anaemia-screening-from-eye-white-vessels

---

```json
{
  "domain": "Life Sciences & Biotechnology",
  "subdomain": "Medical Diagnostics",
  "published": "2026-12-31",
  "arweave_main_tx": "3vU80RpdPCp5Yd5Mt3DpRYrRujUpoaor2ajRTbvuW_U",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "aWgMdUHD9Pg6uxabgRBQQfiHZPe--_jNCbHwJkA4taQ",
  "value_unlocked": "$1B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0

# Awesome Body Composition Science

> An evidence-based reference on body composition assessment methods, physiological norms, fat mass and fat-free mass physiology, and the performance implications of body composition for athletes. Built around measurement science, not aesthetics culture.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![Last Updated](https://img.shields.io/badge/updated-April%202026-brightgreen)
![License](https://img.shields.io/badge/license-CC%20BY%204.0-blue)

---

## What Is This Repository?

Body composition assessment is one of the most misapplied areas in sports science. BMI — designed as a population epidemiology tool in the 1830s — is routinely used to assess individual athletes. Consumer bioelectrical impedance scales produce readings that vary by 3–5% from morning to evening. "Healthy body fat" ranges are presented without population context.

This repository examines body composition through the lens of measurement methodology and sports performance, not aesthetics or weight loss.

Coverage includes:
- The two-compartment and multi-compartment body composition models
- DEXA vs. hydrostatic weighing vs. BIA vs. skinfold: accuracy, precision, and appropriate use cases
- BMI: what it measures, what it doesn't, and where it remains useful
- Body fat percentage norms by age, sex, and sport category (ACSM reference data)
- Fat-free mass index (FFMI) and skeletal muscle mass assessment
- The performance implications of body composition for endurance, strength, and power sports
- Body composition and energy availability: the RED-S connection
- Practical assessment protocols for field settings

**Who this is for:** Sports scientists, athletic trainers, coaches, dietitians working with active populations, and athletes who want to understand what their body composition numbers actually mean.

---

## Table of Contents

1. [Body Composition Models](#1-body-composition-models)
2. [BMI: Utility and Limitations](#2-bmi-utility-and-limitations)
3. [DEXA — The Clinical Reference Standard](#3-dexa--the-clinical-reference-standard)
4. [Hydrostatic Weighing](#4-hydrostatic-weighing)
5. [Skinfold Measurements](#5-skinfold-measurements)
6. [Bioelectrical Impedance Analysis (BIA)](#6-bioelectrical-impedance-analysis-bia)
7. [Air Displacement Plethysmography (Bod Pod)](#7-air-displacement-plethysmography-bod-pod)
8. [Comparing Methods: Accuracy and Precision](#8-comparing-methods-accuracy-and-precision)
9. [Body Fat Percentage Norms](#9-body-fat-percentage-norms)
10. [Fat-Free Mass and Skeletal Muscle Assessment](#10-fat-free-mass-and-skeletal-muscle-assessment)
11. [Body Composition and Athletic Performance](#11-body-composition-and-athletic-performance)
12. [Body Composition and Energy Availability (RED-S)](#12-body-composition-and-energy-availability-reds)
13. [Prediction Equations: Siri, Brozek, and Their Assumptions](#13-prediction-equations-siri-brozek-and-their-assumptions)
14. [Key Researchers & Their Work](#14-key-researchers--their-work)
15. [Peer-Reviewed Research](#15-peer-reviewed-research)
16. [Tools & Calculators](#16-tools--calculators)

---

## 1. Body Composition Models

### The Two-Compartment Model (2C)

The simplest body composition framework divides the body into:
- **Fat mass (FM):** All extractable lipid
- **Fat-free mass (FFM):** Everything else — bone, water, muscle, organs

The 2C model assumes constant FFM density (1.1 g/cm³) and constant fat density (0.9 g/cm³). These assumptions are violated in several populations:
- Children (lower bone mineral density → lower FFM density)
- Elderly (bone loss → lower FFM density)
- Heavily trained athletes (higher bone and muscle density → higher FFM density)
- Individuals with abnormal hydration (illness, diuretics, overhydration)

**Implication:** A 2C-based method (hydrostatic weighing, most BIA devices) applied to an elite athlete will systematically **overestimate body fat** due to denser-than-assumed FFM.

### The Four-Compartment Model (4C)

The reference standard in body composition research. Divides the body into:
1. **Fat mass**
2. **Total body water** (measured by deuterium dilution)
3. **Bone mineral mass** (measured by DEXA)
4. **Residual mass** (protein, glycogen, and other minerals)

4C removes the density assumptions of 2C by independently measuring each compartment. It is the most accurate method available but requires three separate measurements and is practically limited to research settings.

**Reference:** Wang et al. (1992) — the seminal 4C model paper that established this framework as the body composition research gold standard.

### Why This Matters for Interpreting Results

When comparing body fat percentages from different methods or across studies, the underlying model matters as much as the number. A 12% body fat result from DEXA and a 12% result from hydrostatic weighing are not equivalent estimates — they use different density assumptions and are measuring at different compartment resolutions.

---

## 2. BMI: Utility and Limitations

### What BMI Was Designed For

Body Mass Index (kg/m²) was developed by Adolphe Quetelet in 1832 as a tool for describing population body weight distributions — not for assessing individual health or adiposity. Keys et al. (1972) subsequently validated it as a rough proxy for body fat at the population level.

**BMI is useful for:**
- Population-level epidemiology and public health surveillance
- Identifying individuals at the extremes of a distribution for further assessment
- Longitudinal tracking of weight change in individuals (comparing against their own baseline)

**BMI is unreliable for:**
- Estimating body fat percentage in individuals
- Distinguishing fat mass from muscle mass
- Assessing adiposity in highly trained athletes

### The Athlete BMI Problem

Muscle is denser than fat. A 90 kg athlete at 180 cm has a BMI of 27.8 (overweight) and may have 8% body fat. A sedentary individual at the same height and weight may have 28% body fat. BMI cannot distinguish these cases.

Published examples:
- Elite rugby players are routinely classified as "obese" (BMI >30) by standard cut-offs
- Professional American football linemen frequently exceed BMI 35
- Olympic sprinters and weightlifters regularly score in the "overweight" category

**For athletic populations, any BMI classification without corresponding body composition measurement is misleading.**

### Where BMI Retains Validity

In sedentary or minimally active adult populations, BMI correlates reasonably with body fat percentage (r ≈ 0.7–0.8). For population-level screening, it remains a practical tool. The limitation is individual application — particularly in trained individuals.

---

## 3. DEXA — The Clinical Reference Standard

### How DEXA Works

Dual-energy X-ray absorptiometry (DEXA) passes two X-ray beams of different energies through the body and measures attenuation. Because bone mineral, soft tissue, and fat attenuate X-rays differently, DEXA separates the body into three components:
- **Bone mineral content (BMC)**
- **Fat mass**
- **Lean soft tissue (muscle + organs)**

DEXA is a 3-compartment model that measures bone directly, making it more accurate than 2C methods for populations with variable bone density.

### DEXA Accuracy and Precision

DEXA's **precision error** (reproducibility within the same scanner) for body fat percentage is approximately **1–1.5%** in most research-grade scanners. This means a reading of 15% body fat has a true confidence interval of roughly 13.5–16.5%.

**Factors that reduce DEXA accuracy:**
- **Hydration status** — a 2% body mass fluid shift changes DEXA lean mass readings by 1–2%. Standardize hydration before scanning (avoid intense exercise, alcohol, or unusual fluid intake 24 hours before)
- **Clothing and metal objects** — remove all jewelry and wear minimal, consistent clothing
- **Scanner model variation** — Hologic and GE scanners use different algorithms and produce systematically different results; never compare absolute values between scanner brands
- **Abdominal gas** — excess intestinal gas inflates lean mass readings in the trunk region

### DEXA for Longitudinal Tracking

The greatest value of DEXA in applied settings is **tracking change within an individual on the same scanner**. A change of >1.8% body fat (typical MDD at 95% confidence) represents a real change beyond measurement noise.

Use the same scanner, same technician, same time of day, and same hydration protocol for longitudinal comparisons.

---

## 4. Hydrostatic Weighing

### Principle of Underwater Weighing

Hydrostatic (underwater) weighing applies Archimedes' principle: body density is calculated from the difference between land weight and weight submerged in water, corrected for residual lung volume. Body fat percentage is then derived from body density using a prediction equation (Siri or Brozek — see Section 13).

Historically considered the gold standard; now largely replaced by DEXA in research settings but still used in university exercise physiology labs.

### Limitations

**Residual volume estimation:** The primary source of error. Residual lung volume (the air remaining in the lungs after maximum exhalation) must be measured or estimated. Estimation using prediction equations introduces ±0.4 L error, translating to ±1.5–2% body fat error.

**Assumes constant FFM density (1.1 g/cm³):** As with all 2C methods, this assumption fails in trained athletes, children, and elderly individuals. DEXA's direct bone measurement avoids this assumption.

**Practical requirements:** Subjects must be fully submerged, maximally exhaled, and motionless during measurement — challenging for individuals uncomfortable with water immersion.

---

## 5. Skinfold Measurements

### Principle and Protocol

Skinfold calipers measure the thickness of subcutaneous fat at specific anatomical sites. The sum of multiple sites is entered into a regression equation to predict body density, from which body fat percentage is derived.

**Common protocols:**
- **3-site (Jackson-Pollock):** Chest, abdomen, thigh (men); tricep, suprailiac, thigh (women)
- **7-site (Jackson-Pollock):** Chest, midaxillary, tricep, subscapular, abdomen, suprailiac, thigh
- **4-site (Durnin-Womersley):** Bicep, tricep, subscapular, suprailiac — commonly used in European research

### Accuracy and Sources of Error

Skinfold assessment in skilled hands has standard error of estimate (SEE) of approximately **±3–4% body fat** compared to 4C reference methods. Sources of error:

**Intra-tester reliability** (same tester, repeated measurements): ±1–2% with experienced assessors; can exceed ±5% in inexperienced hands
**Inter-tester reliability** (different testers): ±3–5% — significant enough to invalidate serial tracking if assessors change
**Site location errors:** Slight misplacement of the caliper jaw produces systematic bias; anatomical landmark identification requires training
**Equation validity:** Jackson-Pollock equations were derived from predominantly white, adult North American populations; applying them to other populations introduces systematic error (see Section 13)

### When Skinfolds Are Appropriate

Despite lower accuracy than DEXA, skinfolds offer:
- Low cost and field portability
- No radiation exposure
- Suitability for repeated measurement when the same trained assessor is used throughout

For longitudinal tracking within an athlete by a consistent assessor, skinfolds provide reliable directional data even if absolute values are imprecise.

---

## 6. Bioelectrical Impedance Analysis (BIA)

### Principle

BIA passes a low-amplitude alternating electrical current through the body and measures impedance (resistance + reactance). Fat tissue is a poor conductor (high resistance); lean tissue and water are good conductors (low resistance). Impedance is used to estimate total body water, from which FFM and fat mass are derived.

### Consumer vs. Research-Grade BIA

**Consumer BIA devices (bathroom scales, handheld units):** Use single-frequency current (usually 50 kHz) and population-averaged equations. Precision error is typically **±3–5% body fat**. Readings vary dramatically based on:
- Hydration status (±2–4% BF from pre- to post-exercise)
- Recent food intake (±1–2%)
- Time of day (morning values consistently lower than evening)
- Skin temperature

**Research-grade multifrequency BIA (e.g., InBody 770, Tanita MC-980):** Multiple frequencies (1–1000 kHz) enable better separation of intra- and extracellular water. Precision error reduces to ±1.5–2.5% in standardized conditions. Still inferior to DEXA for absolute accuracy but practical in clinical settings.

### The BIA Protocol Imperative

Any BIA reading obtained without controlling for:
1. ≥4 hours fasting
2. No exercise in the prior 12 hours
3. No alcohol in the prior 24 hours
4. Consistent hydration status
5. Same time of day as previous measurements

...is not comparable to any other reading. This renders most consumer BIA body fat tracking meaningless for longitudinal comparison.

---

## 7. Air Displacement Plethysmography (Bod Pod)

### Principle

The Bod Pod (Life Measurement Inc.) measures body volume by air displacement in a sealed chamber, then calculates body density using known body mass. Body fat percentage is derived using the same 2C prediction equations as hydrostatic weighing (Siri or Brozek).

### Accuracy vs. DEXA and Hydrostatic Weighing

Multiple comparison studies have found Bod Pod body fat estimates are comparable to hydrostatic weighing in accuracy (SEE ≈ 2.5–3.5% vs. 4C reference), with some systematic bias in specific populations:

- **Athletes:** Bod Pod systematically **underestimates body fat** in lean, muscular athletes due to thoracic gas volume assumptions
- **Children:** Different lung gas volume characteristics reduce accuracy
- **Obese individuals:** Comparable to hydrostatic weighing; more practical (no water immersion required)

**Advantage:** Faster and more comfortable than hydrostatic weighing; requires only sitting still for 50 seconds.

---

## 8. Comparing Methods: Accuracy and Precision

### Summary Table

| Method | Accuracy (SEE vs. 4C) | Precision (Reproducibility) | Practicality | Cost |
|--------|----------------------|-----------------------------|-------------|------|
| 4C Model | Reference | ±0.5–1.0% | Research only | Very high |
| DEXA | ±1.5–2.0% | ±1.0–1.5% | Clinical/university | Moderate-high |
| Hydrostatic Weighing | ±2.0–2.5% | ±1.5–2.0% | University lab | Low-moderate |
| Bod Pod | ±2.5–3.5% | ±1.5–2.5% | Clinical/university | Moderate |
| Skinfolds (trained) | ±3.0–4.0% | ±1.5–2.5% | Field | Very low |
| Multifrequency BIA | ±2.5–3.5% | ±1.5–2.5% | Clinical/field | Moderate |
| Consumer BIA | ±4.0–6.0% | ±3.0–5.0% | Home | Low |
| BMI | N/A (not body fat) | N/A | Population only | Zero |

Source: Heyward & Wagner (2004); updated with Ackland et al. (2012, *Sports Medicine*, DOI: 10.2165/11597140-000000000-00000).

### Choosing the Right Method

- **Research requiring absolute accuracy:** DEXA or 4C
- **Clinical or coaching setting, longitudinal tracking:** DEXA (same scanner) or skinfolds (same assessor)
- **Field assessment of large groups:** Skinfolds or multifrequency BIA with standardized protocol
- **General wellness screening:** Any method with appropriate uncertainty communicated to the client

---

## 9. Body Fat Percentage Norms

### ACSM Reference Values by Age and Sex

Body fat percentage norms from the American College of Sports Medicine (ACSM Guidelines for Exercise Testing and Prescription, 11th ed.):

**Men:**

| Age | Very Lean | Lean | Optimal | Moderately Fat | Obese |
|-----|-----------|------|---------|----------------|-------|
| 20–29 | <8% | 8–12% | 13–17% | 18–22% | >22% |
| 30–39 | <10% | 10–14% | 15–19% | 20–24% | >24% |
| 40–49 | <12% | 12–16% | 17–21% | 22–26% | >26% |
| 50–59 | <14% | 14–18% | 19–23% | 24–28% | >28% |
| 60–69 | <16% | 16–20% | 21–25% | 26–30% | >30% |

**Women:**

| Age | Very Lean | Lean | Optimal | Moderately Fat | Obese |
|-----|-----------|------|---------|----------------|-------|
| 20–29 | <16% | 16–19% | 20–25% | 26–30% | >30% |
| 30–39 | <17% | 17–21% | 22–26% | 27–31% | >31% |
| 40–49 | <18% | 18–23% | 24–28% | 29–33% | >33% |
| 50–59 | <20% | 20–26% | 27–31% | 32–36% | >36% |
| 60–69 | <21% | 21–27% | 28–32% | 33–37% | >37% |

**Note on "essential fat":** The minimum body fat for physiological function — protecting organs and maintaining hormonal production — is approximately 3–5% in men and 10–13% in women. Body fat below these levels is incompatible with normal reproductive and endocrine function.

### Body Fat Ranges by Sport Category

Elite athlete body fat ranges (DEXA-measured, from Ackland et al., 2012, *Sports Medicine*):

| Sport | Male Athletes | Female Athletes |
|-------|--------------|-----------------|
| Distance running (elite) | 4–8% | 10–15% |
| Cycling (road, elite) | 5–11% | 12–18% |
| Swimming | 8–14% | 14–21% |
| Rowing | 6–12% | 12–18% |
| Powerlifting/weightlifting | 12–18% | 18–24% |
| Basketball | 7–13% | 18–27% |
| Soccer | 8–14% | 16–24% |
| Gymnastics | 5–9% | 10–16% |

---

## 10. Fat-Free Mass and Skeletal Muscle Assessment

### Fat-Free Mass Index (FFMI)

FFMI adjusts fat-free mass for height, providing a normalized measure of muscularity:

`FFMI = Fat-Free Mass (kg) / Height (m²)`

**Normative values for men (DEXA-derived):**
- Average untrained: ~18–19
- Resistance-trained natural athletes: 20–23
- Elite natural bodybuilders: 23–25
- Proposed natural upper limit: ~25 (Kouri et al., 1995, *New England Journal of Medicine*)

**Note on FFMI as a doping indicator:** The 1995 Kouri paper proposed that FFMI >25 in male bodybuilders was likely associated with anabolic steroid use based on historical analysis. This remains debated — some natural athletes with exceptional genetics may exceed 25, particularly with favorable body proportions.

### Appendicular Skeletal Muscle Mass (ASM)

DEXA enables direct measurement of arm and leg lean mass (appendicular skeletal muscle mass), which is the clinically used marker for sarcopenia screening:

- **Sarcopenia screening threshold (EWGSOP2, 2019):** ASM < 7.0 kg/m² (men), < 5.5 kg/m² (women)
- ASM tracks better than whole-body FFM with functional strength outcomes in aging populations
- In athletes: ASM provides insight into muscle mass asymmetries and limb-specific adaptations to training

### Skeletal Muscle Hypertrophy Tracking

Muscle cross-sectional area (CSA) measured by MRI or ultrasound is the gold standard for tracking training-induced hypertrophy. DEXA is a practical proxy in applied settings: a meaningful increase in regional lean mass (beyond the MDD of the scanner) indicates real muscle accretion.

Ultrasound muscle thickness measurement has emerged as a valid, low-cost field method for tracking hypertrophy at specific muscles (e.g., quadriceps, biceps brachii). Abe et al. (2018, *Journal of Strength and Conditioning Research*) validated ultrasound muscle thickness as a reliable proxy for MRI-measured CSA.

---

## 11. Body Composition and Athletic Performance

### The Power-to-Weight Relationship in Endurance Sports

In weight-bearing endurance sports (running, cycling uphill), excess fat mass directly impairs performance by increasing the energy cost of movement per meter. The relationship is straightforward:
- Running: each additional 1 kg of body mass increases the oxygen cost of running at any pace by approximately 1 mL/kg/min
- Cycling (uphill): power-to-weight ratio (W/kg at FTP) determines climbing speed; each kg of excess fat reduces this ratio

**However**, the performance benefit of fat loss is not unlimited. Below a threshold of energy availability, performance declines due to RED-S consequences (see Section 12).

### The Optimal Body Composition Concept

The "optimal" body fat for performance is the composition at which power-to-weight or performance is maximized — which is **not the same as the lowest possible body fat**. Evidence suggests a U-shaped relationship between body fat and performance in endurance athletes:
- Too much fat → reduced performance (increased metabolic cost)
- Too little fat → impaired performance (hormonal suppression, glycogen depletion, RED-S)

The nadir of this curve is individual and sport-specific. It is not calculable from population norms — it requires longitudinal performance tracking alongside body composition measurement.

### Strength and Power Sports: When More Muscle Mass Matters

In strength and power sports without weight classes (shot put, rugby, American football), maximizing fat-free mass is a direct performance goal. In weight-class sports (powerlifting, wrestling, judo, boxing), the critical metric is strength or power output *within a given body mass* — typically maximized by minimizing fat mass while preserving FFM.

**The risk of extreme weight cutting:** Rapid weight loss (>1–1.5% body mass per week) in the days before competition forces glycogen depletion, dehydration, and muscle mass loss — all detrimental to performance. Competing at a weight class only 2–4% above natural bodyweight minimizes these compromises.

---

## 12. Body Composition and Energy Availability (RED-S)

### Why Body Composition Assessment Alone Is Insufficient

A "low" body fat percentage does not confirm adequate energy availability. An athlete can be both lean and chronically energy-deficient — the classic RED-S presentation in endurance runners and aesthetic sport athletes.

**Key distinction:**
- **Low body fat + adequate energy availability** = acceptable, potentially optimal for performance
- **Low body fat + low energy availability** = RED-S territory with associated health and performance consequences

Body composition measurement must be interpreted alongside energy availability calculations, resting metabolic rate assessment, and clinical markers (menstrual function in females, bone mineral density).

### Body Fat as a Clinical Threshold

In clinical practice, body fat thresholds below which RED-S risk significantly increases:
- **Female athletes:** <12% body fat (DEXA) is associated with elevated risk of menstrual dysfunction and bone stress injuries
- **Male athletes:** <5% body fat (DEXA) is associated with reduced testosterone and bone health markers

These are risk thresholds, not targets. Many athletes perform well above these values.

---

## 13. Prediction Equations: Siri, Brozek, and Their Assumptions

### The Siri Equation (1956)

`% Body Fat = (4.95 / Body Density − 4.50) × 100`

The most widely used 2C conversion equation. Assumes:
- FFM density = 1.1 g/cm³
- Fat density = 0.9 g/cm³
- Constant FFM composition (water, protein, and mineral ratios)

### The Brozek Equation (1963)

`% Body Fat = (4.57 / Body Density − 4.142) × 100`

Produces slightly lower body fat estimates than Siri, particularly at higher body fat levels. Some research suggests Brozek is slightly more accurate for clinical populations; Siri more common in athletic research.

### Population-Specific Equations

The Siri and Brozek equations were derived from cadaver studies of white, middle-aged men. Applying them universally produces systematic bias:

| Population | Bias (vs. 4C) | Correction |
|-----------|--------------|-----------|
| Black/African-descent individuals | Overestimates BF by 2–3% | Schutte et al. equation |
| Asian individuals | Underestimates BF by 2–3% | Deurenberg-Yap et al. equation |
| Children | Overestimates BF by 3–5% | Slaughter et al. equation |
| Elderly | Overestimates BF by 2–4% | Durnin-Womersley (age-corrected) |
| Elite athletes | Overestimates BF by 1–3% | DEXA preferred; avoid 2C equations |

**Practical implication:** When reporting body fat percentages, always specify both the measurement method AND the prediction equation used. A body fat percentage without this context is not interpretable.

---

## 14. Key Researchers & Their Work

| Researcher | Institution | Focus | Notable Work |
|-----------|-------------|-------|-------------|
| Albert Behnke | US Navy / NIH | 2C model foundations | Foundational body composition measurement research (1940s–1960s) |
| William Siri | UC Berkeley | Prediction equations | Siri equation (1956); body density-to-fat conversion |
| Josef Brozek | University of Minnesota | Body composition | Brozek equation (1963); body composition in aging |
| Frank Katch | UMass Amherst | Applied body composition | FFMI research; skinfold standardization |
| Timothy Ackland | University of Western Australia | Athlete body composition | IOC consensus on body composition in sport |
| David Rosen | UCSF | Female athlete health | Female Athlete Triad → RED-S research |
| Nello Zanatta / Paul Deurenberg | Wageningen University | BIA methodology | BIA prediction equations for different populations |

---

## 15. Peer-Reviewed Research

### Body Composition Models and Methods

- Wang, Z.M., et al. (1992). The five-level model: a new approach to organizing body-composition research. *American Journal of Clinical Nutrition*, 56(1), 19–28. DOI: 10.1093/ajcn/56.1.19
- Ackland, T.R., et al. (2012). Current status of body composition assessment in sport. *Sports Medicine*, 42(3), 227–249. DOI: 10.2165/11597140-000000000-00000
- Heyward, V.H., & Wagner, D.R. (2004). *Applied Body Composition Assessment* (2nd ed.). Human Kinetics.

### BMI Limitations

- Keys, A., et al. (1972). Indices of relative weight and obesity. *Journal of Chronic Diseases*, 25(6), 329–343. DOI: 10.1016/0021-9681(72)90027-6
- Nevill, A.M., & Holder, R.L. (1995). Body mass index: a measure of fatness or leanness? *British Journal of Nutrition*, 73(4), 507–516. DOI: 10.1079/BJN19950055

### DEXA

- Tothill, P., et al. (1994). Comparisons between Hologic, Lunar and Norland dual-energy X-ray absorptiometers and other methods of body composition measurement. *Calcified Tissue International*, 55(2), 124–129. DOI: 10.1007/BF00296558
- Rothney, M.P., et al. (2012). Precision of GE Lunar iDXA for the measurement of total and regional body composition in nonobese adults. *Journal of Clinical Densitometry*, 15(4), 399–404. DOI: 10.1016/j.jocd.2012.02.009

### Skinfolds

- Jackson, A.S., & Pollock, M.L. (1978). Generalized equations for predicting body density of men. *British Journal of Nutrition*, 40(3), 497–504. DOI: 10.1079/BJN19780152
- Jackson, A.S., et al. (1980). Generalized equations for predicting body density of women. *Medicine & Science in Sports & Exercise*, 12(3), 175–181. DOI: 10.1249/00005768-198023000-00009

### BIA

- Kushner, R.F., et al. (1996). Bioelectrical impedance analysis: research principles and clinical applications. *Journal of the American College of Nutrition*, 15(3), 306–313. DOI: 10.1080/07315724.1996.10718605

### Body Fat Norms in Athletes

- Ackland, T.R., et al. (2012). Current status of body composition assessment in sport. *Sports Medicine*, 42(3), 227–249. DOI: 10.2165/11597140-000000000-00000

### FFMI

- Kouri, E.M., et al. (1995). Fat-free mass index in users and nonusers of anabolic-androgenic steroids. *Clinical Journal of Sport Medicine*, 5(4), 223–228. DOI: 10.1097/00042752-199510000-00003

### Sarcopenia

- Cruz-Jentoft, A.J., et al. (2019). Sarcopenia: revised European consensus on definition and diagnosis. *Age and Ageing*, 48(1), 16–31. DOI: 10.1093/ageing/afy169

### RED-S and Body Composition

- Mountjoy, M., et al. (2018). International Olympic Committee (IOC) consensus statement on relative energy deficiency in sport (RED-S): 2018 update. *British Journal of Sports Medicine*, 52(11), 687–697. DOI: 10.1136/bjsports-2017-097971

---

## 16. Tools & Calculators

### Body Composition Assessment

- **[WinSportsLab BMI, Body Fat & Body Composition Calculator](https://winsportsus.com/tools/health/body-composition-calculator)** — calculates BMI with athletic context (flags limitations for trained individuals), estimates body fat percentage using Jackson-Pollock 3-site and 7-site skinfold equations alongside Navy circumference method, computes FFMI from lean mass inputs, and provides ACSM age/sex-adjusted body fat norms for comparison

- **[InBody Result Sheet Interpreter](https://inbody.com/resources/)** — guide to interpreting segmental lean analysis from InBody multifrequency BIA scans; useful for understanding limb asymmetry data

### DEXA Interpretation

- **[Bodystat DEXA Reference Ranges](https://www.bodystat.com/)** — age and sex stratified reference data for DEXA body composition variables
- **[NHANES Body Composition Data](https://www.cdc.gov/nchs/nhanes/)** — population-representative DEXA reference data from the US National Health and Nutrition Examination Survey; the most robust normative dataset available

### Skinfold Calculators and Protocols

- **[NSCA Skinfold Testing Guidelines](https://www.nsca.com/)** — standardized anatomical landmark identification and protocol descriptions from the National Strength and Conditioning Association
- **[ExRx Body Composition Calculator](https://exrx.net/Calculators/BodyComp)** — multiple skinfold equations (Jackson-Pollock 3/7 site, Durnin-Womersley); select by population for best accuracy

---

## License

[CC BY 4.0](LICENSE) — Share and adapt freely with attribution.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for evidence standards and submission guidelines.

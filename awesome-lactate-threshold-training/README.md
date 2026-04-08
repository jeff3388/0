# Awesome Lactate Threshold Training [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated, evidence-based collection of resources for understanding, testing, and training at the lactate threshold — the most important physiological marker in endurance sports performance.

![Last Updated](https://img.shields.io/badge/updated-April%202026-brightgreen)
![License](https://img.shields.io/badge/license-CC%20BY%204.0-blue)
![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-orange)

---

## Why Lactate Threshold Matters

Of all the physiological variables in endurance sports — VO2max, economy, body composition — **lactate threshold is the strongest predictor of real-world race performance** among athletes of similar VO2max.

Two athletes with identical VO2max values can have race times differing by 15–20 minutes in a marathon. The athlete who can sustain a higher fraction of their VO2max before crossing their lactate threshold will almost always win.

Yet most athletes train without ever testing their LT, often guessing at zones using formulas (220 − age) that can be off by 15–20 bpm. This list exists to close that gap.

---

## Table of Contents

1. [Understanding Lactate Physiology](#1-understanding-lactate-physiology)
2. [LT1 vs LT2: The Critical Distinction](#2-lt1-vs-lt2-the-critical-distinction)
3. [Field Testing Protocols](#3-field-testing-protocols)
4. [Laboratory Testing Methods](#4-laboratory-testing-methods)
5. [Training Methodologies](#5-training-methodologies)
6. [Training Plans & Periodization](#6-training-plans--periodization)
7. [Software & Analysis Tools](#7-software--analysis-tools)
8. [Wearables for LT Monitoring](#8-wearables-for-lt-monitoring)
9. [Key Researchers & Frameworks](#9-key-researchers--frameworks)
10. [Peer-Reviewed Research](#10-peer-reviewed-research)
11. [Books](#11-books)
12. [Podcasts & Video](#12-podcasts--video)
13. [Community Resources](#13-community-resources)

---

## 1. Understanding Lactate Physiology

### What Is Lactate?

Lactate is not lactic acid, and it is not a waste product. This distinction is not semantic — it reflects a fundamental shift in our understanding of exercise metabolism.

**The old model (incorrect):** Hard exercise → lactic acid production → lactate accumulates → burning sensation → performance decline

**The current model:** Lactate is produced continuously at all exercise intensities by working muscle as a byproduct of glycolysis. At low intensities, it is cleared as fast as it is produced — primarily oxidized as fuel by mitochondria in slow-twitch fibers and cardiac muscle. As intensity increases, production rate eventually exceeds clearance rate, causing accumulation.

The "burn" felt during intense exercise is caused by proton (H⁺) accumulation and metabolic acidosis — not lactate itself. Lactate is actually a symptom of the underlying metabolic shift, not the cause of fatigue.

> Key reference: Brooks GA. (2018). "The Science and Translation of Lactate Shuttle Theory." *Cell Metabolism.* 27(4):757–785. [PMID: 29617640]

### The Lactate Curve

A standard lactate profiling test plots blood lactate (mmol/L) against exercise intensity (speed or power). The resulting curve shows:

```
Blood Lactate (mmol/L)
     |                                    ●
 8   |                                 ●
 6   |                              ●
 4   |                           ●
 3   |                        ●   ← LT2 / OBLA (~4 mmol/L)
 2   |              ●  ●  ●           
 1   |  ● ●  ●                  ← LT1 (~2 mmol/L)
 0.5 |●
     └─────────────────────────────────────────→
       Rest  Easy  Mod  Tempo  Hard  Very Hard
```

**LT1 (~2 mmol/L):** First inflection — the aerobic threshold where lactate starts rising above baseline  
**LT2 (~4 mmol/L):** Second inflection — the anaerobic threshold / MLSS where exponential accumulation begins

---

## 2. LT1 vs LT2: The Critical Distinction

Understanding both thresholds and their differences is fundamental to intelligent training zone design.

| | LT1 (Aerobic Threshold) | LT2 (Anaerobic Threshold / MLSS) |
|---|---|---|
| **Blood lactate** | ~2 mmol/L (highly individual) | ~4 mmol/L (highly individual) |
| **Also called** | VT1, AeT, aerobic threshold, Zone 2 ceiling | VT2, AnT, MLSS, FTP proxy, "threshold" |
| **Subjective feel** | Comfortable, conversational | Hard but manageable; ~1-hour race effort |
| **% of VO2max** | ~55–75% | ~75–90% |
| **% of HRmax** | ~65–75% | ~80–92% |
| **Sustainable duration** | Hours (theoretically unlimited with fueling) | ~45–70 minutes continuously |
| **Primary training effect** | Mitochondrial biogenesis, fat oxidation, aerobic base | VO2max fraction increase, "raising the ceiling" |
| **Training methods** | Long slow distance, Zone 2 runs | Tempo, cruise intervals, threshold intervals |

### Why Both Matter

- **LT1 determines your aerobic base**: The higher your LT1 (relative to max), the more of your capacity you can access aerobically. An athlete with LT1 at 75% VO2max is vastly more efficient than one at 55%.
- **LT2 determines your sustainable race pace**: In marathon running, elite athletes race at or just below LT2. The gap between LT1 and LT2 is where medium-long distance race pace lives.

### The LT1–LT2 Gap

A large gap between LT1 and LT2 (in terms of % of max HR or power) indicates good aerobic development: you have a wide aerobic range where fat oxidation remains efficient. A narrow gap indicates the athlete hits threshold quickly — often seen in athletes who overtrain at "moderate" intensities.

---

## 3. Field Testing Protocols

### 3.1 The 30-Minute All-Out Test (FTP/LT2 Proxy)

The most widely used field test in cycling; applicable to running as well.

**Protocol:**
1. 45-minute warm-up including 2×3 min at tempo effort
2. 5-minute all-out effort (clears legs, not part of the test)
3. 10-minute easy recovery
4. **30 minutes all-out at maximum sustainable effort**
5. Average power or pace over the 30 minutes = approximately LT2

**Notes:**
- Coggan's original estimate: FTP (1-hour power) ≈ 95% of 20-minute power. The 30-minute protocol removes this 5% adjustment.
- Pacing strategy is critical: even pacing, not starting too hard
- Best practiced on flat, consistent terrain or a trainer (cycling) or track (running)
- Validity for LT2: Moderate-High. Closely approximates MLSS in most athletes.

### 3.2 3×8 Minute Progressive Threshold Test

More conservative than the 30-min all-out; useful for athletes newer to testing.

**Protocol:**
1. Warm up 15 minutes easy
2. 8 minutes at "comfortably hard" (perceived effort ~7/10)
3. 4 minutes easy recovery
4. 8 minutes at "hard" (PE ~8/10)
5. 4 minutes easy
6. 8 minutes at "very hard, maximal sustainable" (PE ~9/10)
7. Record average HR for the third 8-minute block
8. That HR − 5 bpm ≈ LT2 proxy

**Notes:** Less precise than 30-min test but lower fatigue cost; good for monthly retesting.

### 3.3 LT1 Field Test: Cardiac Drift Method

Estimates LT1 using the principle that below LT1, cardiac drift (HR creep at fixed pace) is minimal.

**Protocol:**
1. Set a constant, easy pace (estimated ~65–70% HRmax)
2. Run for 60 minutes at exactly that pace
3. Record HR at minutes 10 and 60
4. If HR at minute 60 > HR at minute 10 by >5 bpm: pace is above LT1 → slow down
5. If HR drift < 3 bpm: you are likely at or below LT1
6. Iterate over multiple sessions until you identify the fastest pace with <3 bpm drift over 60 min

**Notes:** Time-intensive (multiple sessions), but requires no equipment beyond a GPS watch. Phil Maffetone popularized a version of this method.

### 3.4 DFA Alpha-1 Method (Most Accurate Without Lab)

See [Zone 2 Training Protocols repo](https://github.com/twjojo/zone2-training-protocols) for full DFA-α1 protocol. In brief:
- Requires chest strap HR monitor (Polar H10, Garmin HRM-Pro)
- Records R-R intervals during progressive effort
- DFA-α1 = 0.75 corresponds to LT1
- Analysis via Kubios HRV or HRV Logger

> Paper: Rogers B, et al. (2021). *Int J Environ Res Public Health.* 18(2):576.

### 3.5 Talk Test for LT1 Estimation

**Protocol:** During a progressive effort test, recite a standardized passage (e.g., Pledge of Allegiance or a known paragraph) every 2 minutes:
- "Equivocal" (can speak but somewhat uncomfortable) = ~LT1
- Clear comfort → equivocal transition marks the aerobic threshold

> Paper: Persinger R, et al. (2004). "Consistency of the Talk Test for Exercise Prescription." *Med Sci Sports Exerc.* 36(9):1632–6. [PMID: 15354047]

---

## 4. Laboratory Testing Methods

### Incremental Lactate Profile Test (Gold Standard)

**Setup:** Treadmill or cycle ergometer with lactate analyzer (YSI 2300 or Biosen C-Line are lab standards)

**Protocol (running example):**
1. Start at 8–9 km/h
2. Increase by 1–1.5 km/h every 3–5 minutes
3. Fingertip or earlobe blood sample at end of each stage
4. Test ends at ~8–10 mmol/L or volitional exhaustion
5. Plot lactate vs. speed → identify LT1 and LT2 inflection points

**Determination methods:**
- **D-max method:** Mathematical detection of the point of maximum distance from baseline to LT2 curve
- **Fixed threshold:** LT1 = 2 mmol/L; LT2 = 4 mmol/L (population averages, not individualized)
- **Modified D-max:** More reliable than both above in most studies
- **Visual inspection by experienced practitioner:** Often used in elite sport settings

### VO2max Test with Ventilatory Threshold Detection

Ventilatory threshold analysis during VO2max testing identifies:
- **VT1** (= LT1 proxy): VE/VO2 increases without VE/VCO2 increase
- **VT2** (= LT2 proxy): Both VE/VO2 and VE/VCO2 increase

**Advantage:** No blood sampling required  
**Limitation:** Requires metabolic cart (expensive equipment)

---

## 5. Training Methodologies

### 5.1 Polarized Training (Seiler Model)

**Distribution:** ~80% below LT1 / ~20% above LT2 / minimal between LT1 and LT2

**Scientific basis:** Analysis of elite endurance athletes across multiple sports consistently shows this distribution. The "gray zone" (between LT1 and LT2) is to be avoided in high-volume periods.

**Session types:**
- Below LT1: Long easy runs/rides, active recovery
- Above LT2: VO2max intervals (e.g., 4×8 min at 5K effort), hill repeats, short race-pace work

**Best for:** Athletes with high training volume (>10 hrs/week), experienced athletes

> Reference: Seiler S. (2010). "What Is Best Practice for Training Intensity and Duration Distribution in Endurance Athletes?" *Int J Sports Physiol Perform.* 5(3):276–91.

### 5.2 Pyramidal Training

**Distribution:** Most volume below LT1, moderate volume between LT1 and LT2, small volume above LT2

**More common in:** Running (vs. cycling), athletes building toward a threshold-heavy race (10K, half-marathon)

**Compared to polarized:** More time in the moderate zone; evidence for superiority over polarized is mixed and may be athlete/sport-specific.

### 5.3 Threshold-Focused Training (Daniels, Lydiard)

**Cruise Intervals (Jack Daniels):** 3–5 × 5–10 min at T-pace (LT2 pace) with 1 min rest between. Total T-pace volume: 10% of weekly mileage.

**Tempo Runs:** 20–40 min continuous at T-pace. Less forgiving on pacing than cruise intervals.

**T-Pace Definition (Daniels):** The pace associated with a blood lactate of ~3.5–4 mmol/L, approximately 88–92% of VO2max pace.

> Reference: Daniels J. (2014). *Daniels' Running Formula,* 3rd ed. Human Kinetics.

### 5.4 Sweet Spot Training (Cycling-Derived)

Training at 88–93% of FTP — between LT2 and VO2max threshold. Popularized by TrainingPeaks and Hunter Allen. Produces high training stress per hour, but with more recovery cost than Zone 2 work.

**Evidence base:** Primarily practitioner-derived; less peer-reviewed evidence than polarized or threshold models. Effective for time-crunched athletes who cannot accumulate Zone 2 volume.

### 5.5 High-Volume Threshold Training (Norwegian Model)

Developed through the success of Norwegian elite triathletes (Blummenfelt, Christiansen). Characterized by:
- Very high volume (25–35+ hours/week for elites)
- Significant proportion at LT2 (threshold intervals)
- Systematic lactate monitoring (2 × /week testing)
- Double-threshold days (threshold AM + threshold PM)

**Note:** This approach involves high training stress and is not appropriate for recreational athletes without professional coaching and medical monitoring.

---

## 6. Training Plans & Periodization

### Season Periodization Around LT

**Base Phase (16–24 weeks before target race):**
- 80–90% of work below LT1
- LT2 work: 1× per week maximum, low volume (e.g., 2×15 min)
- Goal: Build mitochondrial density, improve LT1 pace

**Build Phase (8–16 weeks before target):**
- 70–80% below LT1
- LT2 work: 1–2× per week, increasing volume
- Add VO2max work: 1× per week

**Peak Phase (4–8 weeks before target):**
- Race-specific intensities
- LT2 work most volume-prominent phase
- Reduce below-LT1 volume to recover

**Taper (2–3 weeks before target):**
- Maintain intensity, reduce volume 20–50%
- Keep LT2 sessions but shorter

### Testing Schedule

Retest LT every 6–8 weeks to update training zones and track progression. Common errors:
- Testing while fatigued (underestimates threshold)
- Not standardizing conditions (time of day, fueling, hydration)
- Over-relying on formula-based zones without ever testing

---

## 7. Software & Analysis Tools

### Free Tools

- **[Golden Cheetah](https://www.goldencheetah.org/)** — Open-source cycling analysis; includes CP model, LT detection algorithms, zone calculations
- **[Kubios HRV Scientific](https://www.kubios.com/)** — HRV and DFA-α1 analysis; free tier supports most athlete use cases
- **[Garmin Connect](https://connect.garmin.com/)** — Zone distribution reports; lactate threshold estimation via HR data (Garmin's algorithm, moderate accuracy)
- **[Runalyze](https://runalyze.com/)** (free self-hosted or paid cloud) — Running analytics including race performance-based VO2max and pace-HR correlations

### Paid Tools

- **[WKO5](https://wko.trainingpeaks.com/)** (~$15/month) — Advanced power-based zone modeling; individualized mFTP and power curve analysis
- **[TrainingPeaks](https://www.trainingpeaks.com/)** (premium) — TSS-based load management; industry standard for coached athletes
- **[Intervals.icu](https://intervals.icu/)** (free with premium tier) — Excellent TSS tracking, zone distribution charts, fitness curve; widely used

### Lactate Testing Equipment

- **YSI 2300 STAT Plus** — Lab gold standard lactate/glucose analyzer ($3,500+); used in university research
- **Lactate Plus** (Nova Biomedical) — Portable, validated for sports science use (~$450 + strips)
- **Lactate Scout 4** (EKF) — Alternative portable option; strips cheaper than Lactate Plus
- **SensLab LaQua** — Newer portable analyzer; fewer validation studies in sports science context

---

## 8. Wearables for LT Monitoring

### Garmin Devices

Garmin's lactate threshold detection uses HR vs. pace relationships from training data. **Accuracy varies widely** — useful as a trend indicator but not for precise zone setting. Primary value: flagging when threshold is improving (pace at threshold HR increases).

- Best used: With chest strap (HRM-Pro Plus) for more accurate R-R data
- Limitation: Black-box algorithm, cannot be audited

### WHOOP & Oura

Provide HRV and recovery metrics useful for readiness monitoring but do not directly assess LT. Useful for deciding when to do a hard threshold session vs. Zone 2 only.

### Moxy Monitor (Muscle Oxygenation)

Near-infrared spectroscopy (NIRS) sensor placed on muscle belly. Measures SmO2 (muscle oxygen saturation):
- **SmO2 plateau** during increasing effort corresponds to LT1/LT2 region
- Can detect threshold transitions in real time without blood sampling

**Cost:** ~$650–$900  
**Validation:** Growing body of research; used by some elite programs

---

## 9. Key Researchers & Frameworks

### Jack Daniels, PhD — VDOT & T-Pace System
*Track coach, exercise physiologist; 2× Olympic coach*

Developed the VDOT system mapping race performance to training paces (E, M, T, I, R). T-pace corresponds approximately to LT2. The system has been used by millions of runners.

- Book: *Daniels' Running Formula* (1998, 2005, 2014)
- VDOT Calculator: Available at Running for Fitness and various online implementations

For precise VDOT-derived target paces from goal race times, [WinSportsLab's Marathon Pace Calculator](https://winsportsus.com/tools/running/marathon-pace-calculator) and [Half Marathon Pace Calculator](https://winsportsus.com/tools/running/half-marathon-pace-calculator) model these threshold pacing relationships.

### Stephen Seiler, PhD — Polarized Training
*University of Agder, Norway*

Quantified the training intensity distribution of world-class endurance athletes across rowing, cross-country skiing, cycling, and running. Consistently found ~80% below LT1, ~20% above LT2.

### Jan Olbrecht, PhD — Lactate Profiling in Practice
*Belgian exercise physiologist and coach*

Author of *The Science of Winning* (2000) — one of the most detailed practical guides to using lactate profiling to optimize training. Particularly influential in swimming and rowing coaching.

### Veronique Billat, PhD — VVLA/Lactate Minimum Speed
*University of Paris*

Developed methods for calculating lactate minimum speed (LMS), a non-exhaustive proxy for LT2. Extensive research on velocity at VO2max (vVO2max) and its relationship to LT.

---

## 10. Peer-Reviewed Research

### Foundational Lactate Science

- **Brooks GA.** (2018). The Science and Translation of Lactate Shuttle Theory. *Cell Metab.* 27(4):757–785. [PMID: 29617640]
- **Wasserman K, McIlroy MB.** (1964). Detecting the Threshold of Anaerobic Metabolism in Cardiac Patients During Exercise. *Am J Cardiol.* 14:844–52.
- **Kindermann W, et al.** (1979). The Significance of the Aerobic-Anaerobic Transition for the Determination of Work Load Intensities During Endurance Training. *Eur J Appl Physiol.* 42(1):25–34.

### LT Testing Methods

- **Heck H, et al.** (1985). Justification of the 4 mmol/l Lactate Threshold. *Int J Sports Med.* 6(3):117–30. [PMID: 4030186]
- **Cheng B, et al.** (1992). A New Approach for the Determination of Ventilatory and Lactate Thresholds. *Int J Sports Med.* 13(7):518–22.
- **Borszcz FK, et al.** (2019). Functional Threshold Power in Cyclists: Validity of the Concept and Physiological Responses. *Int J Sports Physiol Perform.* 14(6):805–812.

### Training Distribution & Polarization

- **Seiler KS, Kjerland GØ.** (2006). Quantifying Training Intensity Distribution in Elite Endurance Athletes. *Scand J Med Sci Sports.* 16(1):49–56.
- **Stöggl T, Sperlich B.** (2014). Polarized Training Has Greater Impact on Key Endurance Variables Than Threshold, High Intensity, or High Volume Training. *Front Physiol.* 5:33.
- **Kenneally M, et al.** (2018). The Effect of Periodization and Training Intensity Distribution on Middle- and Long-Distance Running Performance. *Int J Sports Physiol Perform.* 13(9):1114–1121.

### Threshold Training Interventions

- **Londeree BR.** (1997). Effect of Training on Lactate/Ventilatory Thresholds: A Meta-Analysis. *Med Sci Sports Exerc.* 29(6):837–43.
- **Laursen PB, Jenkins DG.** (2002). The Scientific Basis for High-Intensity Interval Training. *Sports Med.* 32(1):53–73.
- **Faude O, et al.** (2009). Lactate Threshold Concepts: How Valid Are They? *Sports Med.* 39(6):469–90.

---

## 11. Books

- **Daniels J.** — *Daniels' Running Formula*, 3rd ed. (2014). Human Kinetics. The definitive guide to pace-zone training for runners.
- **Olbrecht J.** — *The Science of Winning* (2000). Practical application of lactate profiling in elite coaching.
- **Friel J.** — *The Triathlete's Training Bible*, 4th ed. (2016). Comprehensive periodization with LT-based zones for multisport athletes.
- **Allen H, Coggan A, McGregor S.** — *Training and Racing with a Power Meter*, 3rd ed. (2019). Power-based LT2 (FTP) training for cyclists; foundation of modern cycling zone systems.
- **Fitzgerald M.** — *80/20 Running* (2014). Accessible introduction to polarized training for recreational runners.
- **Magness S.** — *The Science of Running* (2014). Comprehensive, research-grounded text; excellent LT training chapters.

---

## 12. Podcasts & Video

- **The Science of Ultra** (Shawn Bearden) — Multiple episodes on lactate physiology and training distribution with leading researchers
- **Fast Talk Podcast** (TrainingPeaks) — Ep. on LT testing, zone definitions, Norwegian model
- **Peter Attia Drive** — Episodes with Iñigo San Millán on LT1/LT2 distinction and metabolic testing
- **Empirical Cycling Podcast** — Technical, evidence-grounded cycling training science including LT/FTP
- **Stephen Seiler YouTube lectures** — "The Science of Endurance Training," "Polarized Training" — free, primary source

---

## 13. Community Resources

### Reddit

- [r/AdvancedRunning](https://www.reddit.com/r/AdvancedRunning/) — Weekly training threads; frequent LT and periodization discussions
- [r/triathlon](https://www.reddit.com/r/triathlon/) — Multisport LT testing and zone debates
- [r/Velo](https://www.reddit.com/r/Velo/) — Cycling FTP testing, power zone discussions

### Forums & Blogs

- **[LetsRun](https://www.letsrun.com/forum/)** — Elite running training discussion; coaches and athletes share zone protocols
- **[Slowtwitch](https://www.slowtwitch.com/)** — Triathlon-focused; strong training science community
- **[The Running Channel](https://therunningchannel.com/)** — Accessible running content including threshold explainers

### Coaches & Practitioners

- **[Fast Talk Laboratories](https://www.fasttalklabs.com/)** — Multi-sport coaching with science-based zone models
- **[Empirical Cycling](https://empiricalcycling.com/)** — Keegan Swenson, data-driven cycling coaching

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for submission guidelines.

Accepted contributions:
- Peer-reviewed research papers (with PMID or DOI)
- Tools with clear methodology documentation
- Practitioner resources from credentialed coaches/researchers
- Field testing protocols with validation references

Not accepted:
- Opinion content without scientific basis
- Brand/product promotion
- Unverified "hacks" without evidence

---

## License

[![CC BY 4.0](https://licensebuttons.net/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)

Licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).

---

*Maintained by the WinSportsLab performance research team. Last reviewed: April 2026. For educational purposes only. Seek guidance from a qualified sports medicine physician or certified coach for individualized training decisions.*

# Awesome Cycling Power Training

> A curated, evidence-based reference on cycling power physiology, FTP testing, training zone systems, periodization, and performance analytics. Built for cyclists who use data to train, not just collect it.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![Last Updated](https://img.shields.io/badge/updated-April%202026-brightgreen)
![License](https://img.shields.io/badge/license-CC%20BY%204.0-blue)

---

## What Is This Repository?

Power meters transformed cycling training by replacing subjective effort with objective mechanical output. But access to power data is only useful if you understand the physiology behind the numbers. This repository connects the data to the science.

Coverage includes:
- Power physiology: what watts measure and what they don't
- FTP (Functional Threshold Power) — science, limitations, and testing protocols
- Training zone systems: Coggan, Seiler, British Cycling, and their physiological basis
- Critical Power and W′ — a more complete model of endurance performance
- TSS, CTL, ATL, and the Performance Manager Chart: what they measure and where they fail
- Periodization models for road, track, and indoor training
- Zwift training: evidence on indoor vs. outdoor adaptation
- Pacing strategy for time trials and gran fondos
- Power-based race analysis and fatigue modeling

**Who this is for:** Cyclists training with power meters (road, track, gravel, triathlon bike leg), coaches building structured programs, and sports scientists applying power analytics to endurance performance.

---

## Table of Contents

1. [Power Physiology: What Watts Actually Measure](#1-power-physiology-what-watts-actually-measure)
2. [FTP — Science, Limitations, and Why It Persists](#2-ftp--science-limitations-and-why-it-persists)
3. [Critical Power and W′ — A More Complete Model](#3-critical-power-and-w--a-more-complete-model)
4. [Training Zone Systems Compared](#4-training-zone-systems-compared)
5. [FTP Testing Protocols](#5-ftp-testing-protocols)
6. [Training Load Metrics: TSS, CTL, ATL, and PMC](#6-training-load-metrics-tss-ctl-atl-and-pmc)
7. [Periodization for Cyclists](#7-periodization-for-cyclists)
8. [Indoor Training: Zwift and the Evidence Base](#8-indoor-training-zwift-and-the-evidence-base)
9. [Pacing Strategy for Time Trials](#9-pacing-strategy-for-time-trials)
10. [Gear Selection, Cadence, and Efficiency](#10-gear-selection-cadence-and-efficiency)
11. [Nutrition for Power-Based Training](#11-nutrition-for-power-based-training)
12. [Power Meter Technology and Accuracy](#12-power-meter-technology-and-accuracy)
13. [Key Researchers & Their Work](#13-key-researchers--their-work)
14. [Peer-Reviewed Research](#14-peer-reviewed-research)
15. [Tools, Software & Calculators](#15-tools-software--calculators)

---

## 1. Power Physiology: What Watts Actually Measure

### Mechanical Power vs. Metabolic Demand

A power meter measures **mechanical power output** (watts = joules per second) at the crank, pedal, rear hub, or chainring. This is the force applied to the pedals multiplied by the velocity of pedaling.

What watts do not directly measure:
- Oxygen consumption (VO2)
- Blood lactate
- Cardiovascular strain
- Glycogen utilization rate
- Muscle damage or metabolic fatigue

The relationship between watts and these physiological variables exists but is:
- **Individual** — 250W represents ~70% VO2max for one rider and ~85% for another
- **Context-dependent** — 250W produces different metabolic stress in fresh vs. fatigued states, heat vs. cool, early vs. late season
- **Trainable** — the metabolic cost of producing 250W decreases as fitness improves

This is why using raw wattage without reference to the individual's FTP or CP produces misleading comparisons between riders.

### The Efficiency Variable: Gross Efficiency

Cycling gross efficiency (GE) is the ratio of mechanical power output to total metabolic energy expenditure. Elite cyclists achieve GE of 23–26%; recreational cyclists average 19–22%.

A 1% improvement in GE means a cyclist produces the same power at lower oxygen cost — effectively raising the ceiling for performance at any given VO2max. Factors that improve GE:
- **Training adaptation** — years of high-volume cycling progressively optimizes neuromuscular coordination
- **Cadence** — individual-optimal cadence (not universal 90 rpm) minimizes oxygen cost
- **Body position** — aerodynamic positioning reduces energy cost at speed without affecting muscular power production

### Power-to-Weight Ratio (W/kg)

The most meaningful comparative cycling metric for climbing and general performance benchmarking:

| Category | FTP W/kg (male) | FTP W/kg (female) |
|----------|-----------------|------------------|
| Untrained | <2.0 | <1.8 |
| Recreational | 2.0–3.0 | 1.8–2.5 |
| Trained club | 3.0–3.75 | 2.5–3.2 |
| Competitive amateur | 3.75–4.5 | 3.2–3.8 |
| Cat 1 / elite amateur | 4.5–5.5 | 3.8–4.7 |
| Professional | 5.5–6.5+ | 4.7–5.5+ |

Source: Coggan (2010); values are approximate and vary by specialization.

---

## 2. FTP — Science, Limitations, and Why It Persists

### What FTP Was Designed To Estimate

Functional Threshold Power (FTP) was defined by Andrew Coggan as "the highest power that a rider can maintain in a quasi-steady state without fatiguing." It was intended as a field approximation of the **Maximal Lactate Steady State (MLSS)** — the highest power output at which blood lactate remains stable (typically ~4 mmol/L).

FTP remains the central reference point in most power-based training systems because:
- It is measurable in the field without laboratory equipment
- It provides a stable reference for calculating personalized training zones
- It changes meaningfully with fitness, making it a useful longitudinal marker

### The Scientific Limitations of FTP

Research has consistently found that FTP (as measured by the 20-minute test minus 5%) **overestimates MLSS** by 5–15% in many cyclists:

Vanhatalo et al. (2007, *Medicine & Science in Sports & Exercise*, DOI: 10.1249/MSS.0b013e31806eb4d7) compared FTP (20-min test) against lab-measured MLSS and Critical Power in trained cyclists. FTP overestimated MLSS in most subjects.

**Why this matters practically:**
- Training zones calculated from an inflated FTP place Zone 4 ("threshold") above actual LT2
- Athletes consistently training above LT2 accumulate disproportionate fatigue
- Recovery becomes compromised; improvement stalls despite hard training

**The fix:** Conservative FTP testing (use 95% of 20-min power, or use a 60-min test when feasible) produces closer correspondence with true MLSS.

### FTP Is Not Fixed

FTP is a snapshot of current capacity, not a stable physiological constant. It varies with:
- **Fatigue state** — FTP can be 5–8% lower when pre-fatigued; never test after hard training blocks
- **Time of day** — power output peaks in late afternoon due to circadian temperature rhythms
- **Heat and humidity** — cardiac drift at elevated temperatures reduces sustainable power
- **Dehydration** — as little as 2% body mass fluid loss reduces power output at threshold

Re-test FTP every 6–8 weeks in a structured training context, or after any significant training block change.

---

## 3. Critical Power and W′ — A More Complete Model

### The Two-Parameter Model

Critical Power (CP) and W′ (W prime, pronounced "W prime") together form a more physiologically complete model of cycling endurance capacity than FTP alone.

**Critical Power (CP):** The highest power output theoretically sustainable for an infinite duration without fatigue — in practice, the power corresponding to the asymptote of the power-duration curve. Corresponds closely to MLSS and is slightly below most FTP estimates.

**W′ (W prime):** The total amount of work (in kilojoules) a cyclist can perform above CP before exhaustion. Represents the finite anaerobic energy reserve that depletes when power exceeds CP and reconstitutes when power falls below CP.

### The Power-Duration Curve

The relationship between maximal sustainable power and duration follows a hyperbolic curve:

`Power = CP + (W′ / Duration)`

This means:
- For a 10-minute maximal effort: Power = CP + (W′/600)
- For a 60-minute maximal effort: Power ≈ CP (W′ contribution is minimal)

The curve accurately describes performance across durations from ~2 minutes to several hours. It breaks down at very short durations (<2 min, where anaerobic capacity dominates) and very long durations (>3 hours, where glycogen depletion and thermoregulation add complexity).

### Measuring CP and W′ in the Field

**3-Point Protocol:**
Perform 3 maximal efforts on separate days (minimum 48 hours apart):
1. 3-minute maximal effort
2. 8–12-minute maximal effort
3. 20–30-minute maximal effort

Plot average power against time; fit the hyperbolic curve. CP is the asymptote; W′ is the curvature constant.

**Simplified 2-Point Protocol:**
Two efforts suffice if a reliable CP estimate is not required for zone calculation:
1. 3-minute all-out effort (approximates W′ + CP × 3 min)
2. 20-minute effort

Software tools (Golden Cheetah, WKO5) automate CP/W′ modeling from race and training data.

### Training W′ and CP Separately

A key advantage of the CP/W′ model is that it suggests CP and W′ can be trained with different stimuli:

**To raise CP:** High-volume training below and around CP; lactate threshold work; total aerobic development
**To expand W′:** Short, maximal-effort intervals (≥115% of CP); sprint training; 30-second to 3-minute maximal efforts

An athlete who primarily does endurance training raises CP but may not expand W′ — relevant for criterium racers, break-coverage riders, and track cyclists who need repeated high-power surges.

---

## 4. Training Zone Systems Compared

### Coggan 7-Zone System (Power-Based)

The most widely used power-based zone system, designed around FTP:

| Zone | Name | % FTP | Primary Adaptation |
|------|------|-------|-------------------|
| Z1 | Active Recovery | <55% | Recovery; no meaningful training stimulus |
| Z2 | Endurance | 56–75% | Aerobic base; fat oxidation; mitochondrial density |
| Z3 | Tempo | 76–90% | Muscular endurance; moderate aerobic stress |
| Z4 | Lactate Threshold | 91–105% | LT2 development; the zone closest to race pace for most events |
| Z5 | VO2max | 106–120% | Maximal aerobic capacity; VO2max ceiling |
| Z6 | Anaerobic Capacity | 121–150% | W′ development; anaerobic power |
| Z7 | Neuromuscular Power | >150% | Peak power; sprint training |

### Seiler 3-Zone System (Physiological)

Seiler's model maps to actual physiological boundaries rather than FTP percentages:
- **Zone 1 (below LT1):** Conversational pace; fat oxidation dominant; where ~80% of training volume should occur
- **Zone 2 (LT1 to LT2):** The gray zone; higher metabolic stress without reaching threshold adaptation
- **Zone 3 (above LT2):** High-intensity; maximum aerobic and anaerobic stress; where ~20% of training should occur in a polarized approach

**Practical translation:** Coggan Z2 ≈ Seiler Zone 1; Coggan Z3–Z4 ≈ Seiler Zone 2; Coggan Z5–Z7 ≈ Seiler Zone 3.

**The key insight from Seiler:** Most amateur cyclists spend too much time in Coggan Z3 (76–90% FTP) — the zone that is too hard for Zone 1 aerobic adaptation but too easy for Zone 3 high-intensity adaptation. This "gray zone" accumulates fatigue without driving specific physiological improvement.

### British Cycling / Team Sky 5-Zone System

Used by BC-affiliated coaches:
- **Zone 1:** Active recovery (<68% FTP)
- **Zone 2:** Endurance (68–83% FTP) — includes the long base rides
- **Zone 3:** Tempo (84–94% FTP)
- **Zone 4:** Threshold (95–105% FTP) — 20–60 min efforts
- **Zone 5:** VO2max (106%+ FTP) — 3–8 min intervals

---

## 5. FTP Testing Protocols

### The 20-Minute Test (Standard)

**Protocol:**
1. 45-minute warm-up including 5 × 1-minute fast pedaling (100+ rpm) and a 5-minute hard effort to pre-fatigue
2. 5-minute maximal effort — fully empty W′
3. 10-minute easy recovery
4. 20-minute maximal effort — hold the highest sustainable power
5. FTP = 95% of 20-minute average power

**Why the 5-minute pre-effort?** Depletes W′ before the 20-minute test, preventing riders from using anaerobic contributions to inflate average power above their true aerobic threshold.

### The Ramp Test (Popular in Structured Training Apps)

**Protocol:** 
Begin at low power (~100W for most cyclists); increase by 20W every minute until failure. Ramp test FTP estimate = 75% of peak 1-minute power.

**Advantages:** Lower perceived effort; faster (20 minutes including warm-up); better tolerated by riders who struggle with sustained 20-minute effort pacing

**Limitations:** Ramp test overestimates FTP for riders with large W′ (good sprinters, TTers); underestimates for riders with small W′ and high aerobic efficiency. Published in Triska et al. (2017, *International Journal of Sports Physiology and Performance*).

### The 60-Minute Test

**The gold standard field test.** Average power for a 60-minute maximal effort ≈ FTP without correction factor. The closest field approximation to true MLSS.

**Practical limitation:** A genuine 60-minute maximal effort requires exceptional pacing skill and mental fortitude. Most cyclists produce better data in a competitive TT than in a solo training effort.

**Recommendation:** Use a competitive cycling event (a local time trial or standardized Zwift TT) as the 60-minute test vehicle for most accurate results.

---

## 6. Training Load Metrics: TSS, CTL, ATL, and PMC

### Training Stress Score (TSS)

TSS = (Duration in seconds × NP × IF) / (FTP × 3600) × 100

Where:
- **NP (Normalized Power):** A weighted average power that accounts for variability (30-second rolling average, raised to 4th power, averaged, then raised to the 0.25 power)
- **IF (Intensity Factor):** NP / FTP

**Approximate TSS by session type:**
- 1 hour at FTP = 100 TSS
- 1 hour at Zone 2 endurance = 40–55 TSS
- 1 hour with VO2max intervals = 80–95 TSS

### CTL, ATL, and the Performance Manager Chart (PMC)

**Chronic Training Load (CTL):** Exponentially weighted 42-day rolling average TSS. Approximates "fitness." Rises slowly with consistent training; declines slowly with rest.

**Acute Training Load (ATL):** Exponentially weighted 7-day rolling average TSS. Approximates "fatigue." Responds quickly to changes in training load.

**Training Stress Balance (TSB = CTL − ATL):** Often called "form." Positive TSB = fresh; negative TSB = fatigued.

### The Ramp Rate Problem

Increasing CTL by more than ~5–8 TSS/week is associated with elevated injury and overtraining risk. The TSS/ramp rate concept is a direct analog to the Acute:Chronic Workload Ratio used in other sports (Gabbett, 2016, *British Journal of Sports Medicine*, DOI: 10.1136/bjsports-2015-095788).

### Limitations of the PMC Model

The PMC is a useful training planning tool, not a physiology model. Known limitations:
- TSS is calculated from FTP, which is itself an estimate — errors compound
- The 42-day and 7-day time constants are population averages, not individually validated
- The model does not account for training type, sleep quality, illness, or psychological stress
- ATL does not distinguish "good fatigue" (productive training) from "bad fatigue" (illness, overreaching)

Use the PMC to identify trends and plan loading/recovery, not to make precise performance predictions.

---

## 7. Periodization for Cyclists

### Traditional Base-Build-Peak Model

**Base Phase (8–16 weeks, off-season to early season)**
- High volume, low intensity (primarily Zone 1/2)
- Long rides (3–6 hours) for aerobic base, fat oxidation, and mitochondrial density
- 2 strength sessions/week
- FTP typically 3–7% below peak season values — this is expected and normal

**Build Phase (8–12 weeks, pre-season)**
- Introduce structured threshold work (2 threshold sessions/week)
- VO2max intervals (1 session/week)
- Race-simulation efforts and group riding
- Long rides shorten but include progressive power efforts

**Peak/Race Phase (4–8 weeks)**
- Race-specific intensity
- Reduce volume; maintain or slightly increase intensity of key sessions
- Prioritize recovery around target events

**Transition (2–4 weeks post-season)**
- Unstructured riding or full rest
- Critical for long-term athlete health; prevents burnout

### Block Periodization for Competitive Cyclists

High-performance cyclists increasingly use block periodization: 2–3 week concentrated loading blocks (emphasizing a single quality — e.g., all threshold, all VO2max) separated by 1-week recovery blocks. Evidence suggests blocks produce superior adaptation to the single quality being trained vs. mixed-emphasis weeks (Rønnestad et al., 2014, *Scandinavian Journal of Medicine & Science in Sports*, DOI: 10.1111/sms.12016).

---

## 8. Indoor Training: Zwift and the Evidence Base

### Does Indoor Training Produce Equivalent Adaptation?

A growing research base has examined whether indoor structured training produces comparable physiological adaptation to outdoor riding:

**Rønnestad et al. (2020, *International Journal of Sports Physiology and Performance*):** Trained cyclists performing 8 weeks of structured indoor interval training showed equivalent VO2max and FTP improvements to outdoor training — with the indoor group showing marginally better threshold adaptations due to more consistent intensity control.

**Key advantage of indoor training:** Intensity is controlled precisely. Outdoor training introduces traffic, descents, and social pacing that disrupt interval quality. Indoor training allows each interval to be performed at its intended stimulus without interruption.

**Key limitation of indoor training:** Outdoor-specific skills (bike handling, group riding tactics, descending, variable power on terrain) do not transfer from indoor training. Competitive cyclists should not abandon outdoor riding entirely.

### Zwift and the Gamification of Training

Zwift and similar platforms have significantly increased training adherence, particularly in winter months. Research observations:
- Cyclists report higher RPE on Zwift at matched power — the virtual environment may increase psychological engagement
- Group workouts and races on Zwift produce genuinely competitive physiological effort comparable to outdoor racing
- The Zwift FTP estimate (from the ramp test) is subject to the same limitations as any ramp test (see Section 5)

---

## 9. Pacing Strategy for Time Trials

### Even Power vs. Even Pace

In flat time trials, **even power output** (slightly negative split by power if anything) consistently produces the fastest times. This contrasts with even pace, which — on a course with any terrain variation — would produce uneven power and inefficient energy expenditure.

**The physics of time trial pacing:**
Air resistance increases with the cube of velocity. Going 2% faster costs approximately 6% more power. Therefore, spending power on a slight headwind section is worth less per second gained than spending the same power on a tailwind section.

**Optimal TT pacing (Atkinson & Brunskill, 2000, *Ergonomics*):**
- Apply slightly more power into headwinds (recover less)
- Ease back into tailwinds (take the free speed but don't recover here)
- Uphill: power increase by ~5–10% above average; downhill: allow speed to carry naturally

### W′ Depletion Management in Shorter TTs

For TTs under 20 minutes, W′ management becomes critical. Going out too hard depletes W′ early; the rider then cannot sustain CP in the final third.

**Evidence-based pacing:** Start the first 30–60 seconds at 105–108% of CP; settle into 100–103% of CP for the main effort; deplete remaining W′ completely in the final 90–120 seconds. This "J-shaped" power profile (slightly high start, even middle, all-out finish) is consistently associated with faster TT times than even-effort approaches.

---

## 10. Gear Selection, Cadence, and Efficiency

### Cadence and Oxygen Cost

The relationship between cadence and cycling efficiency is U-shaped: both very low (50–60 rpm) and very high (110+ rpm) cadences increase oxygen cost relative to an individual's optimal. The optimal cadence varies by individual and is lower than intuition suggests for many amateur cyclists.

Research finding (Foss & Hallén, 2004, *European Journal of Applied Physiology*): Optimal cadence for minimizing oxygen cost at submaximal power is typically **80–100 rpm** for trained cyclists, but varies substantially between individuals. Self-selected cadence converges toward metabolic optimum with training experience.

**High-cadence (>90 rpm) advantages:** Reduces muscular force per pedal stroke; shifts work toward cardiovascular system (higher HR); reduces fatigue in prolonged events; preserves leg freshness for sprint finishes. Elite road cyclists typically pedal at 90–100 rpm.

**Low-cadence force training:** Deliberate low-cadence (50–60 rpm) seated climbing at high torque is used to develop neuromuscular force application and Type IIa fiber recruitment. Used as a specific training tool, not a cadence default.

### Gear Ratio Optimization

Gear selection determines the available cadence at any given speed. Key relationships:
- **Gear Ratio = Chainring teeth ÷ Sprocket teeth**
- **Speed = Gear Ratio × Cadence × Wheel circumference**

Compact (50/34) vs. standard (53/39) chainring selection affects climbing cadence more than flat-road performance. For cyclists training in hilly terrain, compact gearing allows maintaining optimal cadence on climbs without exceeding muscular force capacity.

---

## 11. Nutrition for Power-Based Training

### Fueling by Training Zone

Unlike heart rate-based estimation, power output enables precise calculation of carbohydrate oxidation rates by session:

| Zone | Approximate Energy Expenditure | Carbohydrate Strategy |
|------|-------------------------------|----------------------|
| Zone 1–2 (<75% FTP) | Primarily fat; 30–40% CHO | Fasted training possible for <90 min |
| Zone 3 (76–90% FTP) | Mixed; 50–60% CHO | Carbohydrate needed for >60 min |
| Zone 4 (91–105% FTP) | Predominantly CHO | 45–60g/hr for any session >45 min |
| Zone 5+ (>106% FTP) | Almost entirely CHO | 60–90g/hr; pre-loading critical |

**Carbohydrate calculation example:** At 280W (an amateur's Zone 4 effort), energy expenditure ≈ 280 / 0.235 (gross efficiency) ≈ 1,191 kcal/hr. At 70% CHO contribution: ~830 kcal/hr from carbohydrate = ~210g/hr — exceeding intestinal absorption capacity. This illustrates why high-intensity cycling eventually forces glycogen depletion regardless of in-ride intake.

### Recovery Nutrition for Repeated Days

For multi-day training blocks or stage racing:
- **Recovery target:** 1–1.2g/kg carbohydrate within 30 minutes post-ride + 20–25g protein
- **Overnight repair:** 40g casein protein pre-sleep; shown to improve overnight MPS (Res et al., 2012, *Medicine & Science in Sports & Exercise*)
- **Hydration:** 150% of body mass lost replenished over 4–6 hours; include sodium to facilitate fluid retention

---

## 12. Power Meter Technology and Accuracy

### Types of Power Meters and Accuracy Profiles

| Location | Examples | Typical Accuracy | Notes |
|----------|----------|-----------------|-------|
| Crank arm (L-only) | Stages, 4iiii (L) | ±2–3% | Doubles left leg; assumes L/R symmetry |
| Dual-sided crank | 4iiii Precision Pro, Favero Assioma Duo | ±1–2% | Measures both legs; shows L/R balance |
| Spider/Chainring | Quarq, Power2Max | ±1–2% | Stable; measures at drivetrain before losses |
| Pedal | Garmin Rally, Favero Assioma | ±1–2% | Easy transfer between bikes |
| Hub | PowerTap G3 | ±1.5% | Post-drivetrain losses (reads 2–3% lower than crank) |
| Smart trainer | Wahoo KICKR, Tacx Neo | ±1–2% | Environment-controlled but different from road feel |

**Important:** Comparing power between different meter types/locations introduces systematic bias. Keep the same meter for longitudinal FTP tracking; note the source when comparing across devices.

### Calibration and Environmental Factors

- **Zero offset (calibration):** Perform a manual zero offset before each ride after 5–10 minutes of warm-up. Temperature affects strain gauge readings significantly — recalibrate if temperature changes >5°C during a ride.
- **Cadence sensor accuracy:** Some power meters estimate torque from cadence accuracy — a poorly positioned magnet introduces error
- **Battery voltage:** Low batteries are a common source of sudden reading drops or spikes

---

## 13. Key Researchers & Their Work

| Researcher | Institution | Focus | Notable Contribution |
|-----------|-------------|-------|---------------------|
| Andrew Coggan | Various | Power meter training zones | FTP concept; 7-zone system; co-author *Training and Racing with a Power Meter* |
| Hunter Allen | Peaks Coaching | Applied power training | *Training and Racing with a Power Meter*; TrainingPeaks methodology |
| Stephen Seiler | University of Agder | Polarized training | 80/20 distribution; 3-zone physiological model |
| Andy Coggan / Mark Liversedge | — | TSS, CTL, ATL, PMC | Training Stress Score modeling framework |
| Bent Rønnestad | Inland Norway University | HIT, block periodization | Multiple RCTs on interval prescription for cyclists |
| Asker Jeukendrup | Loughborough | Exercise physiology, nutrition | Carbohydrate oxidation; fuel utilization during cycling |
| Mark Burnley / Andrew Jones | University of Kent / Exeter | Critical Power model | CP/W′ validation and practical application research |

---

## 14. Peer-Reviewed Research

### FTP and Threshold

- Vanhatalo, A., et al. (2007). Acute and chronic effects of sprint interval exercise on maximal and suprathreshold exercise performance. *Medicine & Science in Sports & Exercise*, 40(3), 509–517. DOI: 10.1249/MSS.0b013e31806eb4d7

### Critical Power

- Burnley, M., & Jones, A.M. (2018). Power-duration relationship of cycling: a review. *European Journal of Sport Science*, 18(3), 323–334. DOI: 10.1080/17461391.2018.1445697
- Morton, R.H. (2006). The critical power and related whole-body bioenergetic models. *European Journal of Applied Physiology*, 96(4), 339–354. DOI: 10.1007/s00421-005-0088-2

### Training Zones and Intensity Distribution

- Seiler, S., & Kjerland, G.Ø. (2006). Quantifying training intensity distribution in elite endurance athletes: is there evidence for an "optimal" distribution? *Scandinavian Journal of Medicine & Science in Sports*, 16(1), 49–56. DOI: 10.1111/j.1600-0838.2004.00418.x

### Interval Training

- Rønnestad, B.R., et al. (2014). Block periodization of high-intensity aerobic intervals provides superior training adaptation versus traditional periodization. *Scandinavian Journal of Medicine & Science in Sports*, 24(1), e34–42. DOI: 10.1111/sms.12016
- Rønnestad, B.R., et al. (2020). Short intervals induce superior training adaptations compared with long intervals in cyclists. *Scandinavian Journal of Medicine & Science in Sports*, 30(4), 580–591. DOI: 10.1111/sms.13627

### Pacing

- Atkinson, G., & Brunskill, A. (2000). Pacing strategies during a cycling time trial with simulated headwinds and tailwinds. *Ergonomics*, 43(10), 1449–1460. DOI: 10.1080/001401300750003899

### Cadence and Efficiency

- Foss, O., & Hallén, J. (2004). The most economical cadence increases with increasing workload. *European Journal of Applied Physiology*, 92(4–5), 443–451. DOI: 10.1007/s00421-004-1175-5

### Indoor Training

- Rønnestad, B.R., & Hansen, J. (2020). Short intervals induce superior training adaptations compared with long intervals in cyclists. *Scandinavian Journal of Medicine & Science in Sports*, 30(4), 580–591. DOI: 10.1111/sms.13627

### Training Load

- Gabbett, T.J. (2016). The training-injury prevention paradox: should athletes be training smarter and harder? *British Journal of Sports Medicine*, 50(5), 273–280. DOI: 10.1136/bjsports-2015-095788

---

## 15. Tools, Software & Calculators

### Training Software

- **[TrainingPeaks](https://www.trainingpeaks.com/)** — industry-standard PMC (CTL/ATL/TSB), TSS tracking, and structured workout library; the reference implementation of Coggan's load metrics
- **[Golden Cheetah](https://www.goldencheetah.org/)** — free, open-source; the most complete power analysis platform; CP/W′ modeling, critical power curves, advanced interval analysis
- **[WKO5](https://www.trainingpeaks.com/wko/)** — advanced power modeling including individualized power-duration curves and PDC-based FTP estimation; for athletes with extensive data history

### Gear and Speed Calculators

- **[WinSportsLab Cycling Speed & Gear Ratio Calculator](https://winsportsus.com/tools/cycling/cycling-speed-calculator)** — calculates speed at any combination of chainring, sprocket, cadence, and wheel size; includes gear ratio comparison across drivetrain configurations and optimal cadence targets by power zone

- **[Bike Calculator](https://www.bikecalculator.com/)** — physics-based speed/power/grade calculator; accounts for rolling resistance, CdA, and drivetrain efficiency

### Indoor Platforms

- **[Zwift](https://www.zwift.com/)** — the dominant structured indoor training platform; structured workouts, racing, and group rides; power data comparable in quality to outdoor riding for training prescription
- **[Wahoo SYSTM](https://www.wahoofitness.com/systm)** — 4DP (Four Dimensional Power) profile-based training; tests neuromuscular power, anaerobic capacity, MAP, and FTP separately for individualized zone prescription

### Data Analysis

- **[VeloViewer](https://www.veloviewer.com/)** — Strava segment analytics and training trend visualization
- **[Intervals.icu](https://intervals.icu/)** — free TrainingPeaks-equivalent with CTL/ATL/TSB, fitness modeling, and structured workout support

---

## License

[CC BY 4.0](LICENSE) — Share and adapt freely with attribution.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for evidence standards and submission guidelines.

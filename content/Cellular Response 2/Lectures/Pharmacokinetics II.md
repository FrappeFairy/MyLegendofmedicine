---
tags: [CR2, IMU, med, Pharmacokinetics]
type: lecture
category: Pharmacology
kcp: kcp1
lecture: 2
Created: 2026-12-16 21:45
Modified: 2026-12-16 21:45
---

## Learning outcomes
1. [[#Define pharmacokinetic parameters such as bioavailability, volume of distribution (Vd), clearance (Cl) and elimination half-life (t1/2) using the concept of one and two-compartment models]]
2. [[#Explain correlation between Vd, t1/2 and Cl and factors influencing each one of them]]
3. [[#Explain first and zero order kinetics and their clinical significance]]
4. [[#Define bioequivalence and its clinical significance]]

Follows on from [[Pharmacokinetics I]].

## Define pharmacokinetic parameters such as bioavailability, volume of distribution (Vd), clearance (Cl) and elimination half-life (t1/2) using the concept of one and two-compartment models
Each ADME step has a parameter that measures it:
- **Absorption** $\rightarrow$ bioavailability (F)
- **Distribution** $\rightarrow$ volume of distribution (Vd)
- **Metabolism + excretion (elimination)** $\rightarrow$ clearance (Cl), plasma half-life (t1/2), steady-state concentration

### Bioavailability (F)
**[[Bioavailability]]:** the extent to which a dose of drug reaches the circulation/site of action in **unchanged** form. It can be given as an absolute amount or a fraction.

E.g. 200 mg IV $\rightarrow$ 200 mg reaches the circulation. 200 mg oral $\rightarrow$ only 100 mg reaches it (lost in the gut wall and liver). So oral bioavailability = 100 mg, or **50%**.

> [!picture] Add picture: S6, oral vs IV 200 mg bioavailability diagram

It's calculated from the area under the plasma concentration-time curve (**AUC = bioavailability**):

$$F = \frac{AUC_{oral}}{AUC_{IV}} \times 100$$

> [!picture] Add picture: S8, plasma concentration vs time graph, IV curve vs oral curve

**Higher first-pass metabolism $\rightarrow$ poorer bioavailability.** More on bioavailability and first-pass metabolism: [[Pharmacokinetics I#Define first-pass metabolism and bioavailability, and discuss factors affecting them and their clinical significance]].

> [!question]- Lecture quiz: A drug is given as a single dose orally and IV, and there's no difference in the AUC. Most appropriate conclusion? Very high oral bioavailability, highly lipophilic, high first-pass metabolism, or extensively ionised
> **Answer:** Very high oral bioavailability. Same AUC as IV means almost all of the oral dose reaches the circulation. Worked out from the lecture, the slides don't give the answer.

### Volume of distribution (Vd)

#### One-compartment model
- Simplest version: the body is **one compartment**. The drug is absorbed into it and eliminated from it
- The volume of that compartment is the volume of distribution
- **Vd = volume of the intravascular compartment**

$$V_d = \frac{D}{C}$$

E.g. 100 mg of drug in 5 L of blood $\rightarrow$ 20 mg/L.

> [!picture] Add picture: S9, one-compartment model (100 mg, 5 L, 20 mg/L)

#### Two-compartment model
- The body isn't one compartment. The drug moves **in and out of many tissue compartments** while it's being eliminated at the same time
- **Vd is more than the volume of the intravascular compartment**

> [!picture] Add picture: S10, two-compartment model (blood and tissue)

#### Apparent volume of distribution
**[[Volume of Distribution]] = amount of drug in the body / drug concentration in plasma.**

E.g. 100 mg given, 5 mg stays in blood (5 L, so 1 mg/L) and 95 mg goes into tissue. Vd = 100 mg / 1 mg/L = **100 L**, way more than the 5 L of blood.

- **Many drugs have volumes of distribution far bigger than the total body volume.** It's "apparent" because it's not a real volume, it's how big the body *looks* if all the drug were at the plasma concentration
- Classroom analogy from the lecture: 200 students (the drug) come into a classroom with 100 benches (the volume). Lots of them end up crowding outside the real classroom, like drug sitting in the tissues

> [!picture] Add picture: S11 and S12, the 100 mg drug, 1 mg/L, apparent volume 100 L diagrams

> [!picture] Add picture: S13, the classroom analogy (200 students, 100 benches)

**Same dose, same bioavailability, same elimination $\rightarrow$ the smaller the plasma concentration, the higher the Vd.**

E.g. 100 mg of drug A gives 1 mg/L in plasma (Vd = 100 L). 100 mg of drug B gives 10 mg/L (Vd = 10 L).

> [!picture] Add picture: S14, drug A vs drug B Vd

**Vd reflects how much of the drug is in the extravascular tissues instead of the plasma.**

***Clinical significance:*** calculating the **loading dose**.

> [!question]- Lecture quiz: A 40-year-old man has a deep-seated prostatic infection. The organism is equally sensitive to drugs A and B. Both are 500 mg, with 80% and 75% GI absorption, peak serum concentrations of 40 ug/L (A) and 1.5 ug/L (B), and the same elimination (0.1 L/hour). Which drug is most suitable?
> **Answer:** Drug B (ticked on the slide). Its much lower serum level means a much bigger Vd, so more of it gets into the tissues, like the prostate.

### Clearance (Cl)
**[[Clearance]]:** the theoretical volume of plasma from which the drug is completely removed per unit time (e.g. mL/min/kg). It measures the body's ability to eliminate the drug.

$$Cl = \frac{\text{Rate of elimination}}{\text{Concentration}}$$

E.g. 200 mg in 100 L = 2 mg/L. Eliminated at 10 mg/min. Cl = 10 / 2 = **5 L/min**.

- **Rate of elimination** = amount of drug removed per unit time (mg/min)
- **Clearance** = volume of plasma cleared per unit time (L/min)
- Classroom analogy: elimination = 10 students/min, clearance = 5 benches/min

> [!picture] Add picture: S16, the clearance diagram (200 mg, 100 L, 10 mg/min, 5 L/min)

> [!picture] Add picture: S17, classroom analogy for elimination vs clearance

***Clinical significance:*** calculating the **maintenance dose**.

> [!question]- Lecture quiz: On what parameter does the maintenance dose depend? And the loading dose?
> **Answer:** Maintenance dose depends on clearance. Loading dose depends on Vd. (From the lecture summary.)

### Elimination half-life (t1/2)
**[[Elimination Half-Life]]:** the time needed to change the amount of drug in the body by one-half (the time for the plasma concentration to halve).

$$t_{1/2} = \frac{0.693}{k}$$

- **0.693** = natural log of 2
- **k** = elimination rate constant: the fraction of the total amount of drug removed from the body per unit time

***Clinical significance:*** it tells you the **time needed to reach the steady-state concentration**. The Css and how half-life affects it are in [[#Steady state]].

## Explain correlation between Vd, t1/2 and Cl and factors influencing each one of them

### How they link up

$$k = \frac{Cl}{V_d}$$

So:

$$t_{1/2} = \frac{0.693 \times V_d}{Cl}$$

**t1/2 is directly proportional to Vd and inversely proportional to Cl.**
- Bigger Vd (more drug hiding in tissues) $\rightarrow$ longer t1/2
- Bigger Cl (body clears it faster) $\rightarrow$ shorter t1/2
- **t1/2 depends on both Cl and Vd**
- **t1/2 can't predict the duration of action**

> [!warning] The Notion notes get this formula upside down
> The Notion notes write t1/2 = 0.693 Cl / Vd. The slides say t1/2 = 0.693 Vd / Cl, which matches t1/2 being directly proportional to Vd.

Extra relationships from the Notion notes (not in the slides):
- Vd is directly proportional to lipophilicity (fits [[Pharmacokinetics I#Distribution depends on|Pharmacokinetics I]]: lipophilic drugs spread more into tissues)
- Lipophilicity is directly proportional to Cl. Not in the slides, so worth checking

### Loading and maintenance dose
**Maintenance dose depends on clearance, loading dose on Vd.** The Notion notes give the formulas:
- **[[Loading Dose]] = Vd × target concentration (Css)**
- **[[Maintenance Dose]] = Cl × target concentration (Css)**

### Steady state
**[[Steady-State Concentration]] (Css):** the rate of drug administration equals the rate of elimination. **Rate in = rate out.**
- A steady plasma concentration and the matching maximum effect of the drug are expected once steady state is reached
- **Repeated doses every 1 half-life (e.g. every 6 hours) $\rightarrow$ steady state is reached in 4.5 half-lives**

E.g. 100 mg given every half-life: the level climbs 100 $\rightarrow$ 150 $\rightarrow$ 175 $\rightarrow$ 187.5 $\rightarrow$ 194 $\rightarrow$ 197 … and flattens out towards Css. Each dose adds less than the one before, because half is lost every half-life.

> [!picture] Add picture: S23, accumulation to steady state graph (100 mg every half-life)

#### Regular intermittent dosing (e.g. 250 mg every 8 hours)
- During each dose interval, the concentration **rises** (peak) with absorption and **falls** (trough) with elimination, so it fluctuates within a narrow window
- At steady state, the whole cycle repeats identically in each interval

#### Effect of dose and half-life
- **Increasing the dose increases the average Css**
- **The time to reach Css stays the same unless t1/2 changes**

> [!picture] Add picture: S25, steady state graph comparing two doses

The Notion notes add: Css is inversely proportional to the rate of drug elimination and directly proportional to the rate of drug administration.

> [!question]- Lecture quiz: A 35-year-old woman on a drug for depression says her symptoms haven't improved after one week. Which parameter should the physician consider to decide if it's the right time to increase the dose?
> **Answer:** Half-life, because it tells you whether the drug has had time to reach steady state (about 4.5 half-lives). Worked out from the lecture, the slides don't give the answer.

> [!question]- Lecture quiz: A 50-year-old man is on a drug for manic psychosis whose serum level has to be kept within a narrow range. Which parameter decides when to measure the serum level after starting treatment?
> **Answer:** Half-life, since the level is only meaningful once steady state is reached. Worked out from the lecture.

> [!question]- Lecture quiz: A 60-year-old man is on a drug for diabetes and his renal function is getting worse. Which parameter decides if the dose needs adjusting?
> **Answer:** Clearance, since worse kidneys clear less drug and the maintenance dose depends on clearance. Worked out from the lecture.

> [!question]- Lecture quiz: Digoxin is used for congestive cardiac failure. Which parameter decides if a loading dose is needed?
> **Answer:** Volume of distribution, since the loading dose depends on Vd. Worked out from the lecture.

## Explain first and zero order kinetics and their clinical significance

| | [[First-Order Kinetics\|First order]] | [[Zero-Order Kinetics\|Zero order]] |
| --- | --- | --- |
| Elimination processes (metabolising enzymes) | Not saturated | Saturated |
| Drug eliminated per unit time | A constant **fraction** | A constant **amount** |
| Amount excreted when dose goes up | Increases proportionately | Doesn't increase proportionately |
| Clearance when dose goes up | Stays constant | Decreases |
| t1/2 when dose goes up | Doesn't change | Increases |
| Css when dose goes up | Increases proportionately (linear kinetics) | Increases disproportionately (non-linear kinetics) |
| Therapeutic drug monitoring | Not required | Required |

- **Most drugs follow first order kinetics**
- If the elimination processes become **saturated**, elimination switches to zero order

### First order example
- 100 mg in 100 L = 1 mg/L, eliminating 10% = 10 mg/min $\rightarrow$ Cl = 10 L/min
- 200 mg in 100 L = 2 mg/L, still 10% = 20 mg/min $\rightarrow$ Cl = still 10 L/min
- So doubling the dose doubles the amount eliminated, and Cl and t1/2 stay the same

> [!picture] Add picture: S29, first order graph (Css vs dose, straight line)

### Zero order example
- 100 mg = 1 mg/L, eliminating 10 mg/min $\rightarrow$ Cl = 10 L/min
- 200 mg = 2 mg/L, but still only 10 mg/min (saturated) $\rightarrow$ Cl = 5 L/min
- So doubling the dose halves the clearance, and t1/2 goes up

> [!picture] Add picture: S33, zero order graph (Css vs dose, curving upwards)

> [!important] Main takeaway
> First order: t1/2 doesn't change when the dose goes up. Zero order: t1/2 increases. With zero order, a small dose increase can push the Css up a lot, which is why those drugs need therapeutic drug monitoring.

## Define bioequivalence and its clinical significance
The slides for this lecture don't cover bioequivalence. It was taught in [[Pharmacokinetics I#Bioequivalence]].

**[[Bioequivalence]]:** equivalent bioavailability of a drug given in 2 similar formulations (solid-solid or liquid-liquid), at the same molar dose, under similar experimental conditions.

***Clinical significance:*** product B should have the same pharmacokinetics as product A, so it will have the **same therapeutic effect**.

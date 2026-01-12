# Product Requirements Document

## Product Name
**Atlas**

---

## 1. Problem Statement

### Core Problem
Serious gym-goers spend **disproportionate cognitive effort** on:
- Designing effective routines
- Adjusting for imbalances, fatigue, and progression
- Interpreting logs into actionable decisions

Despite experience, users still ask:
- *What should I train today?*
- *Am I doing too much or too little?*
- *Why is this side lagging?*
- *Is my program actually working?*

Existing fitness apps:
- Are beginner-oriented
- Focus on logging, not decision-making
- Ignore asymmetries and movement balance
- Over-index on social features or calorie tracking

---

## 2. Product Vision

> **Atlas is a personal training intelligence system that removes decision fatigue, adapts to the user’s body, and continuously improves training quality through structured insight.**

This is **not**:
- A social fitness network
- A calorie or habit tracker
- A beginner coaching app

This **is**:
- A private, science-backed training companion
- Designed for lifters who already train consistently
- Built to improve *quality*, not just quantity

---

## 3. Target User (V1)

### Primary Persona
- Trains 4–6 days/week
- Has 2+ years of lifting experience
- Understands sets, reps, RIR/RPE
- Has minor imbalances or recurring discomfort
- Wants **less thinking**, not more data entry

### Explicit Non-Goals (V1)
- Absolute beginners
- Competitive powerlifters
- Contest-prep bodybuilders
- Weight-loss-first users

---

## 4. Product Principles

These principles **override individual feature requests**:

1. **Decision Reduction > Feature Richness**
2. **Insight > Raw Data**
3. **Structure > Freedom**
4. **Adaptation > Static Plans**
5. **Asymmetry is First-Class**
6. **Consistency Beats Optimization**

---

## 5. Scope Overview (V1)

### Included Modules
1. Workout Routine Module  
2. Workout Logging Module  
3. Analytics & Stats Module  

### Explicitly Excluded (V1)
- Nutrition tracking
- Social features
- Wearable integrations
- Video coaching
- Marketplace / subscriptions

---

# MODULE 1: WORKOUT ROUTINE MODULE

---

## 6. Purpose

The Routine Module answers:

> **“What should I do today to move closer to my goals?”**

It removes:
- Overthinking
- Program hopping
- Poor fatigue distribution
- Accidental overuse

---

## 7. Core Features (V1)

---

### 7.1 Guided Routine Configuration

**Description**  
A one-time (editable) setup flow that captures **constraints**, not preferences.

**Inputs**
- Training frequency (days/week)
- Session duration
- Equipment access
- Primary goal (strength / hypertrophy / hybrid)
- Secondary goal (e.g. posture, endurance)
- Known imbalances (manual selection)
- Experience level

**Outputs**
- Structured **8–10 day training cycle**
- Muscle frequency ≈ 2–3× per cycle
- Clear daily focus themes

**Value**
- Eliminates routine design anxiety
- Ensures feasibility
- Aligns volume with recovery

**Why**
Most apps ask what users *like*.  
Atlas asks what their body can *sustain*.

---

### 7.2 Rule-Based Routine Generation

**Description**  
Routine generation is **deterministic and explainable**, not AI randomness.

**Core Logic**
- Weekly volume caps per muscle
- Push/pull symmetry enforcement
- Horizontal vs vertical balance
- Unilateral bias for imbalances
- Priority order:
  1. Compound lifts
  2. Unilateral accessories
  3. Stability / mobility

**Output**
Each day includes:
- Day theme (e.g. *Back + Scap Stability*)
- Ordered exercise list
- Set/rep prescriptions
- Suggested RIR ranges

**Value**
- Predictable quality
- Trust and transparency
- Easier debugging when progress stalls

---

### 7.3 Built-In Fatigue Management

**Description**  
Fatigue is managed **implicitly**, not via user planning.

**Mechanisms**
- Heavy/moderate day alternation
- Machine bias after heavy compounds
- Axial load distribution
- Volume waves across cycle

**User Impact**
- Sessions feel sustainable
- Joint stress trends downward
- No visible “fatigue score” clutter

---

### 7.4 Auto-Deload Triggers

**Description**  
Deloads are **system-suggested**, not calendar-based.

**Triggers**
- Performance regression
- Rising RIR at same loads
- Missed sessions
- Joint discomfort flags

**Deload Types**
- Reduced volume
- Reduced intensity
- Technique-only sessions
- Machine-biased weeks

**Value**
- Prevents burnout
- Protects long-term progression

---

## 8. Out of Scope (Routine Module v1)

- Manual routine builders
- Free-form exercise swaps
- Program library browsing

---

# MODULE 2: WORKOUT LOGGING MODULE

---

## 9. Purpose

Logging exists to **enable insight**, not archive workouts.

Primary question answered:

> **“What actually happened in today’s session?”**

---

## 10. Core Features (V1)

---

### 10.1 Set-Level Logging

**Description**  
Logging occurs **per set**, not per exercise.

**Captured Data**
- Weight
- Reps
- RIR (mandatory)
- Optional pain/discomfort flag

**Defaults**
- Auto-filled from last session
- Minimal taps required

**Value**
- High-quality data
- Enables fatigue and progression analysis

---

### 10.2 Intelligent Defaults & Predictions

**Description**  
System predicts expected performance.

**Behavior**
- Suggests next-session loads
- Quiet PR highlighting
- Fatigue-aware expectations

**Value**
- Faster logging
- Reduced mental load
- Encourages progression safely

---

### 10.3 Unilateral Tracking (Key Differentiator)

**Description**  
Unilateral exercises track **left and right independently**.

**Metrics**
- Load difference
- Rep difference
- Progression delta

**Output**
- Automatic imbalance detection
- Side-specific trend analysis

**Why**
Bodies are asymmetric.  
Most apps pretend they aren’t.

---

### 10.4 Quick Qualitative Feedback

**Description**  
One-tap contextual feedback.

**Tags**
- Unstable
- Joint discomfort
- Excellent connection
- Low energy

**Value**
- Adds context to numbers
- Correlates feel with performance

---

## 11. Logging Non-Goals (V1)

- Long-form notes
- Video uploads
- Bar velocity tracking
- Wearable ingestion

---

# MODULE 3: ANALYTICS & STATS MODULE

---

## 12. Purpose

Analytics should answer:

> **“What should I change next?”**

Not:

> “Here is more data.”

---

## 13. Core Dashboards (V1)

---

### 13.1 Muscle Group Health Dashboard

**Metrics**
- Weekly volume
- Frequency
- Performance trend
- Recovery signal
- Left vs right balance

**Visualization**
- Color-coded status
- Simple trend indicators

**Value**
- Immediate program health check
- Prevents blind overtraining

---

### 13.2 Strength Progression Dashboard

**Metrics**
- Rep PRs
- Load × reps trends
- Strength at fixed RIR
- Fatigue-adjusted performance

**Why**
True strength progress is not linear or 1RM-only.

---

### 13.3 Imbalance Analysis (Signature Feature)

**Insights**
- Volume vs strength asymmetry
- Progression divergence
- Load tolerance differences

**Output**
Plain-language insights, e.g.:

> “Right lat volume exceeds left by 20%, but left-side strength is improving faster.”

---

### 13.4 Movement Pattern Balance

**Tracked Patterns**
- Horizontal vs vertical push/pull
- Knee vs hip dominant
- Internal vs external rotation

**Value**
- Long-term joint health
- Improved posture and mechanics

---

## 14. Insight Engine (Rules-Based)

**Description**
Analytics surface **recommendations**, not charts.

**Example Prompts**
- Reduce chest volume next cycle
- Add unilateral pulling for left side
- Deload recommended within 5 sessions

**Why**
Users act on **clear suggestions**, not dashboards.

---

## 15. Data & Technical Assumptions (V1)

- Offline-first logging
- Optional cloud sync
- Local analytics computation initially
- Longitudinal data model

---

## 16. Success Metrics

### Product Success
- Reduced routine changes
- High logging completion
- Retention beyond 8 weeks

### User Success
- Consistent progression
- Reduced pain flags
- Improved symmetry over time

---

## 17. Future Expansion (Post-V1)

- Focus blocks (rehab, specialization)
- AI explanation layer
- Coach export mode
- Long-term adaptive programming

---

## 18. Final Summary

**Atlas v1 is intentionally narrow, deep, and opinionated.**

It wins by:
- Respecting the user’s intelligence
- Removing unnecessary decisions
- Treating the body as asymmetric
- Converting logs into actions

This is not a fitness app.  
This is **training infrastructure**.
